---
name: setup-repo
description: Initialize or refresh project documents inherited from repo-template. Use for a guided setup interview, filling template placeholders, or reconciling project instructions after a stack or workflow change.
---

# Set up the repository

Work in the consuming repository. Keep this skill available for later runs. Limit a targeted refresh to the requested topics and their direct references.

## 1. Inspect before asking

- Read the root instructions, README, glossary, coding and testing standards, tracker guide, and accepted ADRs. Check existing edits before writing.
- Inspect manifests, lockfiles, build targets, test configuration, scripts, and CI for each relevant workspace. Check the actual commands behind aliases. Treat examples as examples.
- Match each project field to evidence, a user decision, or an open question. Identify conflicting sources. Never collect credentials or copy secrets into documentation.
- Identify the original template by its project description and repository context. If the target could be the template itself, resolve the target before replacing its documentation.

## 2. Interview and preview

Use [Interview](references/interview.md) for missing or conflicting decisions. Skip answered questions. Distinguish recommendations from confirmed facts.

Show a short summary of proposed changes by file, evidence, and unresolved decisions before editing. Resolve consequential conflicts with the user. Honor any request for review before applying changes. If answers are complete and edits are authorized, proceed.

## 3. Apply the answers

- Edit the smallest relevant sections. Preserve custom prose, local edits, accepted ADRs, and established terminology. Leave correct files unchanged on reruns.
- Update `AGENTS.md` once when `CLAUDE.md` links to it. Preserve the link. Inspect independent instruction files separately.
- Replace the template introduction and onboarding checklist in a fresh README with project purpose, prerequisites, and verified usage. Retain useful reference links and mention how to rerun `$setup-repo`.
- Use the file mapping in the interview guide. Keep reusable examples, technology guides, and blank ADR and spec templates intact.
- For deferred decisions, keep the field visibly unresolved and report it. Use “Not applicable” only for confirmed exclusions. Never substitute a passing dummy command.
- Setup edits documents. Implement build wiring, change dependencies, create tracker resources, or publish changes only when the user requests those actions.

## 4. Verify and report

Follow [Validation](references/validation.md). Report changed files, checks and results, remaining questions, and anything that blocks a build. Distinguish a complete document from a working project.
