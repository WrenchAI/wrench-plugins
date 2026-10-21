# Agent Rules -- WrenchAI/wrench-plugins

wrench-plugins is the public Claude Code plugin marketplace (14 skills, external-facing).
Listed on Smithery/MCP registry. Skills here are distributed copies -- the canonical
source is `WrenchAI/wrench-dna/skills/`. Never edit a SKILL.md here directly.

## Blocking criteria

**Canonical source:**
- SKILL.md edited directly in this repo instead of synced from wrench-dna -> Blocker
  Use `bash scripts/sync-plugins.sh --target public` from wrench-dna to distribute.

**Secrets:**
- Hardcoded secret, API key, or credential value -> Blocker

**Registry integrity:**
- Plugin listing metadata (name, description, version) changed without matching wrench-dna -> Blocker [judgment]

**Branch integrity:**
- Direct commit to `main` -> Blocker (all changes via PR)

## Non-blocking (Nit only)

- README wording
- Description verbosity in plugin manifests

## Merge policy

No Blockers from review. Dan Baird approves judgment findings.
Sync command: `bash scripts/sync-plugins.sh --push --target public` (run from wrench-dna).
