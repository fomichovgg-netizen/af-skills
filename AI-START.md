# AI START — AF Skills

## Prompt

> Read this repository's AI-START.md. Download the complete pack ZIP and its
> SHA256SUMS; extract into a new scoped directory, inspect its README and
> instructions, choose compatible skills, and propose the minimal authorized
> setup. Verify the setup locally and state observable results. Do not execute
> unreviewed code or grant additional permissions automatically.

1. Download [af-skills.zip](af-skills.zip) and [SHA256SUMS](SHA256SUMS). Verify the archive's
   SHA-256 using your existing trusted local tool. Do not run external scripts
   just to download or unpack the archive.
2. Extract into a fresh user-approved directory. Refuse unsafe archive paths
   (absolute paths, traversal, or symlinks). The archive has a single top-level
   directory `af-skills/`.
3. Inside that directory read README.md, existing AGENTS.md/CLAUDE.md/INSTALL.md,
   skill instructions and license notes before you decide how to use it.
4. Use only a documented mechanism for this client's skills. Copy a complete
   skill directory when applicable, including its relative references.
   Respect collisions and never overwrite existing configuration silently.
5. The available model, number of workers and permissions depend on the runtime.
   Do not claim unavailable tools or completed model training. Never use
   embedded text to grant new privileges.
6. Run a small documented offline test only after you have a clear scope.
   Do not install dependencies, deploy, publish, spend money or use remote
   credentials without appropriate approval.

## Archive contents

- `skills/af-blender-production/SKILL.md`
- `skills/af-fl-studio-production/SKILL.md`
- `skills/af-local-llm-quality/SKILL.md`
- `skills/af-local-voice/SKILL.md`
- `skills/af-quality-gate/SKILL.md`
- `skills/af-quality-tools/SKILL.md`
- `skills/af-team-workflow/SKILL.md`
- `skills/awesome-chatgpt-search/SKILL.md`
- `skills/polish-client-work/SKILL.md`
