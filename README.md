# taskchampion-py-wheels

Wheel builds of [taskchampion-py](https://github.com/GothenburgBitFactory/taskchampion-py)
for Python versions upstream has not released yet.

## Why

The latest upstream release (2.0.2, PyPI) pins pyo3 0.22, which refuses
Python 3.14 and later — installing it there means building the sdist, and that
build fails before it starts. Upstream master carries pyo3 0.29 and builds
fine, but consuming it as a git dependency breaks CI images such as
`python:3.15-slim`, which have neither `git` nor a Rust toolchain.

This repo turns the pinned upstream commit into a wheel published on this
project's PyPI registry, which the juke-oss group index aggregates. Its
consumer, `therese-plugin-taskwarrior-coding`, then resolves a plain binary
wheel — no git, no Rust, no source override:

```toml
[[tool.uv.index]]
name = "juke-oss"
url = "https://gitlab.com/api/v4/groups/151643676/-/packages/pypi/simple"
explicit = true

[tool.uv.sources]
taskchampion-py = { index = "juke-oss" }
```

The wheel carries upstream's MIT license (`licenses/LICENSE` in its
`dist-info`).

## Publishing a version

1. Point `TASKCHAMPION_REF` (`.gitlab-ci.yml`) at the upstream commit to build.
2. Tag this repo with the version that commit's `pyproject.toml` declares
   (e.g. `2.0.2.1`). The pipeline builds the wheel, checks the version matches
   the tag, and publishes it.

The wheel is tagged `linux_x86_64` (built against the image's glibc, not
manylinux): fine for debian-based CI and production images, not portable
beyond them. Upstream's own GitHub Actions artifacts carry manylinux wheels
for the same commits if wider portability is ever needed (90-day retention,
fetchable without an account via nightly.link).

## Sunset

Delete this repo once upstream publishes a 3.15-compatible release. At that
point, in `therese-plugin-taskwarrior-coding`, drop the `taskchampion-py` entry
from `[tool.uv.sources]` and re-lock.
