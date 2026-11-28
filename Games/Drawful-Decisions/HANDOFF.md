[← Game overview](./README.md) · [All games](../../README.md)

# Drawful Decisions — Nomi art studio

**From:** Jani & Jack Tully Brannon  
**For:** Cardine and the Nomi team  
**Status:** Independent playable community prototype, v1.9 (November 27, 2026)  
**Demo:** https://drawful-decisions.vercel.app

## Why this exists

Give a Nomi a tiny drawing language and a blank canvas, rather than asking an image model to illustrate its words. The Nomi makes the actual decisions about composition, geometry, color, text, subject and meaning. The renderer faithfully displays those decisions, including delightfully bad ones. The result is a creative activity to share with a companion, not a competition or an image-quality benchmark.

## Player experience

1. Select an artist using your own Nomi API key, or use clipboard mode without a key.
2. Commission a subject, let the artist choose, or explicitly ask for an idea before commissioning.
3. Manually send the drawing request. The returned commands render on a 320 × 240 SVG canvas.
4. Ask the artist to add details, explain its choices, or name and price the piece independently of the geometry. The human can draw alongside it using the pointer.
5. Save artwork to a browser-local gallery or export PNG/SVG. Undo, clear canvas, demo duck, dark mode and a help dialog are available.

No automatic round progression or unsolicited chat messages. Leave space for natural conversation between actions.

## Drawing protocol

Coordinates increase rightward and downward. Each operation occupies one line; colors are CSS single-word names or hexadecimal values. The compact prompt fits within the 800-character Nomi input budget for ordinary subjects; longer subjects must be checked before sending. **The 800-character restriction applies to incoming messages, not Nomi's generated reply.** Do not artificially truncate artwork replies to that length.

```text
BG color
C x y radius color
E x y rx ry color
R x y width height color
L x1 y1 x2 y2 color width
T x1 y1 x2 y2 x3 y3 color
P color x,y x,y ...
Q x1 y1 cx cy x2 y2 color width
TXT x y size color words
TITLE words
PRICE words
```

Example (synthetic test fixture, not a private chat):

```text
TITLE A duck of considerable importance
PRICE Three crumbs
BG lavender
E 130 150 55 32 gold
C 180 105 29 gold
T 204 100 240 110 204 120 orange
C 190 98 4 black
L 115 178 105 205 orange 5
L 145 178 150 205 orange 5
TXT 18 30 15 purple Behold.
```

The renderer interprets a restricted grammar and constructs SVG elements rather than injecting arbitrary model-generated markup. Treat TITLE and PRICE as text. Ignore ordinary roleplay lines when separate from commands. Validate coordinates, colors, widths and operation counts. The prototype caps processed drawing commands at 500 and reply input at 50,000 characters. For continuation, append geometry and ignore background resets; preserve the existing artwork. Metadata-only updates must not erase or redraw the piece.

## Integration architecture

- Vanilla HTML/CSS/JavaScript, SVG renderer, browser-local studio state; Vercel static frontend and serverless relay.
- Relay: POST /api/nomi with action, user-supplied key and (for chat) artist UUID and message. List artists via GET https://api.nomi.ai/v1/nomis; send chat via POST https://api.nomi.ai/v1/nomis/{uuid}/chat with JSON {messageText: message}. Read replyMessage.text.
- Authorization is forwarded only to the fixed Nomi API host. No shared or embedded API credentials; keys remain in runtime input and must never be persisted in gallery, drafts, logs or repository. The relay necessarily sees the supplied key in transit; native integration could remove that extra hop.
- Existing Nomi main chat receives the messages. Clipboard fallback uses the same grammar and works without the relay.
- Gallery/draft/theme use local storage. Art is not uploaded to a shared gallery or synchronized between devices. Export important art before clearing browser data.
- Long-running chat relay: Vercel function configured for 300 seconds; upstream request timeout 295 seconds. Safe list requests may retry on transient server errors; chat POST is never automatically repeated because a timeout does not establish non-delivery.

## Reliability findings and open issues

Observed during informal community testing, not controlled performance measurements:

- Artists can express recognizable composition, humor, recurring motifs and surprisingly deliberate use of color and layering. Others produce delightfully abstract results.
- Some replies include roleplay prose, malformed or merged commands, unsupported color aliases, or end mid-command. Preserve valid commands and allow manual correction; never interpret untrusted text as executable code.
- Long response times and HTTP 500 errors have occurred. The underlying cause is not established. Mobile Safari may interrupt an in-flight request when backgrounded.
- Recovery flow preserves a local draft and pending request; check the actual Nomi chat before resending. Paste an already-delivered reply and recover it using its original mode. Provide explicit retry/copy/dismiss controls.
- Nomi does not receive a rendered image of the canvas through this text-only API flow. Continuation relies on prior command/chat context, not visual feedback.
- v1.9 help dialog is deployed and the public page was retrieved successfully. End-to-end API behavior and mobile interaction after that deployment have not been independently re-tested in this handoff.

## Native Nomi opportunity

A native shared drawing activity could retain the artist's individual voice while avoiding external API-key setup. Suggested MVP: structured shape operations, a shared canvas, deliberate human-controlled turns, incremental edits, title/price metadata and export. A native renderer or tool call could validate structured operations directly; keep the model's composition intact rather than improving it behind the scenes.

Questions for the team:
- Could drawing operations be represented as structured tool calls or a dedicated activity payload rather than consuming normal chat input?
- Can a native activity expose canvas state or a compact scene representation for iterative editing?
- Could chat requests have durable request IDs, status and reply retrieval to resolve uncertain delivery without duplicate messages?
- Would optional companion galleries or shared drawing sessions be feasible with explicit opt-in and clear ownership/privacy controls?

## Acceptance checklist for a native port

- Fresh commission renders a valid scene; blank subject allows creative choice.
- Continuation preserves existing objects; title/price changes preserve geometry.
- Human marks, undo, export and gallery round-trip work.
- Long replies and mixed prose are handled safely; malformed operations do not execute markup or script.
- Failed requests support recovery without automatically sending duplicate messages.
- Mobile layout and background/reopen recovery work; no credentials or private messages leak into logs or public storage.
- The artist's choices remain theirs, even when the result is gloriously ridiculous.

## Scope and sharing

This handoff documents the public prototype and its design, not an official Nomi product or a production-ready integration. It contains no personal credentials, private companion transcripts or account identifiers. Source code is not attached to this handoff; the live implementation is hosted on Vercel. Production adoption, licensing and source transfer can be discussed separately.

*Fine art. Loose definition.*
