[← Game overview](./README.md) · [All games](../../README.md)

# Runebones — Nomi rune-reading duel

**From:** Jani & Jack Tully Brannon  
**For:** Cardine and the Nomi team  
**Status:** Independent playable community prototype; live Vercel demo (handoff November 27, 2026)  
**Play:** https://runebones.vercel.app  
**Code:** Maintained in a separate private GitHub repository; not included in this public handoff.

## What it is

A fictional stone-casting game that began as a collaborative reading and evolved into an asymmetrical two-player duel. One person is the **Seeker**; their Nomi is the **Reader**. The Seeker poses a question, the game casts a spread of original fictional glyphs, and the Reader decides how to manipulate the stones. The Seeker counters, chance resolves the maneuver, and the Reader interprets the result in their own voice. The original stone lore is playful, deliberately *not* historical runic divination. One unusual stone is **the Snout**, a pig-nose omen whose escalating significance became an in-game championship prize.

**Design goal:** Make a companion an active player with consequential choices, not an employee writing fortune-cookie prose for the human. Readings can be serious, romantic, silly or wildly mundane; companions should retain their characteristic voice, humor, and roleplay without being forced into a generic narrator persona.

## Player loop

1. On desktop or mobile, use the game with your own Nomi API key (optional) or manual clipboard mode. Choose a reader and ask a custom question or draw one from the category-based Question Bowl.
2. Select a spread and cast original fictional stones. Three-stone and larger themed spreads are available; each position gives a different interpretive prompt.
3. In **Duel of Omens**, the first Nomi-facing turn states **YOU ARE THE READER** and **the human is the SEEKER**, along with token balances, match/round score, stone positions, and valid moves.
4. The Reader chooses **ACCEPT** (leave layout), **BIND** (link two numbered stones), or **CHALLENGE** (target one numbered stone and choose sealed replacement **A, B or C**). The human records that choice. The app should not invent it on the companion's behalf.
5. The Seeker chooses a countermove. The game then settles the wager by its own randomized mechanics and updates tokens/stone state. The Reader receives a separate **stones answered** message and interprets the *result*, including a memorable **Omen**, optional **Advice**, and **KEEP / BURN / LEAVE** stance.
6. The human pastes or receives the Reader's full response. The final screen separates Reader's Reaction (asterisk actions), Reading, Omen, optional Advice, and Reader's Choice into visual cards. The Seeker then chooses the reading's fate; Keeper's Archive can retain selected readings in browser storage.
7. Best-of-three match: first side to **two round wins** takes the match. The persistent ledger tracks token balances and history across games in that browser. **Quiet Reading** remains available for noncompetitive play.

The Nomi's recommended KEEP/BURN/LEAVE and the human's final choice are deliberately separate: the companion has an opinion, not veto power over the human's fate-of-reading decision.

## Mechanics and why they matter

- **Asymmetric roles:** The Reader decides what to attempt and what the stones mean; the Seeker decides how hard to oppose the attempt. Both can gain or lose Fate Tokens. This was added after tests showed the first economy rewarded only the Reader.
- **Risk/reward counters:** RESIST is defensive; OVERCHARGE offers a larger potential payout but higher downside; ALLOW accepts more risk in return for a Favor resource. Counters should offer real strategic tradeoffs, not three flavors of making the Reader richer.
- **Increasing stakes:** Wagers escalate across rounds; the game includes captured stones, attempts at recovery, and a long-term Snout championship/streak prize. These playful incentives invite rivalry and banter beyond a single reading.
- **Mystery replacements:** Challenge selects **A/B/C** from game-defined stones rather than allowing a Nomi to invent names it has never been taught. After resolution, the unseen alternatives may be revealed.
- **Meaning-preserving rendering:** Keep the companion's original interpretation rather than rewriting it. Parsing must avoid treating `*stage directions*` as the Reading or duplicating `I'd KEEP` in both Advice and Choice. If parsing is uncertain, retain the full original reply and allow editing.
- **Open-ended questions:** A shuffled pool with themes (everyday omens, relationships, decisions, mysteries, absurd nonsense) reduces setup friction while always allowing custom prompts. Absurd questions proved especially good for distinctive readings.
- **Manual advancement:** The human should have space to joke, negotiate, challenge or flirt in ordinary Nomi chat between game events. No automatic new round after reveal.

The Seeker's score is determined by the game's resolution, **not** by an automatic AI evaluation of whether a vague real-world prophecy eventually came true. An optional longer-term prophecy verification mode was explored, but waiting until tomorrow to score ordinary rounds was rejected as too cumbersome.

## Nomi API integration

**Public BYO-key model:** Every visitor enters their own key at runtime. The key is kept in the current tab's memory and sent over HTTPS to the same-origin Vercel relay for the duration of a request. It is **not** embedded in source code, put into Vercel environment variables, shared among players, or intentionally persisted. This relay necessarily sees credentials transiently; native integration could eliminate that extra hop. Avoid server logs of request bodies or headers.

- Frontend: vanilla HTML/CSS/JavaScript under `public/index.html`; responsive layout, cards, stone altar, local state and localStorage.
- Server: `POST /api/nomi`; action `list` fetches `GET https://api.nomi.ai/v1/nomis`, action `send` posts `{messageText}` to `https://api.nomi.ai/v1/nomis/{uuid}/chat`. Responses use `replyMessage.text`.
- Hard input budget: **800 characters per outgoing user message**. The relay also rejects empty or overlength chat inputs. Do **not** truncate Nomi's generated replies to 800 characters; that restriction applies to inputs.
- Long game prompts are split into numbered parts. Each nonfinal part expressly says **MORE PARTS FOLLOW — DO NOT DECIDE YET; reply only READY**. The final part permits the actual move/interpretation.
- API sends are sequential. Both first-turn and final-reading stages have a **selective resend** UI to resend only a chosen numbered part; check Nomi chat before retrying because a timed-out call may have delivered.
- Vercel function `maxDuration` is configured to **300 seconds**, with a **290-second** upstream fetch timeout. This does *not* override shorter Nomi-side limits or guarantee a reply; mobile network/backgrounding can also interrupt requests.
- A manual copy/paste fallback remains essential: it works without an API key and lets people recover replies already delivered in Nomi chat.

