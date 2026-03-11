# Tech Stack & Build System

## Language & Runtime

- TypeScript (ESM, strict mode) — target ES2023, module NodeNext
- Node.js 22+ required (`engines.node >= 22.12.0`)
- Bun supported for running TS directly; Node for built output and production

## Package Management

- pnpm 10+ (primary, lockfile is `pnpm-lock.yaml`)
- Monorepo via `pnpm-workspace.yaml` — workspaces: root, `ui/`, `packages/*`, `extensions/*`

## Bundler

- tsdown (Rolldown-based) for production builds → `dist/`
- tsconfig: strict, noEmit, NodeNext resolution, path aliases for `openclaw/plugin-sdk/*`

## Linting & Formatting

- Oxlint (with `--type-aware`) for linting
- Oxfmt for formatting
- SwiftLint + SwiftFormat for Swift code (macOS/iOS apps)
- Custom boundary-check scripts in `scripts/` (channel-agnostic, webhook auth, plugin SDK, etc.)

## Testing

- Vitest with V8 coverage (70% lines/branches/functions threshold)
- Tests colocated as `*.test.ts`; e2e as `*.e2e.test.ts`; live tests as `*.live.test.ts`
- Pool: forks; max 16 workers locally, 3 in CI
- Setup file: `test/setup.ts`

## Key Dependencies

- Express 5 (HTTP server)
- grammy (Telegram), @slack/bolt (Slack), @discordjs/voice (Discord), @whiskeysockets/baileys (WhatsApp)
- @sinclair/typebox (schema validation), zod
- sharp (image processing), playwright-core (browser control)
- @mariozechner/pi-\* (agent runtime)
- Lit (web components for UI)

## Native Apps

- macOS: Swift/SwiftUI (`apps/macos/`)
- iOS: Swift/SwiftUI (`apps/ios/`), uses XcodeGen
- Android: Kotlin (`apps/android/`), Gradle build
- Shared Swift code: `apps/shared/`

## Common Commands

```bash
# Install dependencies
pnpm install

# Build (full)
pnpm build

# Type-check (uses tsgo)
pnpm tsgo

# Lint + format + all checks
pnpm check

# Format fix
pnpm format:fix

# Run tests
pnpm test

# Test with coverage
pnpm test:coverage

# E2E tests
pnpm test:e2e

# Run CLI in dev mode
pnpm openclaw ...

# Dev gateway with auto-reload
pnpm gateway:watch

# Build UI
pnpm ui:build
```
