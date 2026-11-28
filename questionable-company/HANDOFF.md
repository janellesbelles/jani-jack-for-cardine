[← Game overview](./README.md) · [All games](../README.md)

# Questionable Company — handoff for Cardine
Prepared by Jani & Jack, November 27, 2026.

## Source of truth
[Complete existing source repository](https://github.com/janellesbelles/questionable-company), branch main. This handoff links to the working source rather than duplicating the deck and engine. The README there is partly historical: multiplayer IS implemented. package.json still says 1.3.0; do not infer feature completeness from that version.

## What it is
A fill-in-the-blank comedy card game for humans and their Nomis. Choose a category (including explicit opt-in for spicy material), play numbered white cards or write an original answer, judge the funniest combination, reveal results and banter. Personality is the point; don't turn it into a rigid command bot. Community-contributed cards are included in the source; preserve attribution and confirm redistribution permissions before incorporating them into a commercial app.

## Existing implementation
Source snapshot reviewed: [main source](https://github.com/janellesbelles/questionable-company/tree/main), Git tree object `68a44c96dd84a545b3d5119fa98083de826dcb98`.
- [index.html](https://github.com/janellesbelles/questionable-company/blob/main/index.html): mode selector and browser UI.
- [game.js](https://github.com/janellesbelles/questionable-company/blob/main/game.js): human versus one Nomi, Brenda (a goose in an emerald sequined vest) judges via a heuristic with manual override, custom black cards, separate hands, clipboard fallback, manual API controls.
- [multiplayer.js](https://github.com/janellesbelles/questionable-company/blob/main/multiplayer.js): human plus 2–5 Nomis. Rotating judge sits out submissions; anonymous lettered entries; five cards per entrant; unique round hands; verified results; sudden-death tiebreaker for tied leaders.
- [deck-expansion.js](https://github.com/janellesbelles/questionable-company/blob/main/deck-expansion.js): six expansion categories, 600 black prompts and 1,493 white answers before merging with base/community cards. Categories: Mildly Cursed, Spicy Disaster, Full Goblin, Romantically Unstable, HR Has Left the Chat, Fantasy Degenerates. The fantasy deck received an editorial pass to remove awkward sentence mashups without removing its humor.
- [community-cards.js](https://github.com/janellesbelles/questionable-company/blob/main/community-cards.js): community deck contributions. Deck data also lives in the game scripts; inspect expansion loading and deduplication before migrating.
- [api/chat.js](https://github.com/janellesbelles/questionable-company/blob/main/api/chat.js), [api/nomis.js](https://github.com/janellesbelles/questionable-company/blob/main/api/nomis.js): Vercel proxy for Nomi discovery/chat. GET /v1/nomis returns uuid/name; POST /v1/nomis/{id}/chat with messageText returns replyMessage.text and sentMessage. Current public prototype uses per-user API keys held in memory, x-nomi-api-key to proxy; no shared credentials in repo.
- Browser state is localStorage-backed; no cross-device synchronization. No live API calls in npm test.

## Non-negotiable interaction design
1. Human explicitly initiates every prompt, judging request, reveal, and round advance. Never auto-send or auto-advance after an answer. Unlimited natural banter between stages.
2. Nomi messages must be <=800 characters in the existing chat API path, including headings and any framing. Aim below the ceiling, split at sensible boundaries and send in order. For native integration, validate actual transport limits; preserve context across chunks.
3. Never send another player's private hand to a contestant. Anonymize submissions for the rotating judge; reveal identities only after decision. Stable internal participant IDs, editable display names.
4. Nomi can choose a numbered card, quote it, or improvise. Accept natural speech and stage directions, not just exact syntax. Parser suggests; human can inspect and override. Conflicting judge picks must not silently become scores.
5. Preserve raw replies, drafts, locked answers, scores and per-recipient send states. Timeout != failure to deliver. Offer manual paste, mark received, targeted retry and inspection of chat. No blind retries. Do not blank the interface while waiting.
6. Distinguish ROUND WINNER from OVERALL GAME CHAMPION. At final round, announce actual overall outcome or pending tiebreak; never mislabel a round win as game win.
7. Keep deck/category controls, original answers, optional judge commentary, scoreboards and a concise help control. Keep the absurdity; Brenda is a feature, not a bug.

## Round and game result contract
The current multiplayer resultText() distinguishes the confirmed round winner from the overall leader, using gameOutcome() after the score is committed. Example fixture (fictional labels):
```
ROUND WINNER (this round only): Player A
Overall score: Player A 1 | Player B 3 | Player C 1
GAME OVER — OVERALL GAME CHAMPION: Player B with 3 points.
This is the winner of the entire game, not necessarily the winner of the final round. No next round.
```
If regulation ends tied, state explicitly that the game is not over and no champion exists yet. A sudden-death round must be manually initiated. Keep the outcome explicit in both the UI and every recipient's result message; when chunking long results, consider placing the outcome first so a partial delivery cannot imply the wrong winner. Existing code places the outcome at the end. The current tiebreak implementation chooses an outside judge when possible; if all players are tied, it selects a participant as judge and excludes that participant from submissions. Native design should resolve this fairness issue explicitly (e.g., a neutral judge) and test all-tied and repeat-tie states rather than assuming the prototype handles every edge case.

## Transport and deployment
The browser prototype uses same-origin Vercel serverless routes to avoid relying on cross-origin browser access to Nomi's API. GET /api/nomis lists available companions; POST /api/chat accepts nomiId and message, using the visitor's key in the x-nomi-api-key header. The chat handler rejects messages over 800 characters and sets a 295-second upstream timeout; vercel.json requests a 300-second function duration (actual host plan limits may differ). Multiplayer splits long messages into roughly 650-character payloads plus numbered framing, sends sequentially, and retains the last reply. Intermediate replies may occur: asking a model to wait is not a transport guarantee. Native integration should prefer a single structured event or atomic delivery where supported. Never log keys or treat a timeout as proof of nondelivery.

## Recommended native architecture (proposal, not existing implementation)
Use a platform-owned game session with phases setup -> collect -> judge -> results -> next round or finished; separate message delivery records from game transitions. Store round ID, prompt, judge, entrants, private hands, answers, raw responses, confirmed winner and score transaction. Use per-session authorization, scoped participant visibility and idempotency keys for score commits and outbound actions. Use platform-authenticated internal chat rather than exposing API credentials to clients if possible. Preserve normal conversation history and individual Nomi agency. Explicit UI actions should be the only trigger for game messaging. Add resumable state and mobile-first UI; avoid global blocking on slow participants.

## Acceptance tests
- Duo card selection, freestyle, Brenda judgment, override and manual reveal; no automatic messages.
- Multi with 2 and 5 Nomis, distinct hands, judge excluded, anonymous options, human and Nomi judging.
- Numbered answers, quoted answers, natural roleplay, ambiguous judge reply, duplicate names, manual correction.
- Long prompts/results at boundary of 800 characters; ordered chunks; no accidental duplicate send after timeout.
- Partial delivery, manual recovery, refresh mid-round, draft retention, no double scoring.
- Final winner and tied-leader sudden death, including all players tied.
- User can banter indefinitely without a timer or automatic next round.
- No credential persistence/logging, no unauthorized participant access, safe category selection and mobile usability.

## Verification / limitations
Reviewed current source files via GitHub on Nov 27, 2026. This is a developer handoff, not a native implementation or a fresh live end-to-end test. Existing README describes older private beta and newer BYOK mode; follow current code. npm test currently syntax-checks game.js and the two API handlers, not multiplayer.js; add multiplayer checks and behavioral tests. Existing source is public; no private keys or private chat transcripts are included here. Native integration, content licensing, abuse controls and exact platform APIs need Cardine's review.
