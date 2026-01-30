# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

OpenClaw is a personal AI assistant you run on your own devices. It bridges multiple messaging platforms (WhatsApp, Telegram, Slack, Discord, Google Chat, Signal, iMessage, Microsoft Teams, Matrix, etc.) with AI agents running locally. The product emphasizes privacy, control, and always-on availability across multiple channels.

- **Repo**: https://github.com/openclaw/openclaw
- **Docs**: https://docs.openclaw.ai
- **License**: MIT

## Build, Test, and Development Commands

```bash
# Install dependencies
pnpm install

# Build (TypeScript + Canvas bundle)
pnpm build

# Run CLI in development (auto-reload)
pnpm openclaw ...          # Run any CLI command
pnpm gateway:watch         # Gateway with auto-reload

# Lint and format
pnpm lint                  # Oxlint check
pnpm format:fix            # Auto-format with Oxfmt

# Tests
pnpm test                  # Unit/integration tests (Vitest)
pnpm test:coverage         # With coverage report (70% threshold)
pnpm test:e2e              # End-to-end tests
pnpm test:live             # Live tests (requires API keys)

# Native apps
pnpm ios:run               # Build and run iOS app
pnpm android:run           # Build and run Android app
pnpm mac:package           # Package macOS app

# Documentation
pnpm docs:dev              # Mintlify dev server
```

**Runtime**: Node 22+ required. Prefer `pnpm` for package management; Bun is supported for TypeScript execution.

## Architecture

```
WhatsApp / Telegram / Slack / Discord / Signal / iMessage / etc.
                    │
                    ▼
         ┌─────────────────────┐
         │      Gateway        │  ← Single control plane (ws://127.0.0.1:18789)
         │  (src/gateway/)     │
         └──────────┬──────────┘
                    │
    ┌───────────────┼───────────────┐
    │               │               │
    ▼               ▼               ▼
Pi Agent        CLI/TUI         Native Apps
(src/agents/)   (src/cli/)      (apps/macos, ios, android)
```

**Key design**: Single-gateway model. Only one process manages channel connections (WhatsApp Web session, etc.). All nodes (mobile, desktop) connect via WebSocket to this gateway.

### Source Structure

```
src/
├── cli/            # CLI wiring and command registration
├── commands/       # 100+ CLI command implementations
├── gateway/        # WebSocket/HTTP gateway server
├── agents/         # Pi agent integration
├── channels/       # Channel implementations (telegram, discord, slack, signal, imessage, line)
├── web/            # WhatsApp Web (Baileys)
├── providers/      # LLM providers (anthropic, openai, bedrock, etc.)
├── config/         # Configuration system (Zod schemas)
├── infra/          # Infrastructure utilities (ports, bonjour, tailscale)
├── media/          # Media processing pipeline
├── plugins/        # Plugin system
├── plugin-sdk/     # Public plugin SDK exports
├── terminal/       # TUI & terminal utilities
├── routing/        # Message routing & allowlists
└── sessions/       # Session management

apps/
├── macos/          # Swift/SwiftUI macOS menu bar app
├── ios/            # Swift/SwiftUI iOS app
└── android/        # Kotlin Android app

extensions/         # Plugin packages (msteams, matrix, voice-call, etc.)
docs/               # Mintlify documentation
```

### Plugin System

Plugins live under `extensions/*` as workspace packages. Keep plugin-only deps in the extension `package.json`. Runtime deps must be in `dependencies` (not `devDependencies`). Avoid `workspace:*` in `dependencies`.

## Coding Guidelines

### Messaging Channels

When refactoring shared logic (routing, allowlists, pairing, command gating), consider **all** channels:
- **Core**: `src/telegram`, `src/discord`, `src/slack`, `src/signal`, `src/imessage`, `src/web` (WhatsApp), `src/line`
- **Extensions**: `extensions/msteams`, `extensions/matrix`, `extensions/zalo`, `extensions/voice-call`, etc.
- **Docs**: `docs/channels/`

When adding channels/extensions/apps/docs, review `.github/labeler.yml` for label coverage.

### Docs (Mintlify)

- Internal doc links: root-relative, no `.md`/`.mdx` (e.g., `[Config](/configuration)`)
- Section cross-references: use anchors (e.g., `[Hooks](/configuration#hooks)`)
- Avoid em dashes and apostrophes in headings (breaks Mintlify anchors)
- README: use absolute URLs (`https://docs.openclaw.ai/...`) for GitHub compatibility
- Use generic placeholders in docs (e.g., `user@gateway-host`), no personal device names

## Coding Style

