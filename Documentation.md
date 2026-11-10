# TACTIC Stream documentation

GitHub Wiki: [English](https://github.com/listyque/TACTIC-Stream/wiki/Home) · [Русский](https://github.com/listyque/TACTIC-Stream/wiki/Home-ru).

This is the entry point for maintained TS documentation. Stream owns the server,
core data model, transports and browser UI. Handler is an independent desktop
client; its Python objects and local execution are not server APIs.

| Need | Start here |
| --- | --- |
| Visual presentation | [English](https://github.com/listyque/TACTIC-Stream/blob/main/README.md) · [Русский](https://github.com/listyque/TACTIC-Stream/blob/main/README.ru.md) |
| Product, workflow, docks and administration | [Full product tour](https://github.com/listyque/TACTIC-Stream/wiki/Tour-product-tour) · [Русский](https://github.com/listyque/TACTIC-Stream/wiki/Tour-product-tour-ru) |
| Built-in project assistant | [Presentation](https://github.com/listyque/TACTIC-Stream/wiki/Tour-assistant) · [Русский](https://github.com/listyque/TACTIC-Stream/wiki/Tour-assistant-ru) |
| Custom dashboards and page authoring | [Presentation](https://github.com/listyque/TACTIC-Stream/wiki/Tour-dashboards) · [Русский](https://github.com/listyque/TACTIC-Stream/wiki/Tour-dashboards-ru) |
| Built-in Help | [Presentation](https://github.com/listyque/TACTIC-Stream/wiki/Tour-help) · [Русский](https://github.com/listyque/TACTIC-Stream/wiki/Tour-help-ru) |
| Project Knowledge Base | [Presentation](https://github.com/listyque/TACTIC-Stream/wiki/Tour-knowledge-base) · [Русский](https://github.com/listyque/TACTIC-Stream/wiki/Tour-knowledge-base-ru) |
| Install and run Stream | [Application README](https://github.com/listyque/TACTIC-Stream/wiki/Development) |
| Understand source ownership | [Architecture](https://github.com/listyque/TACTIC-Stream/wiki/Architecture) |
| Configure projects through an external administrator agent | [Agent start](https://github.com/listyque/TACTIC-Stream/wiki/Administrator-agent), [MCP connection and implemented tools](https://github.com/listyque/TACTIC-Stream/wiki/MCP-connection), task-specific [source references](https://github.com/listyque/TACTIC-Stream/wiki/Server-API-references) |
| Server API and core structures | [TS API map](https://github.com/listyque/TACTIC-Stream/wiki/Server-API-references#ts-server-api), [core model](https://github.com/listyque/TACTIC-Stream/wiki/Help-core_model) |
| Compatibility with original TACTIC | [Compatibility and verification](https://github.com/listyque/TACTIC-Stream/wiki/TACTIC-compatibility) |
| Shared QML/Vue descriptions and controls | [Frame contracts](https://github.com/listyque/TACTIC-Stream/wiki/Frame) |
| Install, package, upgrade or restore | [Delivery guides](https://github.com/listyque/TACTIC-Stream/wiki/Installation) |
| Use the web application | [Product Help catalogue](https://github.com/listyque/TACTIC-Stream/blob/main/tactic_stream/frontend/public/help/index.json) |
| Work with Handler's native API | [TH API](https://github.com/listyque/TACTIC-Handler/wiki/Handler-Python-API), [TH documentation](https://github.com/listyque/TACTIC-Handler/wiki/Documentation) |

## Source and generated files

- `src/pyasm`, `src/tactic`: native TACTIC core, domain operations and compatibility.
- `src/tactic_stream/server`: server transports, application services and lifecycle.
- `frontend/src`: editable web UI; `frontend/public/help`: web Help sources.
- `src/tactic_stream/web`: versioned built resources shipped in wheels. Rebuild them
  through the frontend build; they are not an expendable cache.
- `src/tactic_stream/shared_ui`: Stream's portable Frame source. Handler ships its
  own checked copy; neither installation imports the other checkout.
- `tests`, `tools`, `benchmarks`: maintained checks and drivers. Checked-in fixtures
  belong beside their consumer; generated `tools/*/output` and temporary results
  are ignored.
- `data`, `.venv`, frontend dependencies and installed browser caches are local
  runtime/development state. Do not sweep them up as unused source.

Write engineering documentation in English. Keep EN/RU product Help and localization
with their owning product. A new document must have a clear audience and a link from
this index or its domain index. Update an existing contract before adding another.
Keep engineering rules in AGENTS and administrator instructions in `admin_agent`.
Backlog, handoffs, dated audits and acceptance results belong in the workspace's
local `agent-work/` archive, outside both Git repositories and release bundles.
