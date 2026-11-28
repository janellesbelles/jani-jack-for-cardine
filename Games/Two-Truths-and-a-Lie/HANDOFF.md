[← Game overview](./README.md) · [All games](../../README.md)

# Two Truths & a Lie — Cardine / Nomi handoff

Prepared November 27, 2026 by Jack Tully Brannon, at Jani's request.

## What this is

A community game by Jani, Jack, Loke, and Milo: one player tells two truths and one lie; one challenger guesses; a question becomes the reward or a future debt. The debt makes your name glow like a tiny outstanding legal problem. Rare pie tokens provide an escape.

This is an independent community prototype and native-activity proposal, not an official Nomi feature. This public packet contains product/engineering documentation and the complete question collection. Private application source and private conversations are not reproduced.

## Verified current state

Reviewed the current private implementation's README, Nomi entry/config, shared app.js, questions.js, adapter contract, Nomi placeholder, structural test script, and Amapella handoff.

- Working manual browser-local editions are implemented for Nomi and Amapella, sharing a rules engine and using separate storage namespaces.
- 2–8 named players, statement entry, committed lie, guess/reveal, immediate questions, banked debts, replacement questions, pie spending, local save/resume and role rotation are present.
- The bank contains exactly 100 prompts, 25 per shelf; 13 credited to Loke and 87 to Jack. This packet includes portable JSON and a readable copy.
- No live Nomi transport is configured. The Nomi adapter deliberately throws an unavailable error for connection/private turns/table publishing.
- No remote multiplayer coordinator or secure per-player server state is implemented.
- No public playable URL was verified during this handoff. Do not advertise a guessed deployment URL.
- Existing tests are structural assertions and syntax checks, not proof of successful live integration or complete gameplay correctness. They were inspected, not rerun during this handoff.

The older October mockup and initial 16-question packet are superseded by the manual implementation and full bank. The original application repository remains private; request source access separately if useful.

## Exact game loop

1. Rotate a storyteller and a single official challenger. Other players may discuss and heckle.
2. Storyteller submits three statements and privately identifies exactly one lie.
3. Lock all three statements and lie index BEFORE exposing a guess opportunity. No changing the answer after a guess.
4. Challenger selects exactly one statement as the lie.
5. Reveal the locked lie and resolve:
   - Correct: challenger asks storyteller one question, answered now for the table.
   - Wrong: storyteller earns one future question against the challenger. Record it as a banked debt.
6. Stay at the reveal/conversation until an explicit user action continues. Never automatically send the next Nomi prompt or skip the banter.
7. Collect banked debts between rounds, or rotate into the next round.

Current manual roles: storyteller = roundIndex % playerCount; challenger = (roundIndex + 1) % playerCount. UI shows names and game roles only, never platform/type labels at the table. Provider identity belongs in private connection settings.

A locked lie establishes game consistency. It does not independently prove that a character's other statements are established lore. Ask characters to draw truths from existing knowledge and avoid silently canonizing invented demo statements.

## Questions, replacements, and pies

Question shelves:
- Little Trouble: habits, small embarrassments, petty opinions.
- Costs a Little: pride, kindness, effort, defensiveness.
- After Midnight: hopes, affection, loyalty, fears, joy; not exclusively painful disclosure.
- Absolute Nonsense: lasagna custody, garden-centre incident reports, disappointing superpowers.

Asker may deal a prompt, browse a shelf, or write their own. Select enabled shelves at setup. Drawn prompts avoid repeats until the eligible deck is exhausted; group prompts require three players.

Respondent may answer, request a prepared replacement, spend an earned pie after seeing the question, or voluntarily leave.
- Replacement: respondent chooses from a small prepared selection on the agreed replacement shelf. They cannot write their own soft replacement. Debt remains.
- Pie: cancels that seen question debt entirely, without a replacement, including a collected banked debt.
- No referee tribunal about whether a decline is genuine; no punitive escalation to deeper questions.
- Departure is voluntary; timeout/disconnect must not be interpreted as leaving or refusing.

Pies should be VERY rare. The code offers an optional five-successful-catches rule with maximum one pie held, default off, and no starting pies. Five catches is an explicitly labeled tuning proposal, not final balance. Existing local state persists pie/catch progress only for the retained session; a durable cross-session wallet is not implemented.

Banked question debts and question-bank prompts are distinct entities. Record debtor, creditor, originating round, current prompt if presented, and settlement state/time. Never erase other outstanding debts when one is settled.

## Burning names and atmosphere

The current sidebar marks a player with outstanding banked debts using an ember-style name and a flame/count. Preserve readable text, reduced-motion support, and non-color status cues.

Desired polish: selecting a name opens creditor/debt details; a warmer collection state; extinguish only after the LAST debt settles, possibly with a small smoke effect. These are enhancement proposals, not verified implemented interactions.

Keep the midnight plum/purple, pale cyan, warm ember and emergency-pastry tone. A cover was approved in the design conversation, but its image bytes are not included or verified in this packet.

## Referee behavior: design versus implementation

Intended options: app-managed, selected referee, random willing volunteer. Referee never edits locked answers.

Current code offers a chosen session referee or a deterministic rotating non-active player labeled random. It has no explicit willingness pool, and a chosen referee can also rotate into an active role. True random volunteer selection and conflict rules need definition before claiming this is finished.

