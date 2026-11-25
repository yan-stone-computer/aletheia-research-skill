# Round 4 — Packaging and Discoverability

Scope: marketplace identity, plugin identity, icons, skill metadata, links, nested repositories, old branding.

Checks:

- Marketplace and plugin both use `aletheia-research`.
- Display name is `Aletheia Research`; version is `2.0.0`.
- Marketplace source resolves to `./plugins/aletheia-research`.
- Composer icon and logo resolve to `assets/aletheia-mark.svg`.
- 14/14 skills pass `quick_validate.py`.
- All relative Markdown links resolve.
- No nested `.git` repository remains inside the packaged sources.
- The root skill label was upgraded to `Aletheia Orchestrator`.

Fixes:

- Removed the last visible “科研全流程” branding from the plugin entry.
- Updated README and source catalog to match the English product name.

Result: PASS.
