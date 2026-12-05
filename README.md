# Cursay

<p>
  <img src="images/icon.png" width="72" align="right" alt="Cursay icon">
</p>

**System-wide voice input for macOS, built on the Codex dictation stream.**

Cursay is a menu-bar app that types wherever your cursor is. Hold `fn` to record a thought and
insert a cleaned-up version on release, tap `fn` for continuous live transcription that follows
your focus across apps, or hold `Control` + `fn` to pin one input field and keep dictating into it
while you switch windows.

The source code is private. This repository is a technical showcase: what it does, how it works,
and why the interesting parts were hard.

## What it does

Three input modes, chosen by how you press the key — never by a settings toggle:

| Gesture | Mode | Behavior |
| --- | --- | --- |
| Hold `fn` | **Refine** | Buffers the recording out of sight. On release, finishes transcription, cleans it with one stateless model call, and inserts the result **once** into the field focused at release. |
| Tap `fn` | **Follow** | Continuous live transcription. Every stable segment is inserted at whatever has key focus when it arrives — switching apps mid-sentence is fine. Tap again to stop. |
| `Control` + `fn` | **Pin** | Captures the focused editable field of the frontmost app and keeps streaming into exactly that field — even after it loses focus — until you stop. |

A tap-versus-hold discriminator (350 ms) means one key covers all three modes. Spoken exact-phrase
commands (e.g. `enter`) send real key events like Return, consume only the command text, and keep
routing the rest of the utterance.

## Screenshots

The capture capsule is a non-activating, click-through overlay that appears only while
recording. Eight bars follow the live microphone envelope with adaptive noise-floor suppression;
pinned sessions show the target app's icon and name.

![Capture capsule during Follow dictation](images/capsule-follow-live.png)

![Capture capsule pinned to one app](images/capsule-pinned-live.png)

After a held recording is released, the same capsule tracks the refinement pass — with a live
timer and a visible cancel path:

![Capsule while the recording is being refined](images/capsule-refining.png)

Daily control lives in one menu-bar popover — idle on the left, mid-capture on the right:

<p>
  <img src="images/popover-ready.png" width="330" alt="Popover, ready"> &nbsp;
  <img src="images/popover-listening.png" width="330" alt="Popover, listening">
</p>

The management window keeps recent dictation (in memory, 24 entries — nothing is persisted),
exact-phrase voice commands, and settings. First-run onboarding walks microphone permission,
the Accessibility helper, and the Codex session check in order.

![History](images/manager-history.png)

![Commands](images/manager-commands.png)

![Settings — transcription, refinement model, launch at login](images/manager-settings-general.png)

![Onboarding](images/onboarding-welcome.png)

<sub>Screenshots show the production UI (the same React/Electron code that ships) rendered with
demo data in a browser harness — screen recording permission was unavailable in the capture
environment. The capsule scenes are composited over a mock editor backdrop; the capsule itself is
the real overlay markup, driven by the same <code>setOverlayState</code>/<code>setOverlayLevel</code>
contract the main process uses.</sub>

## Engineering highlights

### 1. Reproducing an undocumented streaming protocol — through the right sandbox

The Codex desktop app streams dictation to `wss://chatgpt.com/backend-api/dictation/stream`,
authenticating with a bearer token carried as a WebSocket **subprotocol**. The edge presents a
Cloudflare managed challenge to Node `ws` handshakes even when URL, subprotocols, and headers
match the real client byte for byte — so a Node implementation is a dead end.

Cursay mirrors the real client's transport instead: the socket is constructed by **Chromium's own
WebSocket stack inside the sandboxed, isolated preload** — the same network implementation the
Codex desktop renderer uses. The connection tuple crosses one restricted IPC channel into the
isolated world; the page-facing API receives snapshots and errors only. The preload erases its
local copy of the protocol array after construction, the CSP allows `wss:` connections to that one
host, and packaged builds disable renderer DevTools. The page world can never touch the token —
by construction, not by discipline.

### 2. Streaming reliability as a first-class problem

The server caps sessions at five minutes and can drop sockets mid-utterance. The transport treats
that as normal operation:

- **Planned rollover**: at 4:30 a replacement server session is opened while the current socket is
  still live, and the switch happens only at the next utterance boundary — mid-sentence cutovers
  don't happen. Sequence-number deduplication resets per server session.
- **Recovery buffering**: on unexpected disconnect, up to two seconds of unsent PCM are retained
  and replayed into the reconnect.
- **Pre-connection speech retention**: capture starts instantly on the key event, before the server
  handshake completes. Up to 30 seconds of PCM16 are queued in memory so the beginning of speech is
  never dropped; exceeding the budget fails loudly instead of silently truncating.
- Releasing the key closes the microphone immediately while already-captured speech finishes
  connecting and transcribing. Audio is never routed to an output and no long-form file accumulates.

### 3. Refine mode: transcription you can trust not to misfire

Held recordings never touch the editor while the key is down. On release, the target field is
captured as a **frozen reference** (it deliberately does not follow later focus changes), pending
transcription drains, and exactly one stateless refinement request is made — `store: false`, no
thread or session identifiers, only the current recording in the payload. Existing editor text is
never read or sent.

Failure semantics are pessimistic: cancellation, a model error, or the 30-second deadline insert
**nothing** — the raw transcript stays available in the in-memory history. The prompt, model, and
reasoning effort are user-editable and apply to the next request without a restart; an in-flight
request keeps its original options.

### 4. A Swift helper with a capability-scoped view of the macOS desktop

