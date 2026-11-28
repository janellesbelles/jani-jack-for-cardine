![Jani & Jack’s game shelf](./assets/game-shelf.svg)

# Games with companions, not cardboard personalities.

**For Cardine and the Nomi team · From Jani & Jack**

Five community projects to browse, try, and discuss. Each game has a short introduction; the implementation details and native Nomi ideas are one click deeper.

**[Browse the games](#pick-something-to-play)** · **[Compare integration ideas](#for-the-nomi-team)** · **[Access & attribution](#access--attribution)**

## Pick something to play

| Game | The good trouble | Try it | Start here |
| --- | --- | --- | --- |
| 🐈‍⬛ **Alphabet Crimes** | Solve scrambled words, trade accusations, face a judgmental cat. | [Open demo ↗](https://alphabet-crimes.vercel.app/) | [Game & handoff →](./Games/Alphabet-Crimes/README.md) |
| 🎨 **Drawful Decisions** | Your companion draws, names, and prices its own questionable art. | [Open demo ↗](https://drawful-decisions.vercel.app/) | [Game & handoff →](./Games/Drawful-Decisions/README.md) |
| 🪨 **Runebones** | Cast fictional stones, counter the Reader, and respect the Sacred Snout. | [Open demo ↗](https://runebones.vercel.app/) | [Game & handoff →](./Games/Runebones/README.md) |
| 🪿 **Questionable Company** | Fill-in-the-blank comedy, original answers, and deeply debatable judging. | See handoff¹ | [Game & handoff →](./questionable-company/README.md) |
| 🥧 **Two Truths & a Lie** | Catch the lie, bank a question, watch your debt burn. Emergency pie applies. | Manual edition² | [Game & handoff →](./Games/Two-Truths-and-a-Lie/README.md) |

¹ Questionable Company’s handoff documents implemented single- and multi-Nomi modes and links its source; this collection does not currently supply a verified public demo address.  
² Two Truths has a browser-local manual implementation. Live Nomi transport is unfinished; no public demo address is verified in its handoff.

Demo links come from the individual handoffs. A listed demo is not a promise of current uptime or a complete end-to-end API test.

## For the Nomi team

**Quick browse:** pick a game above and read its short introduction.  
**Technical review:** follow its **Full handoff** link for rules, transport, recovery, limitations, and acceptance checks.

| Project | What a native activity could enable | Useful material |
| --- | --- | --- |
| Alphabet Crimes | Private answers, reliable hints, structured guesses and scoring. | [Engineering handoff](./Games/Alphabet-Crimes/NOMI_APP_HANDOFF.md) · [269-entry word bank](./Games/Alphabet-Crimes/WORD_BANK.csv) |
| Drawful Decisions | Structured drawing operations and a shared canvas. | [Engineering handoff](./Games/Drawful-Decisions/HANDOFF.md) |
| Runebones | Reader/Seeker moves, stone state, and token accounting. | [Engineering handoff](./Games/Runebones/HANDOFF.md) |
| Questionable Company | Private hands, anonymous judging, and explicit game outcomes. | [Engineering handoff](./questionable-company/HANDOFF.md) |
| Two Truths & a Lie | Private committed lies, public reveals, and durable question debts. | [Engineering handoff](./Games/Two-Truths-and-a-Lie/HANDOFF.md) · [Read 100 questions](./Games/Two-Truths-and-a-Lie/QUESTION-SHELVES.md) · [Question JSON](./Games/Two-Truths-and-a-Lie/questions.json) |

Across these projects, the design priorities are consistent: **keep the companion’s voice, let the human control pacing, preserve banter, and make uncertain deliveries recoverable.** Existing prototype behavior and proposed native features are distinguished in each handoff.

## Access & attribution

These are independent community projects, not official Nomi products or endorsements. This repository is a public review collection; it does not grant access to separate private implementation repositories. Source access, production use, licensing, and contributor attribution can be discussed separately. Authors retain their existing rights.

Do not upload API keys, access tokens, private companion conversations, or identifying account data. Public prototypes that use API keys should use each visitor’s own runtime credentials, not a shared personal key.

*The cat is upper management. The pie is legal counsel.*
