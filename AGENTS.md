# Global agent instructions

## Config location
- Agents and harnesses always use `~/.agents` for user-level config (skills, instructions, etc.) and nothing else.
- Never create harness-specific directories or files for this (e.g. `~/.claude`, `~/.codex`, `~/.gemini`, `~/.omp`).
- Never create symlinks for harness-specific config directories.

## Skills and knowledge
- Skill: Lives in `~/.agents/skills/<name>/SKILL.md`.
- Knowledge: extra context useful to both humans and agents (rationale, problem statement, examples, caveats). Lives in `~/.agents/knowledge/`.
- Before editing a skill, read it and the knowledge items it references. Follow the existing pattern.
- Default for each new skill entry: keep a short imperative in the skill, put rationale/caveats in `~/.agents/knowledge/<topic>.md`, and link it from the skill.
- Only keep an entry inline-only if it is a single self-explanatory line with no rationale. When unsure, split.