- **Language**: TypeScript (ESM). Prefer strict typing; avoid `any`.
- **Formatting**: Oxlint + Oxfmt. Run `pnpm lint` before commits.
- **File size**: Aim for ~500-700 LOC; split when it improves clarity.
- **Comments**: Add brief comments for tricky/non-obvious logic.
- **Naming**: Use **OpenClaw** for product/docs; `openclaw` for CLI/package/paths.
- **Patterns**: Use `createDefaultDeps` for dependency injection. Use `src/cli/progress.ts` for spinners (not hand-rolled). Use `src/terminal/palette.ts` for colors.

## Testing

- **Framework**: Vitest with V8 coverage (70% threshold)
- **Naming**: `*.test.ts` for unit/integration; `*.e2e.test.ts` for E2E
- **Live tests**: `CLAWDBOT_LIVE_TEST=1 pnpm test:live` (requires API keys)
- **Docker tests**: `pnpm test:docker:live-models`, `pnpm test:docker:onboard`
- Run `pnpm test` before pushing when you touch logic
- Prefer connected real devices over simulators/emulators for mobile testing

## Release Channels

- **stable**: tagged releases (`vYYYY.M.D`), npm dist-tag `latest`
- **beta**: prerelease tags (`vYYYY.M.D-beta.N`), npm dist-tag `beta`
- **dev**: moving head on `main`

## Git & PR Workflow

- **Commits**: Use `scripts/committer "<msg>" <file...>` to scope staging. Use concise, action-oriented messages (e.g., `CLI: add verbose flag to send`).
- **Changelog**: Keep latest released version at top (no `Unreleased`). Include PR # and thank contributors.
- **PR review**: Use `gh pr view`/`gh pr diff`; do not switch branches.
- **PR merge**: Prefer rebase for clean history, squash for messy. Run full gate locally (`pnpm lint && pnpm build && pnpm test`) before merging.
- **New contributors**: Add avatar to README "Thanks to all clawtributors" and run `bun scripts/update-clawtributors.ts`.
- **GitHub comments**: Use literal multiline strings or `-F - <<'EOF'` for newlines; never embed `\n`.

## Configuration & Paths

- **Config file**: `~/.openclaw/config.json` or `OPENCLAW_CONFIG_PATH`
- **Sessions**: `~/.clawdbot/sessions/` (JSON per agent)
- **Credentials**: `~/.clawdbot/credentials/` (OAuth tokens)
- **Pi session logs**: `~/.clawdbot/agents/<agentId>/sessions/*.jsonl`

### Version Locations

| Component | Path |
|-----------|------|
| CLI | `package.json` |
| macOS | `apps/macos/Sources/OpenClaw/Resources/Info.plist` |
| iOS | `apps/ios/Sources/Info.plist` |
| Android | `apps/android/app/build.gradle.kts` |

## Dependencies

- Never update the Carbon dependency
- Patched dependencies (`pnpm.patchedDependencies`) must use exact versions (no `^`/`~`)
- Patching requires explicit approval; do not patch by default

## Tool Schema Guidelines

When defining tool input schemas:
- Avoid `Type.Union`; no `anyOf`/`oneOf`/`allOf`
- Use `stringEnum`/`optionalStringEnum` for string lists
- Use `Type.Optional(...)` instead of `... | null`
- Avoid raw `format` property names (reserved keyword)
- Keep top-level schema as `type: "object"` with `properties`

## SwiftUI Guidelines

- Prefer `Observation` framework (`@Observable`, `@Bindable`) over `ObservableObject`/`@StateObject`
- Migrate existing `ObservableObject` usages when touching related code

## Multi-Agent Safety

When multiple agents may be working concurrently:
- Do not create/apply/drop `git stash` entries unless explicitly requested
- Do not switch branches unless explicitly requested
- Do not modify `git worktree` checkouts
- Scope commits to your changes only; use "commit all" for everything
- Focus reports on your edits; continue if safe when files overlap

## macOS Development

- Restart gateway via the OpenClaw Mac app or `scripts/restart-mac.sh`
- Verify with: `launchctl print gui/$UID | grep openclaw`
- Query logs: `./scripts/clawlog.sh` (expects passwordless sudo)
- Do not rebuild macOS app over SSH; run directly on Mac

## Release Process

- Read `docs/reference/RELEASING.md` and `docs/platforms/mac/release.md` before release work
- Do not change version numbers without explicit consent
- Ask permission before running npm publish/release steps
- Notary auth env vars expected: `APP_STORE_CONNECT_ISSUER_ID`, `APP_STORE_CONNECT_KEY_ID`, `APP_STORE_CONNECT_API_KEY_P8`

## Troubleshooting

- Run `openclaw doctor` for rebrand/migration issues or legacy config warnings
