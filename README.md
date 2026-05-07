# eggy_skiils

Personal AI agent skills for work, study, device development, and automation.

> Note: the repository name intentionally follows the requested spelling: `eggy_skiils`.

## Repository layout

```text
eggy_skiils/
├── README.md
└── skills/
    └── firefly-board/
        └── SKILL.md
```

Each skill is stored as one directory under `skills/`. A skill directory should contain a required `SKILL.md` file and optional bundled resources such as `scripts/`, `references/`, or `assets/`.

## Current skills

| Skill | Purpose |
|---|---|
| `firefly-board` | Firefly control board development, operations, ROS Noetic, mihomo proxy, GPIO/I2C/UART debugging, and board recovery workflows. |

## Security notes

Do not commit secrets, including:

- API keys or tokens
- SSH private keys
- Plaintext passwords
- Airport/proxy subscription URLs
- Proxy node credentials

The `firefly-board` skill references local private-key paths and known board facts, but intentionally does not include plaintext passwords, subscription URLs, private keys, or proxy credentials.
