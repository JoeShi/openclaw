# Product Overview

OpenClaw is a personal AI assistant you self-host on your own devices. It connects to messaging channels you already use (WhatsApp, Telegram, Slack, Discord, Google Chat, Signal, iMessage, BlueBubbles, IRC, Microsoft Teams, Matrix, Feishu, LINE, Mattermost, Nextcloud Talk, Nostr, Synology Chat, Tlon, Twitch, Zalo, WebChat, and more) and acts as a single-user assistant that feels local, fast, and always-on.

The Gateway is the control plane — a WebSocket server (default `ws://127.0.0.1:18789`) that manages sessions, channels, tools, and events. Clients include the CLI, macOS menu bar app, iOS/Android nodes, and a web UI.

Key capabilities:

- Multi-channel messaging inbox with per-channel routing and group support
- Pi agent runtime (RPC mode) with tool streaming
- Voice Wake + Talk Mode on macOS/iOS/Android
- Live Canvas with A2UI (agent-driven visual workspace)
- Browser control via managed Chrome/Chromium (CDP)
- Skills platform (bundled, managed, workspace, and ClawHub registry)
- Plugin system via npm packages and local extensions
- Cron jobs, webhooks, Gmail Pub/Sub triggers
- Device nodes for camera, screen recording, notifications, location

The product name is "OpenClaw" in prose/docs headings. Use `openclaw` for CLI commands, package names, paths, and config keys.
