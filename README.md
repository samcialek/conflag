# conflag ??

Minimal config merging for Python. Loads YAML, TOML, and environment variables into a single, flat namespace. Zero dependencies beyond the stdlib (tomllib in 3.11+, optional PyYAML).

## Install

```
pip install conflag
```

## Quick start

```python
from conflag import load

cfg = load(
    "defaults.toml",       # base config
    "local.yaml",          # overrides (gitignored)
    env_prefix="MYAPP_",   # MYAPP_DB_HOST -> db.host
)

print(cfg.db.host)  # "localhost" or whatever env says
```

## Features

- **Layered merging** — later sources override earlier ones, deep-merged
- **Env var mapping** — APP_FOO_BAR maps to oo.bar automatically
- **Dot-access** — cfg.section.key just works (also subscriptable)
- **Type coercion** — env strings are coerced to match the type in your base config
- **Frozen by default** — config is immutable after load, no surprise mutations

## Why not X?

I like [dynaconf](https://github.com/rochacbruno/dynaconf) and [OmegaConf](https://github.com/omry/omegaconf) but wanted something smaller that I fully understand. This is ~300 lines.

## License

MIT