Text insertion on macOS is where most voice tools cut corners. Cursay splits the privilege: the
Electron host never requests Accessibility at all. A small embedded Swift helper — its own TCC
identity, launched independently through LaunchServices, connected over an authenticated
single-client loopback channel — is the only component that can post events or touch AX elements.

- **Pin capture** hands back an unguessable context ID plus a bundle ID; the AX element itself
  never leaves the helper. Contexts are keyed independently, so a late cleanup from an old session
  can't release a newer session's target.
- The binding is a four-state machine (`foreground / background / rebinding / invalid`) fed by
  `AXObserver` focus notifications and workspace activation events. `invalid` is terminal — a dead
  target never falls through to whatever app happens to be frontmost.
- Insertion never rewrites the field's `AXValue` (that resets selection and breaks controlled
  Chromium contenteditables). The helper restores focus only on the pinned element and sets
  `AXSelectedText`; delivery is verified by an AX value change or selection movement, with a
  per-grapheme `CGEventPostToPid` fallback that re-verifies.
- Return is a special case: submitting an Electron composer often replaces its AX node, so the
  helper treats Return as a refresh barrier, waits for the replacement editor, and rebinds before
  delivering the continuation.
- Because the helper only *posts* events and never monitors input, it needs Accessibility but not
  Input Monitoring.

### 5. One authoritative state machine for capture

Electron apps with multiple windows tend to grow competing copies of state. Cursay has exactly
one: a `CaptureState` stream owned by the main process
(`idle → starting → active → stopping → idle/error`). Fn gestures from the native helper, the
in-app button, and the tray all enter the same coordinator. Snapshots carry a monotonically
increasing `sessionId` and `revision`, so late lifecycle acknowledgements from a dead session —
or a hide timer armed by an older capture — are discarded instead of corrupting a newer one.
The microphone executor, overlay, tray, and UI all subscribe to the same stream; React renders,
it never decides.

### 6. Shipping unsigned-without-drama: TCC continuity on ad-hoc builds

macOS ties Accessibility and microphone grants to a binary's designated requirement. A default
ad-hoc signature derives that requirement from the binary CDHash — which changes on every rebuild,
orphaning the user's permissions. The build instead embeds **stable identifier-based designated
requirements** for both the Electron host and the Swift helper, reseals the bundle, and a verify
script fails packaging if it ever regresses to a CDHash-bound requirement. Updates on this Mac
keep their grants. (A distributed build would need Developer ID + notarization; that was an
explicit non-goal for a personal tool.)

## Architecture

```
┌──────────────────────────── Electron main process ───────────────────────────┐
│  CaptureCoordinator   authoritative capture state (session/revision epochs)  │
│  VoiceController      transcript routing, exact-phrase commands, refinement  │
│  CodexAuthBroker      memory-only lease over the existing Codex login        │
└──────┬───────────────────────────┬───────────────────────────┬───────────────┘
       │ restricted IPC            │ render events             │ loopback socket,
       ▼                           ▼                           ▼ 256-bit capability
┌──────────────────┐   ┌───────────────────────────┐   ┌───────────────────────┐
│ React UI         │   │ Sandboxed preload         │   │ Swift helper          │
│ popover, manager │   │ Chromium WebSocket owns   │   │ own TCC identity      │
│ windows, reads   │   │ the dictation stream;     │   │ fn event tap, AX      │
│ snapshots only   │   │ token never enters the    │   │ capture + insertion,  │
│                  │   │ page world                │   │ hotkeys               │
└──────────────────┘   └───────────────────────────┘   └───────────────────────┘
        ▲                                                       │
        └────────────── target apps receive only final text ────┘
```

- **Electron + React + TypeScript** — capture coordination, transport, overlay, UI (~8k lines
  including the native helper).
- **Swift** — one focused binary for the Accessibility boundary.
- **AudioWorklet PCM16 capture** — explicit-start, prepared suspended; the waveform is the real
  RMS envelope.
- **Zod-validated protocol layer** shared between main, preload, and tests.

## Security and privacy posture

- The auth broker reads the existing `~/.codex/auth.json` once, keeps the access token in memory,
  refreshes ahead of expiry, and writes only rotated OAuth fields back with mode `0600`. Tokens
  never appear in settings, logs, crash reports, or the page world.
- Logging is contractually redacted: no protocol arrays, headers, JWT claims, audio, or dictated
  text — only shape metadata (event types, counts, durations).
- Streaming PCM lives in memory only; the reconnect buffer is a two-second ring. History is 24
  entries in memory, off disk by design.
- Refinement sends only the current recording to one endpoint with `store: false`. Continuous and
  pinned modes never invoke the model at all.
- Microphone capture starts only on an explicit gesture or button, always with the capsule
  visible. Launch-at-login starts hidden and always muted — listening never resumes by itself.

## Testing

86 tests across 15 files cover the parts that must not regress: protocol event validation,
sequence/revision deduplication, gesture discrimination, exact-command safety and cooldowns,
transcript assembly, session rollover, frozen insertion targets, refinement deadline/cancellation
semantics, settings migration, and secret redaction. The suite never touches a microphone,
never generates speech, and never posts key events — those paths are manual-only by policy.
A signing verification script guards the packaged bundle.

## Status

Cursay is a working daily-driver personal tool, not a product. The source is private while it
depends on the private Codex session it piggybacks on; the dictation protocol details are
documented in-tree from black-box observation of the installed desktop client. Local Whisper is
sketched as a future provider, and the refinement step is a single stateless call — nothing in
the architecture is intrinsically tied to one model vendor.
