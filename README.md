# Better Auth Cursor Plugin

Cursor Marketplace plugin that packages [Better Auth](https://www.better-auth.com) agent skills and commands.

Skills are vendored from the official [`better-auth/skills`](https://github.com/better-auth/skills/tree/main/better-auth/) repository.

## What's included

| Component | Source |
| --- | --- |
| Skills | `skills/` (`create-auth`, `best-practices`, `emailAndPassword`, `organization`, `twoFactor`) |
| Commands | `commands/` (`explain-error`, `providers`) |

## Setup

```bash
git clone https://github.com/better-auth/better-auth-cursor-plugin.git
```

## Update skills

Copy the latest skill and command files from [`better-auth/skills`](https://github.com/better-auth/skills/tree/main/better-auth/) into `skills/` and `commands/`.

## Validate

```bash
node scripts/validate-plugin.mjs
```

## License

MIT
