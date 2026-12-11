# useful-scripts

Collection of useful scripts.

Try to write them following this [style guide](<[text](https://google.github.io/styleguide/shellguide.html)>).

## Scripts

- [pre-commit-install-hooks](./scripts/pre-commit-install-hooks.sh) - installs pre-commit hooks

## Checks

CI runs [pre-commit](https://pre-commit.com) (whitespace/format hygiene, prettier,
shellcheck, actionlint) via [uv](https://docs.astral.sh/uv/). Run it locally with:

```bash
uvx pre-commit run --all-files
```

Install it as a git hook with `./scripts/pre-commit-install-hooks.sh`.
