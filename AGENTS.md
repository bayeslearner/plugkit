# plugkit

## What this is

A plugin and dependency-injection kernel for Python, published from this repository as `plugkit`. Every registration returns its undo, and the fiber — the object representing a plugin's lifetime — owns it and calls it on unload; hot reload, dependency-driven activation and safe implementation swapping follow from that. Components stay plain classes: they import nothing from the kernel and are constructible in a test with no fixtures.

## Decided: do not substitute

These are recorded as fixed in the files named.

| Part | The rule | Recorded in |
| --- | --- | --- |
| Provenance | The kernel in `src/plugkit/cordis/` derives from Cordis (MIT) by way of the cordis-py port; what is ours is listed, and the docs lead with what the project does, not its provenance | `src/plugkit/VENDORED.md` |
| Semantics | Matching Cordis's semantics is deliberate: DeepSeek Harness's documentation is the working specification for anything built here | `docs/design/kernel-architecture.qmd` |
| Dependencies | Zero required dependencies (`dependencies = []`); every extra installs something a module imports, and each degrades rather than fails | `pyproject.toml` |
| Tiers | There is no platform tier: config and logging are ordinary plugins. The kernel's only built-in service is `ctx.logger` | `docs/design/kernel-architecture.qmd` |
| Import direction | Nothing in `cordis/` may import from `services/` | `docs/design/kernel-architecture.qmd` |
| Compatibility | No shims and no dual paths; when behaviour changes, replace rather than accrete | `docs/design/kernel-architecture.qmd` |
| Packaging | Distributed as a GitHub release, not PyPI; downstreams pin the tag | `docs/steering/pillars.md` |

## Read first

1. `README.md` and `docs/steering/pillars.md`: what the kernel provides and what the project lives or dies on.
2. `docs/design/kernel-architecture.qmd`: the anchor every sprint conforms to.
3. `src/plugkit/VENDORED.md`: what was vendored, why, and every change made to it.
4. `docs/design/why-not-ipopo.qmd` and `docs/design/what-it-does-not-replace.qmd` — the comparisons that explain what this is not.
5. `docs/guide/00-why.qmd`: the user-facing book, which runs from why it exists.

## Where the work stands

Look here; this file does not say.

- Sprints: `specs/`, one directory per sprint. The head of the queue is the lowest-numbered spec whose frontmatter is not `status: CLOSED`.
- Pillars and their measured state: `docs/steering/pillars.md`.
- Design anchors: `docs/design/`. The book: `docs/guide/`.
- Dated records: `docs/history/`. Changelog: `CHANGELOG.md`.

## Rules for this project

- Load `work-discipline` and `spec-driven-dev` before the first tool call; add `deepseek-harness` when working on anything that mirrors a dsh subsystem.
- `test_conformance.py` is the gate: 17 assertions traced to `vendor/cordis/src/*.ts`. Run it first when taking any upstream change.
- `test_bare_install.py` is the release gate: a module-level import of a third-party package breaks `import plugkit` for a plain `pip install`, and this test hides the extras in a subprocess to catch it.
- Components stay plain objects. A class the kernel wires imports nothing from `plugkit`; `Service` is for plugins that are kernel surface, and application code uses `provide()`.
- A test asserts the property a feature exists to provide, not its API surface.
- Watch for the callable-attribute hazard: reading a service through a context rebinds its methods onto the caller's view, so the discriminator for ownership is whether the name lives in the instance `__dict__`.
- Docs lead with what the project does and keep provenance in its own section; do not let them claim more than the vendored split.

## Layout and commands

- `src/plugkit/cordis/`: the kernel; nothing above it may be assumed present.
- `src/plugkit/binding.py`: `provide()` and `@plugin`, the kernel-aware wiring layer. `signals.py`: Signal, Computed and Effect, a standalone library. `introspect.py`.
- `src/plugkit/services/`: ordinary plugins with no privileged status — config, reactive, supervision, tools. `examples/`: `typed_plugin.py`, `alternative_binding.py`. `tests/`.
- `specs/`, `docs/`, `scripts/`. `dist/`: built releases.

```bash
uv run --extra dev pytest src/plugkit/tests -q                          # the gate
uv run --extra dev --with pyright pytest src/plugkit/tests/test_typing.py
uv add <pkg>                                                            # never pip or poetry
python3 ~/.agents/skills/work-discipline/scripts/agents_lint.py .
```

`--extra dev` is not optional: it carries pytest and pyyaml, without which fifteen loader, include and config tests fail. It is the same set CI installs with `pip install -e ".[dev]"`, so the local gate and the CI gate are one gate.
