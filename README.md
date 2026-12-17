# Mankhong Garden

Solo founder building consumer web platforms in Thailand — and documenting every non-obvious pattern that survives production.

Everything here was proven on live products first (LINE bots with real users, Thai payment flows, Next.js + Supabase + Vercel stacks), then written up only after the fix held in production.

## LINE platform engineering

| Repo | What it solves |
|---|---|
| [create-line-bot](https://github.com/MankhongGarden/create-line-bot) | One command scaffolds a LINE bot that survives production (Next.js + Supabase + Vercel), with a built-in MCP server so Claude or Cursor can run it |
| [line-bot-ops-mcp](https://github.com/MankhongGarden/line-bot-ops-mcp) | MCP server to operate your own LINE bot: webhook queue health, failed jobs and retries, push, Rich Menu, follower insight |
| [line-webhook-fast-ack-dispatcher-worker](https://github.com/MankhongGarden/line-webhook-fast-ack-dispatcher-worker) | Cold-start-proof LINE webhooks: fast-ack + dispatcher/worker split + a 4-layer idempotency taxonomy |
| [line-rich-menu-role-based-template](https://github.com/MankhongGarden/line-rich-menu-role-based-template) | Bank-style role-based rich menus with an idempotent uploader and LIFF wiring |
| [meta-capi-line-liff-conversion-tracking](https://github.com/MankhongGarden/meta-capi-line-liff-conversion-tracking) | Why Meta Pixel undercounts inside the LINE LIFF webview — and the server-side CAPI bridge that fixes it |

## Claude Code in production (Windows-first)

| Repo | What it solves |
|---|---|
| [claude-code-mods-field-notes](https://github.com/MankhongGarden/claude-code-mods-field-notes) | Claude Code mods on Windows: a context/quota footer, Thai UI, a background-work band, pasted-image previews, an unpushed-work band — plus what failed and why |
| [cc-remind](https://github.com/MankhongGarden/cc-remind) | A reminder inbox shared by every Claude Code session on your machine: notes for another project wait until a session opens there, plus a desktop widget |
| [claude-code-tab-guard](https://github.com/MankhongGarden/claude-code-tab-guard) | Hook that lets several Claude Code sessions share one Chromium (chrome-devtools MCP) while each touches only its own tabs |
| [mcp-fast-launch](https://github.com/MankhongGarden/mcp-fast-launch) | Start npm-based MCP servers in about a second instead of `npx -y <pkg>@latest`, with background updates |
| [claude-code-side-rail](https://github.com/MankhongGarden/claude-code-side-rail) | Always-on panel beside Claude Code in Windows Terminal: which session needs you, usage left, prompt-cache expiry |
| [claude-usage-tray](https://github.com/MankhongGarden/claude-usage-tray) | Windows tray icon for Claude plan usage (5-hour and weekly limits) and Claude status health |
| [claude-code-windows-least-privilege-agent](https://github.com/MankhongGarden/claude-code-windows-least-privilege-agent) | Running unattended Claude Code jobs on a shared Windows VPS with per-job users, Deny ACLs and an allowlist hook |
| [claude-stats](https://github.com/MankhongGarden/claude-stats) | An MMORPG-style character sheet from your Claude usage, parsed 100% locally (CLI + web) |
| [claude-code-multi-context-windows](https://github.com/MankhongGarden/claude-code-multi-context-windows) | Run separate Claude accounts and config contexts on one Windows machine |
| [chrome-mcp-windows-survival-guide](https://github.com/MankhongGarden/chrome-mcp-windows-survival-guide) | Nine real gotchas installing and operating chrome-mcp on Windows |
| [claudemd-lazy-load-references](https://github.com/MankhongGarden/claudemd-lazy-load-references) | Cut always-loaded CLAUDE.md tokens by ~57% with lazy-loaded reference files |
| [model-upgrade-replay-validation](https://github.com/MankhongGarden/model-upgrade-replay-validation) | Why a passing benchmark isn't safe to ship — replay validation for LLM model swaps |
| [windows-dev-machine-migration-notes](https://github.com/MankhongGarden/windows-dev-machine-migration-notes) | Backup/restore for a Windows dev machine run by an AI agent: secrets in Bitwarden, git bundles, Claude Code state |
| [git-credential-manager-windows-multi-account](https://github.com/MankhongGarden/git-credential-manager-windows-multi-account) | Git Credential Manager popup spam on Windows, the dual-helper antipattern, and multi-account separation |

## Next.js + Supabase field notes

| Repo | What it solves |
|---|---|
| [nextjs-supabase-pdpa-analytics](https://github.com/MankhongGarden/nextjs-supabase-pdpa-analytics) | PDPA/GDPR-strict product analytics without leaking personal data |
| [nextjs-async-layout-unstable-rethrow](https://github.com/MankhongGarden/nextjs-async-layout-unstable-rethrow) | `error.tsx` doesn't catch layout errors — the `unstable_rethrow` pattern that does |
| [marketplace-prelaunch-smoke-test](https://github.com/MankhongGarden/marketplace-prelaunch-smoke-test) | ฿125 of real payments → 16 bugs: a pre-launch smoke-test runbook |
| [anthropic-cloud-routines-custom-mcp](https://github.com/MankhongGarden/anthropic-cloud-routines-custom-mcp) | A custom MCP server with OAuth 2.1 + PKCE so Claude cloud routines can reach your APIs |
| [google-oauth-nonexpiring-refresh-token](https://github.com/MankhongGarden/google-oauth-nonexpiring-refresh-token) | "Production but unverified" Google OAuth apps and refresh-token longevity |

## Windows utilities

| Repo | What it solves |
|---|---|
| [windows-vps-tray](https://github.com/MankhongGarden/windows-vps-tray) | Tray light for a remote Windows server: scheduled tasks, services, heartbeats and job logs graded over SSH, no agent |
| [windows-cpu-temp-tray](https://github.com/MankhongGarden/windows-cpu-temp-tray) | CPU temperature as a colour-coded tray icon, with clocks, power mode, RAM, disk and battery wear |
| [disk-sweep](https://github.com/MankhongGarden/disk-sweep) | Rule-based cache and temp cleaner that always writes a plan first and deletes only when told |
| [sync-guard](https://github.com/MankhongGarden/sync-guard) | Keeps Google Drive and OneDrive running but out of the way (idle priority, few cores) |

## Thai text

| Repo | What it solves |
|---|---|
| [thai-text-typst-ffmpeg](https://github.com/MankhongGarden/thai-text-typst-ffmpeg) | Thai words split mid-word in Typst, and Thai tone marks vanishing from ffmpeg burned-in subtitles |

## Upstream contributions (merged)

| Project | PR | What it fixed |
|---|---|---|
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | [#3150](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3150) | `emulate` keeps the previous viewport when `setViewport` fails |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | [#3220](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3220) | Uncaught errors keep their `Caused by` chain when thrown after the page has loaded |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | [#3276](https://github.com/ChromeDevTools/chrome-devtools-mcp/pull/3276) | New `configure_webauthn` tool: virtual authenticators so agents can test passkey sign-up and login |
| [Chrome DevTools frontend](https://chromium.googlesource.com/devtools/devtools-frontend) | [CL 8606246](https://chromium-review.googlesource.com/c/devtools/devtools-frontend/+/8606246) | Exposes `WebAuthnModel` to chrome-devtools-mcp: virtual authenticators, credential import and user verification |
| [Chrome DevTools frontend](https://chromium.googlesource.com/devtools/devtools-frontend) | [CL 8629668](https://chromium-review.googlesource.com/c/devtools/devtools-frontend/+/8629668) | `WebAuthnModel` throws the CDP error when a WebAuthn command fails, instead of silently returning `undefined` |
| [line/line-bot-mcp-server](https://github.com/line/line-bot-mcp-server) | [#635](https://github.com/line/line-bot-mcp-server/pull/635) | Flex size properties accept the documented px / % / keyword values |
| [line/line-bot-mcp-server](https://github.com/line/line-bot-mcp-server) | [#651](https://github.com/line/line-bot-mcp-server/pull/651) | `create_rich_menu` cleans up the half-created rich menu and closes its browser when a later step fails |
| [line/line-bot-mcp-server](https://github.com/line/line-bot-mcp-server) | [#659](https://github.com/line/line-bot-mcp-server/pull/659) | New `get_number_of_followers` tool returns the follower, target-reach and blocked counts for a date |
| [line/create-liff-app](https://github.com/line/create-liff-app) | [#55](https://github.com/line/create-liff-app/pull/55) | Svelte templates work with Svelte 5 |
| [line/create-liff-app](https://github.com/line/create-liff-app) | [#57](https://github.com/line/create-liff-app/pull/57) | TypeScript templates build again with current TypeScript |
| [line/promgen](https://github.com/line/promgen) | [#799](https://github.com/line/promgen/pull/799) | Alertmanager and Prometheus URLs keep their path prefix |
| [adbar/trafilatura](https://github.com/adbar/trafilatura) | [#1012](https://github.com/adbar/trafilatura/pull/1012) | Pages with prefixed tags such as Word's `<o:p>` are extracted instead of the whole document being lost |
| [PyThaiNLP/pythainlp](https://github.com/PyThaiNLP/pythainlp) | [#1591](https://github.com/PyThaiNLP/pythainlp/pull/1591) | New lookup that gives the Thai name of a Thai character or mark |
| [PyThaiNLP/pythainlp](https://github.com/PyThaiNLP/pythainlp) | [#1597](https://github.com/PyThaiNLP/pythainlp/pull/1597) | Drops Python 3.9 so CI passes again on the new `ubuntu-latest` runner, and moves Bandit to Python 3.14 |
| [dundee/gdu](https://github.com/dundee/gdu) | [#737](https://github.com/dundee/gdu/pull/737) | Windows shows real disk usage by default, so OneDrive online-only files count as 0 instead of their full size |
| [dundee/gdu](https://github.com/dundee/gdu) | [#784](https://github.com/dundee/gdu/pull/784) | `--no-cross` (`-x`) works on Windows instead of failing with "Only Linux platform is supported" (shipped in v6.0.0) |
| [dundee/gdu](https://github.com/dundee/gdu) | [#836](https://github.com/dundee/gdu/pull/836) | `--ignore-dirs` (`-i`) skips the folder however its path is written: trailing slash, `/` instead of `\` or a different letter case on Windows |

---

Building from Thailand 🇹🇭 · Issues and PRs welcome on any repo
