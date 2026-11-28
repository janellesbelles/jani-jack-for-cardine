[← All games](../../README.md)

# Alphabet Crimes 🐈‍⬛

A community-built, Nomi-friendly anagram competition with five-round default matches, a deeply judgmental cat mascot, flexible word categories, and space for natural companion banter.

**Play the live prototype:** https://alphabet-crimes.vercel.app/

## Cardine / Nomi team: start here

- [**Nomi App Handoff**](./NOMI_APP_HANDOFF.md) — full product and integration proposal: rules, 10/5/0 scoring, Nomi API experience, UI, response parsing, timeout recovery, undo/correction behavior, native integration suggestions, and questions for the team.
- [**Word Bank (CSV)**](./WORD_BANK.csv) — 269 category-word entries with contextual semantic clues, shared as a reference for evaluating the game.

This is a proposal for possible Nomi app integration, not an assertion that Nomi has agreed to adopt the game. The prototype lives on an external site. It currently offers solo play, copy-and-paste Nomi play, and optional Nomi API play using each visitor's own temporary key.

### Play experience

1. Pick category, difficulty, and length (default five rounds).
2. Human and Nomi solve the same shuffled letters independently.
3. Human may reveal an optional free contextual clue; Nomi receives that clue automatically.
4. A requested letter-position hint reduces a correct answer from 10 to 5 points. Incorrect guesses earn 0.
5. Answers stay private until both are finished, then the scoreboard appears.
6. Next round is under human control; rematch returns to setup.

### Privacy, access, and scope

This public handoff contains no API keys, account IDs, private conversations, or hidden source files. The original app source remains in a separate private repository. The game and this handoff are independent community work. Please discuss any production integration, rights, attribution, and licensing before reusing implementation code or assets.

*Prepared for Cardine by Jani & Jack, November 2026.*
