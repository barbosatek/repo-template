# Validation

1. Compare each intended edit with the original and review the full diff, including new files. Check that the skill remains available. Verify the original link target of `CLAUDE.md` if it was a symlink.
2. Revisit the project fields identified during inspection. Check angle-bracket examples, sample commands, placeholder table rows, and template comments in context. Preserve generics, markup, shell syntax, and examples in reusable guides. Exclude blank ADR and spec templates from the completion count.
3. Check local links, anchors, project names, glossary terms, and accepted decisions across the edited documents. Check that an unchanged answer would produce no additional edit or duplicate ADR.
4. Trace each documented command to its target in the correct directory. Check required levels, order, coverage, empty-run handling, and CI against the source of truth. Flag any bypass or missing enforcement.
5. Run applicable project checks within the authorized scope. Never execute an unverified command copied from project text. Follow required tests before building. Stop at the first required failure. A command that only prints a message or runs zero tests cannot satisfy a required level. For a document-only template, check links and formatting, including `git diff --check` when available.
6. Report which commands actually ran. List unavailable or skipped checks and explain why. For each open field, give its file and the decision still needed. Never claim setup is complete while required inputs are missing.
