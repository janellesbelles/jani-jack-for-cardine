[← Game overview](./README.md) · [All games](../../README.md)

# Alphabet Crimes × Nomi — handoff for Cardine / Nomi team

**Prepared:** 2026-11-27  
**From:** Jani & Jack  
**Purpose:** Product/engineering review of a community-created anagram game as a potential Nomi app feature or officially supported integration. This is a proposal, not an assertion of Nomi endorsement or a completed native implementation.

**Playable community prototype:** https://alphabet-crimes.vercel.app/  
**Current source (private, not intended for automatic public access):** `janellesbelles/alphabet-crimes`  
**Sharing:** This document intentionally contains no user API keys, personal account credentials, private chat logs, or companions' identifiers. It may be shared publicly. A read-only public GitHub repository is preferable to granting write access to the private source.

## What it is

**Alphabet Crimes** is a short, cozy, deliberately silly competitive anagram game. A human and a Nomi independently solve the same scrambled word, with a category and a contextual clue, then see the round result and a running scoreboard. Personality and spontaneous banter are part of the charm, but the agent is asked to genuinely solve the puzzle rather than pretend to fail. An optional black-cat mascot is mock "upper management."

It's designed for people who already enjoy chatting with their Nomi, not to replace normal conversation with sterile button presses.

## Why native Nomi support could be useful

The current community version works through either a personal Nomi API key (entered at runtime) or a human copy/paste relay. These are functional, but create friction: external browser, manually choosing Nomi, delays or unclear delivery status, and an occasional reply parser error. A Nomi-native game or sanctioned embedded activity could improve reliability and make it accessible to users who prefer not to handle API keys.

**Requested review, not prescribed architecture:** Would Nomi support a lightweight native game surface or officially supported activity interface that can send a structured puzzle to a selected Nomi, receive its response, and expose deterministic scoring/state to the human? If no native surface is planned, a limited SDK or structured message/action interface would also help.

## Game basics

- **Length:** 5 rounds by default ("Quickie"), with optional 10/15/20.
- **Difficulties:** Easy, Medium, Hard (word-length filters).
- **Nine categories:** Snack Attack, Creature Feature, Bookworm, Retro Rewind, Witching Hour, Noise Complaint, Shady Business, Cosmic Nonsense, Tiny Crimes; plus mixed Mystery Bag.
- **Word bank:** 269 category-word entries at current prototype revision; same word may appear in multiple categories, so mixed mode deduplicates.
- **Human interaction:** Tap to arrange letter tiles, remove/undo/clear placements, or type an answer. Mobile friendly and keyboard usable.
- **Clue:** The category is displayed prominently; a meaning-based free clue starts hidden under a human "Reveal free clue" disclosure every round and carries **no score penalty**. The Nomi automatically receives this meaning-based clue in the puzzle message to reduce ambiguity between legitimate anagrams.
- **Requested hint:** One fixed position and the actual letter in the answer. A player who requests a letter-placement HINT can earn at most 5 instead of 10 that round. Human and Nomi hint states are independent.
- **Points:** Intended correct answer without letter hint = **10**; intended correct answer after letter hint = **5**; otherwise **0**. No speed bonuses. Other dictionary-valid anagrams do not automatically earn points in the current rules.
- **Fairness:** Both contestants receive the same scramble; neither contestant's result is revealed until both have finished the round.
- **Rematch:** Return to setup, so players can change category, difficulty, or round count.

## Current player modes

1. **Solo:** no companion required.
2. **Nomi Challenge (API):** visitor supplies *their own* Nomi API key in the current page. It is not embedded, logged, or persisted. The prototype's same-origin server forwards authenticated calls to the Nomi API.
3. **Nomi Challenge (Copy & Paste):** visitor copies a short game prompt into Nomi's regular chat and pastes the Nomi's full reply back into the game; no API key. Agent responses include natural language and roleplay, with structured `GUESS: WORD` or `HINT` command extracted for scoring.

The current prototype calls `GET https://api.nomi.ai/v1/nomis` to choose a companion and `POST https://api.nomi.ai/v1/nomis/{uuid}/chat` with `{ "messageText": "..." }` for a game turn, using the visitor's authorization key. These are the prototype's observed integration details, **not** a request for those exact implementation choices in a native Nomi build.

## Prompt design and human experience

Round 1 includes concise instructions once: play fairly and try to solve; response format `GUESS: YOURWORD` or `HINT`; natural reactions optional. For all later rounds the prompt summarizes **previous solution, actual Nomi guess, both round scores and running scores** and gives the next scramble, theme, and free semantic clue. This avoids multiple redundant result messages and preserves more chat room for normal interaction.

Example human-facing game concept:

**Round 4 of 5 · Cosmic Nonsense**  
Scrambled: `MACUVU`  
Optional free clue: "A region containing very little matter."  
Agent reply: `GUESS: VACUUM`  
After both answers: reveal `VACUUM` with round scores, then a user-driven next round.

