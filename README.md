# AGENTS.md

A template for new repositories. It gives each one an `AGENTS.md` with shared rules for coding agents, and a `.gitignore` that keeps `plans/` out of git.

## Start a repository

On GitHub, click **Use this template**. Or:

```
gh repo create <name> --private --template joshwlivingston/AGENTS.md
```

Then replace this README, and add the repository's own rules under "This project" in `AGENTS.md`.

## Work with it

- Issues get drafted during other work.
- `plan N` in a new session writes `plans/N.md` for issue N.
- `execute N` in a new session follows `plans/N.md` to a pull request.

## License

Copyright (c) 2026 Josh Livingston. [MIT License](https://opensource.org/license/mit).
