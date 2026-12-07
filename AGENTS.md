# Mk2 Localization Project Guidelines

- Read [README.md](README.md), [MEMORY.md](MEMORY.md), the [standards](localization_standards.md), and the [plan](localization_project_plan.md) before editing.
- Target the Japanese PS3 export for BLJM60992. Review the surrounding Japanese, speaker, and scene before writing idiomatic Simplified Chinese. Use the [glossary](analysis/neptunia_glossary.json) for shared names. Record evidence for new terminology and seek review when a shared name conflicts with the first game's translation.
- Edit only `entries[].zh` in the working JSON. Preserve the UTF-8 encoding, CRLF line endings, record order, original Japanese, identifiers, controls, and all extraction metadata. Use the initial corpus commit for structural comparisons.
- Keep scenes together and keep each planned translation batch at or below 1,000 records. Review UI, database, choice, narration, and dialogue strings in their own contexts. Verify repeated text at each destination before reusing a translation.
- Check source alignment, control tokens, placeholders, terminology, and meaning before accepting a batch. Record intentionally retained source entries by stable ID. Update the [plan](localization_project_plan.md) and [change index](localization_modification_index.md) in the same commit as accepted work.
- Store scratch exports under `tmp/`. Track project inputs and release deliverables when available and authorized for inclusion. Keep game binaries and credentials outside Git.
- Record durable decisions and verified engineering constraints in [MEMORY.md](MEMORY.md).
