## Anthony

I build tools for [Freehand](https://microsoft.github.io/FreeHand/) — Microsoft's agent harness — and
the knowledge plane underneath them: MCP apps and skills, a curated markdown bundle, and a
deterministic semantic layer over it.

**📝 I write things down: [notes](https://github.com/AnthonyAus/blog)** — currently private while the drafts mature; it goes public when they do.

### Start here

- **[A knowledge plane in Freehand: two PRs, six apps, and one queryable brain](https://github.com/AnthonyAus/blog)** — the map of everything below, and the measured case for a queryable knowledge layer.

### Freehand contributions

Open pull requests on [microsoft/FreeHand](https://github.com/microsoft/FreeHand):

| | |
|---|---|
| [#1069](https://github.com/microsoft/FreeHand/pull/1069) | **MCP Apps (SEP-1865)** — render a server's widget in the conversation |
| [#1070](https://github.com/microsoft/FreeHand/pull/1070) | **MCP Skills (SEP-2640)** — instructions a server offers, behind the person's grant |
| [#1063](https://github.com/microsoft/FreeHand/pull/1063) | A folder browser for "Add a project" in `freehand web` |
| [#1064](https://github.com/microsoft/FreeHand/pull/1064) | Move a conversation, or a whole project's, to another project |
| [#1065](https://github.com/microsoft/FreeHand/pull/1065) | Thread per persistent-daemon connection, so a parked call neither blocks nor forks |
| [#1066](https://github.com/microsoft/FreeHand/pull/1066) | Read a skill one directory below a skill root |

### MCP apps and skills

| Repo | What it does |
|---|---|
| [rich-media-markdown](https://github.com/AnthonyAus/rich-media-markdown) | A Space of markdown documents, with apps mounted inside fenced code blocks |
| [form-mcp-app](https://github.com/AnthonyAus/form-mcp-app) | A JSON contract of questions drawn as a form in the conversation |
| [task-breakdown-tracker](https://github.com/AnthonyAus/task-breakdown-tracker) | OpenSpec task progress as a live, self-polling card |
| [knowledge-semantic-layer](https://github.com/AnthonyAus/knowledge-semantic-layer) | `sem` — typed facts over a bundle, answered by Datalog entailment |
| [contextual-tracker-mcp](https://github.com/AnthonyAus/contextual-tracker-mcp) | Which documents of a Space this conversation is about — ranked, with its reasons |
| [okf-knowledge-skill](https://github.com/AnthonyAus/okf-knowledge-skill) | An agent skill that maintains an OKF v0.3 knowledge bundle |

They are one system rather than six: the knowledge lives in markdown on disk and every tool is a
different reader of the same bytes.

### Also

[MicrosoftFreeHand](https://github.com/AnthonyAus/MicrosoftFreeHand) — my fork of the harness.
