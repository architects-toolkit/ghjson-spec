# Agent Notes

## Spec-first ordering

This repository is the **authoritative source** for the GhJSON format.
When a change touches both `ghjson-spec` and `ghjson-dotnet`, do the spec
work first (schemas + docs + changelog here), then port the contract into
`ghjson-dotnet` and commit in that order so the spec commit always precedes
the implementation commit.

## Canonical schema copies

`ghjson-dotnet` embeds a byte-identical snapshot of `schema/` under
`src/GhJSON.Core/Validation/Schemas/v<version>/`. After changing any schema
here, refresh the embedded copy (run `tools/Sync-Schemas.ps1` in
ghjson-dotnet, or copy the files verbatim) — the two must never diverge in
content, only in location.

## Extension key naming convention

Extension keys use the `plugin.topic` format — a plugin short name plus a
capability topic describing what the extension captures (e.g.
`octopus.solver`, `metahopper.selection`, `urbano.state`,
`human.valuelist`, `smarthopper.state`).

- The `gh.` prefix is **reserved** for objects that ship with
  Grasshopper/Rhino itself (e.g. `gh.valuelist`, `gh.galapagos`,
  `gh.ghpython`, `gh.cluster`). Verify nativity by which `.gha` ships the
  type before assigning a `gh.` key.
- Third-party plugins MUST NOT use `gh.`; publish `<plugin>.<topic>` keys.
- Renaming a key means renaming the schema file
  (`schema/v1.0/extensions/<key>.schema.json`), its `$id`/`title`, the
  `extensions.schema.json` registry entry, every doc/example reference, and
  the embedded copy + handler `ExtensionKey`/`SchemaExtensionUrl` in
  ghjson-dotnet.

## Changelog & docs

Keep `CHANGELOG.md` `[Unreleased]` updated (Keep a Changelog sections) for
schema, contract, and naming changes. Keep `docs/` in sync: extension
payloads are documented in `docs/extensions.md` §5 and summarized in
`docs/specification.md` §7; `docs/gap-analysis.md` records verification
status.
