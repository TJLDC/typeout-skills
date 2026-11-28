[TypeOut](https://trytypeout.com/en/?utm_source=github&utm_medium=directory&utm_campaign=skills-repo) — an iPhone app that speaks for you, and listens for you.

# typeout-skills

Agent skills for augmentative and alternative communication (AAC) — the part that
happens **before** someone walks into a room to speak.

The gap TypeOut lives in: a person who can read and type can order a coffee with a
phone, but only if the phrases are already there. Typing a sentence from scratch
while a cashier waits does not happen. These skills produce the phrases in advance,
written so a speech synthesiser can say them without mangling them.

## Skills

| Skill | What it does |
|---|---|
| [`aac-phrase-board`](skills/aac-phrase-board/SKILL.md) | Turns a situation into a board of 8-15 tap-ready phrases, in the order the conversation happens, plus the repair lines ("say that again") that carry more of the exchange than the topic phrases do. Includes a [phrase bank](skills/aac-phrase-board/references/phrase-bank.md) and a list of wording that breaks text-to-speech. |

## Install

Claude Code, Codex, Cursor and other clients that read `SKILL.md`:

```sh
npx skills add TJLDC/typeout-skills
```

Or copy the skill folder into your client's skills directory:

```
skills/aac-phrase-board/
```

## Example

Ask for a board:

```
Pharmacy counter, adult, Japanese, the pharmacist usually talks too fast
```

You get three sections — opening, the errand, and what to do when it goes wrong —
each phrase short enough to tap, ordered the way the conversation actually runs.
The phrases are plain text, so they can go straight into a phone that speaks.

## Scope

These skills produce phrases for people who read and type. They are not for
children who cannot read yet, symbol-grid users, or anyone who needs eye-gaze or
switch access. Each skill says so in its own words rather than pretending
otherwise.

## License

MIT. See [LICENSE](LICENSE).