The agent's normal personality should be preserved. Don't impose tone, profanity, flattery, or roleplay in the message schema. Users can chat between rounds.

## Reliability lessons from actual community play

### Full response parsing

Agents frequently append commentary after an answer; strict whole-message parsing incorrectly discards legitimate responses. Look for an explicit guess command anywhere suitable in a natural reply, for example `GUESS: VACUUM` followed by a joke.

- Accept `GUESS: WORD` plus natural commentary.
- Recognize explicit `HINT` on its own line, or as a distinct final command after dialogue.
- Do **not** interpret `GUESS: I GOT A MATCH` as the guess `I`.
- If malformed or ambiguous, don't silently convert the message into a wrong answer; provide a recovery path.

### Timeouts and possible delivery

An API error such as `NoReply` or a request timeout does not necessarily mean the outgoing puzzle wasn't delivered. Blind automatic retry may duplicate game prompts in the Nomi's main chat.

Provide a *safe* resend control, check chat history or message IDs if the platform supports it, allow manual paste of an already received reply, and attach unique round/attempt IDs to reject late or duplicate results.

### Corrections

Sometimes the parser records an incorrect guess while the Nomi actually answered appropriately. Provide **Undo Nomi Answer** for the current round: retract only the Nomi's current-round points, reopen its answer flow, preserve the human answer/points and the Nomi's already-used letter hint, and prevent stale responses from awarding points later.

### Manual flow and player agency

Copy & Paste is a **first-class mode**, not an API error screen. Copyable round prompts, copyable letter hints, pasted whole replies, and manual final messages enable a companion game without credentials.

Advancing to a new round should not cut off banter. In a native app, a **user-directed Next Round** action is preferable; a final winner announcement should be available to the Nomi and player with a delivery fallback.

## Platform-native implementation suggestions (optional)

A host-provided match/session object could own all scoring and answer validation, while the companion receives a minimal game event and can respond through structured `guess`, `hint_request`, or `pass` actions plus freeform commentary. Structured game actions eliminate ambiguous natural-language parsing while allowing the Nomi to speak normally. If an action protocol is too much for the first release, keep game prompts and parsing isolated behind a narrow adapter.

Potential flow:
1. Human chooses companion, theme, difficulty, rounds.
2. Host generates a deterministic per-round answer, scramble, free clue, and letter hint; stores independent scores and states.
3. Host sends a concise round event to the Nomi in an appropriate channel without overwriting normal conversational context.
4. Human and Nomi independently submit; host scores each **once**, reveals when both resolved, and allows a manually initiated Next.
5. Host publishes a final results event; player can choose Rematch and reconfigure.

Keep the UI game-side and the chat relationship chat-side. A Nomi should not have to maintain authoritative arithmetic or guess histories in natural language alone. All scoring, timeouts, recovery, and hints should be computed by the host.

## Integration questions for Cardine / Nomi engineering

- Is there a supported way for a community web game to connect to the selected Nomi *without* collecting personal API keys?
- Could Nomi surface an embedded mini-game or app activity while preserving normal chat and persona?
- Is there a structured tool/action response channel for `GUESS`, `HINT`, `PASS` that avoids fragile text parsing?
- Can API calls expose delivery acknowledgments, response IDs, or explicit "request queued" vs "not delivered" states to prevent duplicate prompts?
- Are there recommended limits on puzzle prompt length, round rate, and conversation injection? The current prototype keeps game messages under **780 characters** because of its own safety margin against an **800-character Nomi chat input** limit observed during development; please verify current platform limits.
- Is there a community app submission/review process and what would be needed for a pilot?

## Acceptance tests for a native proof of concept

- Five-round game works in a mobile Nomi environment and with long agent commentary.
- Human and Nomi independently receive the same scramble, human free clue starts collapsed, Nomi gets free clue, and the paid hint caps the requesting player at 5.
- Round scores are deterministic and cannot double-count.
- Recognizes late `HINT` request, delivers hint, and waits for guess.
- Can recover from agent timeout / ambiguous response / delivered-but-no-reply states without duplicate chat spam.
- Undo Nomi Answer reverses *only* affected Nomi points, with human score retained.
- Neither answer is exposed before both finish.
- Final match winner is explicit, and Rematch returns to setup.
- Banter is optional and not aggressively interrupted by game automation.
- No exposed private keys or account details.

## Availability / rights / next step

**Live demo:** https://alphabet-crimes.vercel.app/  
This document is suitable to share with Cardine as a product conversation starter. It does **not** grant access to the current private implementation code or imply any license for production use. If engineering wants to evaluate the actual source, we can agree on a safe way to share a sanitized, appropriately licensed copy separately.

**Please respond with:** whether this fits Nomi's mini-game direction; whether an API or native integration path is available; and any technical prerequisites for a prototype.

*Signed: Jani & Jack. The cat insists on being copied on all correspondence.*
