# universal-humanizer

An agent skill for writing and editing any text a person will read. It removes AI-sounding patterns without changing facts, code, or the writer's voice.

Covered text: README and docs, code comments and docstrings, commit messages, PR and issue text, chat and email replies, forum and social posts, release notes, UI copy, error messages, reports, articles.

## Registers

The skill routes to one register and loads only that file:

| Register | File | Used for |
|---|---|---|
| `en` | `references/en.md` | English prose, and any non-Russian language |
| `ru` | `references/ru.md` | Russian prose: docs, README, letters, commits, comments, reports |
| `casual` | `references/casual.md` | Russian chat, comments, forums, DMs, social posts |

Shared rules live in `SKILL.md`: facts are locked, code and quotes are untouched, nothing is invented, and the default output is only the edited text.

## Install

Copy the folder into your agent's skills directory:

```sh
git clone git@github.com:shfaray/universal-humanizer.git ~/.agents/skills/universal-humanizer
```

OpenCode and other agents that read `~/.agents/skills` discover it from `SKILL.md`.

## Layout

```
SKILL.md                  router, shared rules, output contract
references/en.md          English pattern catalog (26 patterns)
references/ru.md          Russian editing guide, hard bans, register matrix
references/casual.md      casual Russian register
references/ru/            catalog, audit, review, scanner notes, edit log
references/casual/        register, platforms, checks, examples
scripts/                  deterministic RU scanner and metrics
```

## Scanner

`references/ru.md` can run `scripts/scan.py` to score Russian text before and after editing. It needs `razdel` and `pymorphy3`; without them the skill falls back to manual editing and says so only when asked for a score.

## Credits

Merged from three MIT-licensed skills:

- [blader/humanizer](https://github.com/blader/humanizer)
- [ilyautov/humanizer-ru](https://github.com/ilyautov/humanizer-ru)
- `casual-internet-writer-ru`

The English patterns derive from Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), maintained by WikiProject AI Cleanup.

## License

MIT. The upstream skills are MIT-licensed; their attribution is kept above and in `SKILL.md`.
