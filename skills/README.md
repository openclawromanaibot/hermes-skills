# Shared Hermes skills

This repository exposes installable Hermes skills from `skills/`.

## Install this skill

Requires a Hermes version with GitHub skill installs:

```bash
hermes skills tap add openclawromanaibot/hermes-skills
hermes skills install openclawromanaibot/hermes-skills/hermes-session-recovery
hermes skills list | grep hermes-session-recovery
```

Alternatively, install the single skill directly from its repository path:

```bash
hermes skills install openclawromanaibot/hermes-skills/skills/hermes-session-recovery
```

The skill is version-sensitive: verify the installed Hermes version and command help before running any state-changing procedure.
