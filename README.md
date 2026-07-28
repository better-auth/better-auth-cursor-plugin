# Better Auth Cursor Plugin

Cursor Marketplace plugin that packages [Better Auth](https://www.better-auth.com) agent skills and commands.

Skills are pulled from the official [`better-auth/skills`](https://github.com/better-auth/skills/tree/main/better-auth/) repository via a git submodule.

## What's included

| Component | Source |
| --- | --- |
| Skills | `better-auth-skills/better-auth/` (`create-auth`, `best-practices`, `emailAndPassword`, `organization`, `twoFactor`) |
| Commands | `better-auth-skills/better-auth/commands/` (`explain-error`, `providers`) |

## Setup

Clone with submodules:

```bash
git clone --recurse-submodules https://github.com/better-auth/better-auth-cursor-plugin.git
```

Or if you already cloned:

```bash
git submodule update --init --recursive
```

## Update skills

Pull the latest Better Auth skills:

```bash
git submodule update --remote better-auth-skills
```

## Validate

```bash
node scripts/validate-plugin.mjs
```

## License

MIT
