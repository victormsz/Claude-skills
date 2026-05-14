---
name: nestjs-cli
description: Use when running any NestJS CLI command — nest new, nest generate (g), nest build, nest start, nest add, or nest info — to look up arguments, options, schematic names, aliases, and flags before executing.
---

# NestJS CLI Reference

## Overview

Complete reference for all `nest` CLI commands. Run every command from the project root (where `nest-cli.json` lives).

---

## `nest new` — Create a project

```bash
nest new <name> [options]
nest n <name> [options]
```

| Option | Alias | Description |
|--------|-------|-------------|
| `--dry-run` | `-d` | Preview changes without touching the filesystem |
| `--skip-git` | `-g` | Skip git init |
| `--skip-install` | `-s` | Skip package installation |
| `--package-manager <pm>` | `-p` | `npm`, `yarn`, or `pnpm` (must be installed globally) |
| `--language <lang>` | `-l` | `TS` or `JS` |
| `--collection <name>` | `-c` | npm package name of a custom schematics collection |
| `--strict` | | Enable `strictNullChecks`, `noImplicitAny`, `strictBindCallApply`, `forceConsistentCasingInFileNames`, `noFallthroughCasesInSwitch` |

---

## `nest generate` — Scaffold files

```bash
nest generate <schematic> <name> [options]
nest g <schematic> <name> [options]
```

### Schematics

| Schematic | Alias | Generates |
|-----------|-------|-----------|
| `app` | | New app in a monorepo (converts standard → monorepo) |
| `library` | `lib` | New library in a monorepo |
| `class` | `cl` | Class |
| `controller` | `co` | Controller |
| `decorator` | `d` | Custom decorator |
| `filter` | `f` | Exception filter |
| `gateway` | `ga` | WebSocket gateway |
| `guard` | `gu` | Guard |
| `interface` | `itf` | Interface |
| `interceptor` | `itc` | Interceptor |
| `middleware` | `mi` | Middleware |
| `module` | `mo` | Module |
| `pipe` | `pi` | Pipe |
| `provider` | `pr` | Provider |
| `resolver` | `r` | GraphQL resolver |
| `resource` | `res` | Full CRUD resource (TS only) — see `nestjs-crud-generator` |
| `service` | `s` | Service |

### Options

| Option | Alias | Description |
|--------|-------|-------------|
| `--dry-run` | `-d` | Preview without writing |
| `--project <name>` | `-p` | Target project in a monorepo |
| `--flat` | | Skip creating a subfolder |
| `--collection <name>` | `-c` | Custom schematics collection |
| `--spec` | | Generate spec file (default) |
| `--no-spec` | | Skip spec file |

**Naming convention:** singular kebab-case — `nest g service user`, not `users` or `User`.

---

## `nest build` — Compile

```bash
nest build [name] [options]
```

| Option | Alias | Description |
|--------|-------|-------------|
| `--path <path>` | `-p` | Path to `tsconfig` file |
| `--config <path>` | `-c` | Path to `nest-cli.json` |
| `--watch` | `-w` | Watch mode (live-reload); type `rs` to restart when `manualRestart: true` |
| `--builder <name>` | `-b` | `tsc`, `swc`, or `webpack` |
| `--webpack` | | Use webpack (deprecated — prefer `--builder webpack`) |
| `--webpackPath` | | Path to webpack config |
| `--tsc` | | Force `tsc` |
| `--watchAssets` | | Also watch non-TS assets (`.graphql`, etc.) |
| `--type-check` | | Enable type checking when using SWC |
| `--all` | | Build all projects in a monorepo |
| `--preserveWatchOutput` | | Keep console output in watch mode instead of clearing |

Also handles: path alias mapping, OpenAPI DTO annotation (if `@nestjs/swagger` plugin enabled), GraphQL DTO annotation (if `@nestjs/graphql` plugin enabled).

---

## `nest start` — Run

```bash
nest start [name] [options]
```

| Option | Alias | Description |
|--------|-------|-------------|
| `--path <path>` | `-p` | Path to `tsconfig` file |
| `--config <path>` | `-c` | Path to `nest-cli.json` |
| `--watch` | `-w` | Watch mode (live-reload) |
| `--builder <name>` | `-b` | `tsc`, `swc`, or `webpack` |
| `--preserveWatchOutput` | | Keep console output in watch mode |
| `--watchAssets` | | Watch non-TS assets too |
| `--debug [host:port]` | `-d` | Debug mode (`--inspect` flag) |
| `--webpack` | | Use webpack (deprecated) |
| `--webpackPath` | | Path to webpack config |
| `--tsc` | | Force `tsc` |
| `--exec <binary>` | `-e` | Binary to run (default: `node`) |
| `--no-shell` | | Don't spawn child processes in a shell |
| `--env-file <path>` | | Load env vars from a file into `process.env` |
| `-- key=value` | | Pass args accessible via `process.argv` |

---

## `nest add` — Import a library

```bash
nest add <name> [options]
```

Imports a Nest-packaged library and runs its install schematic.

---

## `nest info` — System info

```bash
nest info
```

Prints OS version, Node.js version, and installed `@nestjs/*` package versions.

---

## Quick Reference

| Task | Command |
|------|---------|
| New project (strict TS, skip install) | `nest new my-app --strict --skip-install` |
| New project with pnpm | `nest new my-app -p pnpm` |
| Scaffold CRUD resource | `nest g resource user --no-spec` |
| Scaffold controller only | `nest g co users --no-spec` |
| Scaffold service only | `nest g s users --no-spec` |
| Scaffold guard | `nest g gu auth --no-spec` |
| Scaffold middleware | `nest g mi logger --no-spec` |
| Build with SWC (fast) | `nest build --builder swc` |
| Build + watch | `nest build --watch` |
| Start in watch mode | `nest start --watch` |
| Start in debug mode | `nest start --debug` |
| Preview what would be generated | `nest g resource user --dry-run` |

## Common Mistakes

- **Wrong directory** — always run from the project root where `nest-cli.json` lives
- **Plural names** — use singular: `nest g service user`, not `users`
- **Using `--webpack` flag** — deprecated; use `--builder webpack` instead
- **Manually creating module/controller/service files** — use `nest g resource` for full CRUD (see `nestjs-crud-generator`)
