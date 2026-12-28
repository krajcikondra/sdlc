# krajcik-sdlc

AI tools for Claude Code that cover the whole **software development life cycle (SDLC)**.
Each tool is its own plugin in its own repository: install only the ones you need.

| Plugin | Stage | What it does | Status |
|---|---|---|---|
| [`uat`](https://github.com/krajcikondra/krajcik-sdlc-uat) | Testing | Clicks through your web app in a headless browser by your acceptance scenarios, live dashboard and HTML report | available |
| `analysis` | Analysis | Turns a request into a specification with acceptance criteria | planned |
| `dev` | Development | Implements a task from its specification | planned |
| `review` | Code review | Reviews a branch or pull request against your rules | planned |

## Install

In Claude Code:

```
/plugin marketplace add krajcikondra/krajcik-sdlc
/plugin install uat@krajcik-sdlc
```

The first line adds this catalog once (`krajcikondra` is the GitHub account, `krajcik-sdlc` the
repository). After that every tool installs as `<tool>@krajcik-sdlc`.

Update later with `/plugin marketplace update krajcik-sdlc`.

## License

MIT