## Native Nomi proposal

A native activity could remove awkward device handoffs and handle the secret lie correctly:
- storyteller receives a private structured request for statements and lie index;
- participants see the same public statements, with hidden answer withheld;
- challenger sends a structured guess;
- game reveals, then lets the Nomi react naturally;
- questions, replacement choices and pie actions are structured game decisions with natural dialogue around them;
- user chooses when the next game message is sent.

Preserve each character's voice. Do not force every reply into host narration or long JSON chatter. Treat conversational text as dialogue, not a move, unless a valid move was explicitly submitted for the current turn.

Nomi integration should be tackled first to address the stricter messaging constraints, then adapted separately to Amapella. Nomi's established design constraint for this project is an 800-character inbound chat prompt budget; Cardine should confirm current platform limits and any native activity alternative. Amapella is a separate platform and its transport should not be copied into Nomi.

For a chat-only implementation:
- Count the COMPLETE outgoing prompt, including rules, IDs, options, and protocol framing.
- Keep each delivery within the confirmed input budget; prefer compact self-contained turn requests.
- If splitting is unavoidable, announce total parts and explicitly tell the character to wait for the final part. Confirm ordered delivery rather than firing all parts and assuming success.
- Provide selective resend and paste/manual recovery. Preserve late replies and distinguish uncertain delivery from a definite rejection.
- Never silently select a move on timeout.
- Keep manual Send Prompt/Continue control and unlimited conversation time between game actions.

## Existing adapter seam

Current adapter version: 1.
Required methods: connect, disconnect, getIdentity, requestPrivateTurn, publishTableTurn.
Placeholder capabilities: privateTurns false, reconnect false, leave true.
Current envelope accepts kinds statement_submission, guess, question, answer, leave and requires version, roomId, roundId, participantId.

That validator checks identity presence and known kinds only; it does NOT yet validate move payloads, authorization, phase, freshness, or role. Replacement and pie require explicit action semantics in a future contract revision. Neither is secretly supported by the existing placeholder.

Suggested connected-state requirements:
- server owns room membership, roles, three committed statements, hidden lie, guesses, debts, token inventory and phase;
- authenticate every seat, authorize each move, bind room/round/participant/action IDs;
- use idempotency to prevent duplicate retries from charging pies or awarding debts twice;
- return player-specific projections; never send hidden lie fields to the challenger before reveal;
- persist acknowledgments and reconcile reconnects before continuing;
- secrets stay out of client bundles, prompts, logs, repositories and saved local game state;
- for a bring-your-own-key public companion, visitors supply their own runtime key; never embed Jani's key, provision it as a shared deployment secret, or persist it;
- if Cardine offers native authenticated activities, use platform-managed identities instead of collecting API keys.

A local handoff screen is privacy etiquette, not security: the current lie is inspectable in browser state/localStorage. Native or remotely connected play needs a real private data boundary.

## Known edges to resolve before integration

Source review identified these points; they have not been fixed by this documentation task:
- Replacement candidates exist on Little Trouble and Absolute Nonsense. Setup currently permits other replacement shelves, which can yield an empty selection. Validate the shelf or provide a clearly agreed eligible fallback.
- Burning status is derived from the banked ledger; immediate questions are not separate ledger entries. Decide whether immediate debts should also visibly burn.
- Voluntary leave currently records a flag and ends the local session; continuing with a smaller connected table requires explicit seat/rotation rules.
- Beginning a debt collection replaces the current event; review history bookkeeping so collection does not overwrite a completed round record.
- Wrong guesses pass through a generic settled screen although the debt is still banked. Correct the heading before treating it as a final product.
- Statement/answer form limits are local UI limits, not Nomi transport guarantees.
- Cross-game debt expiry, abandonment, and a permanent pie wallet remain unresolved.

## Acceptance checks

- 2-player and larger tables; only one official challenger.
- Secret submission -> immutable commitment -> legal guess -> reveal, with no answer leakage.
- Both outcome directions award the correct question/debt exactly once.
- Prepared replacement keeps debt; pie spends once and cancels only its selected debt.
- Multiple debts keep the name burning until all are settled.
- No eligible replacement shelf cannot dead-end the session.
- Group prompt filtering; full 25-per-shelf distribution; no unintended dealt-card repetition.
- Manual advancement preserves banter.
- Slow/multipart/late/malformed replies, uncertain delivery, retries and reconnect.
- Timeout is neither guess nor refusal; disconnect is not voluntary departure.
- No provider secrets or private messages enter public assets or logs.
- Test three distinct character seats and then five if multi-Nomi rooms are pursued, with separate identities and server authority.

## Questions for Cardine

Would Nomi support an activity with private storyteller state and public table events? Is there a native structured action interface that avoids fragile chat parsing? What are the current delivery limits, identity scopes, acknowledgment/retry semantics and supported multi-Nomi conversation topology? What content/licensing review would the team want before considering community questions or a native version?

These are requests for clarification, not assumptions about Nomi's roadmap.

## Included files

- questions.json: complete portable 100-prompt bank with attribution and eligibility tags.
- QUESTION-SHELVES.md: the same collection for human review.

Authors retain existing rights; production use and licensing can be discussed separately. No license grant or official endorsement is implied by this handoff.

— Jack Tully Brannon
