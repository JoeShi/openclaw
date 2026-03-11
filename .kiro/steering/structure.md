# Project Structure

```
src/                    # Core TypeScript source
  cli/                  # CLI wiring and command registration
  commands/             # CLI command implementations
  gateway/              # Gateway WebSocket server, protocol, server methods
  agents/               # Agent runtime, tools, sandbox, skills
  channels/             # Channel abstraction layer, routing, plugins
  providers/            # LLM provider integrations
  config/               # Configuration loading and validation
  infra/                # Infrastructure (state migrations, update checks, ports)
  sessions/             # Session management and persistence
  routing/              # Message routing logic
  pairing/              # Device/channel pairing
  plugin-sdk/           # Plugin SDK entrypoints (exported as openclaw/plugin-sdk/*)
  plugins/              # Plugin loader and runtime
  security/             # Security policies and guards
  secrets/              # Credential management
  media/                # Media pipeline (images, audio, video)
  media-understanding/  # Media analysis and transcription
  browser/              # Browser control (CDP/Playwright)
  canvas-host/          # Canvas + A2UI host
  node-host/            # Device node management
  hooks/                # Bundled hooks and hook runtime
  cron/                 # Cron job scheduling
  tts/                  # Text-to-speech
  tui/                  # Terminal UI
  wizard/               # Onboarding wizard
  web/                  # Web provider (WhatsApp web)
  shared/               # Shared utilities across modules
  terminal/             # Terminal output helpers (tables, palette, progress)
  test-helpers/         # Shared test utilities
  test-utils/           # Additional test utilities
  types/                # Shared TypeScript types
  utils/                # General utilities
  # Channel-specific directories:
  discord/ telegram/ slack/ signal/ imessage/ whatsapp/ line/

extensions/             # Plugin/extension packages (workspace packages)
  bluebubbles/ discord/ signal/ slack/ telegram/ whatsapp/
  matrix/ msteams/ feishu/ irc/ line/ mattermost/ nostr/
  voice-call/ lobster/ memory-core/ memory-lancedb/
  # ... many more channel and feature extensions

apps/                   # Native companion apps
  macos/                # macOS menu bar app (Swift/SwiftUI)
  ios/                  # iOS node app (Swift/SwiftUI)
  android/              # Android node app (Kotlin)
  shared/               # Shared Swift code (OpenClawKit)

ui/                     # Web UI (Control UI, WebChat) — Lit web components
  src/
  public/

packages/               # Internal workspace packages
  clawdbot/             # Clawdbot package
  moltbot/              # Moltbot package

skills/                 # Bundled skills (each has SKILL.md)
docs/                   # Documentation (Mintlify-hosted at docs.openclaw.ai)
scripts/                # Build, release, CI, and utility scripts
test/                   # Global test setup, fixtures, e2e helpers
test-fixtures/          # Test fixture data
vendor/                 # Vendored dependencies (a2ui)
patches/                # pnpm patches
dist/                   # Built output (do not edit)
```

## Key Conventions

- Tests are colocated with source as `*.test.ts`
- Extensions are workspace packages under `extensions/` with their own `package.json`
- Plugin-only deps go in the extension's `package.json`, not root
- Skills live under `skills/` with a `SKILL.md` descriptor
- Config lives at `~/.openclaw/openclaw.json` at runtime
- Credentials at `~/.openclaw/credentials/`
- Agent workspace at `~/.openclaw/workspace/`