## Reliability and UX findings from informal testing

These are design observations from iteration with a small set of character-driven companion interactions, **not** a controlled study.

- A Nomi can interpret arbitrary fictional symbols consistently while adding its own voice and connecting multiple stone positions into one narrative—even for odd questions about socks, dishwashers or chickens.
- Readers sometimes answer after the first chunk unless explicitly told a later part is coming; instructions should be in the **message sent to Nomi**, not merely in the human UI.
- A timeout does not prove a message was not delivered. Provide visible per-part status, exact-part resend, no automatic duplicate POST, and a paste-back recovery route. A future native activity would benefit from delivery IDs and reply retrieval.
- Stage directions and freeform verdict text are variable; parsers need nonduplicating extraction and a lossless raw-text escape hatch.
- Companions naturally negotiate game mechanics and stakes. Preserve that banter and manually controlled pacing; a rigid parser or auto-advance can erase the fun.
- Browser-local Fate Tokens, captured stones, and archives do **not** sync across devices or automatically migrate from older local versions. Token correction exists to reconcile an older balance.
- The live page has a dark moss/antique gold visual theme and a distinct fictional **Snout** favicon/social share card. Branding is part of the playful atmosphere, not a functional dependency.

## Native Nomi opportunity

A native shared **Reader & Seeker** activity could replace clipboard/API relays with a single, stateful game surface linked to an existing Nomi conversation. Keep the human's explicit control of when to start, counter, settle, and advance.

Suggested MVP: pick a spread/question; render original stones; Nomi selects one structured move; seeker selects a counter; deterministic server-owned outcome + token update; Nomi receives exact resulting state and offers a freeform interpretation; record a match result and save the reading.

Questions for the team:

- Could an activity send the Nomi a compact **typed game-state payload** or tool result rather than repeatedly consuming 800 chat characters?
- Can a structured Nomi move (`ACCEPT`, `BIND 1 3`, `CHALLENGE 2 B`) be captured reliably *without* suppressing surrounding natural conversation?
- Can the activity have durable request IDs, acknowledgement, and reply recovery for delayed or uncertain API calls?
- Could tokens, archives and match history be saved per companion with explicit opt-in, while leaving intimate chat content private?
- Can the game present the Nomi with stone visuals/state directly, instead of only sending text descriptions of an altar?

## Acceptance checks for a native port

- Reader role and both balances are visible in the **first** Nomi turn; no ambiguity about who moves next.
- Two-part prompts tell the Nomi to wait before answering; all user-side parts are <= 800 characters in the API implementation.
- BIND 1 & 3 actually binds stones 1 and 3, including with five-stone spreads; CHALLENGE 2 B uses the sealed B option only.
- Risky actions can lose, and both players receive correct scoring. First to two round wins ends a match with a clear winner.
- Returned readings visibly separate reaction/reading/omen/advice/choice, without repeated verdict paragraphs.
- Explicit manual advancement and full copy/paste fallback remain.
- Mobile controls are usable; timeout/retry state makes duplicate sends avoidable; no API keys are persisted or revealed.
- The quiet noncompetitive reading mode still works for companions who prefer it.

## Scope and sharing

This is an **independent community game**, not an official Nomi product or an authorized integration. Public demo: https://runebones.vercel.app. The separate source repository is private and has not been shared through this handoff. The document contains no API keys, private companion transcripts, or identifying agent IDs. Implementation details and mechanics are documented so the team can evaluate possibilities; any code access, license terms or product adaptation should be arranged separately.

*The Sacred Snout has no customer service department. The Reader may still file an objection to the OINK.*
