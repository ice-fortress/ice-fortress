<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <img src="./banner-light.svg" alt="Adrian Hayes (ice-fortress), full-stack and AI application developer" width="1280" height="236">
</picture>

I'm Adrian, a full-stack developer building enterprise AI applications with NestJS and Next.js. I also contribute to open-source projects in Rust, Go, and TypeScript.

## Open source contributions

### AI & Developer Tools

**[Orca](https://github.com/stablyai/orca)** — A workspace for running AI agents on desktop, mobile, and remote hosts.

- Prevented Orca from [assigning an unidentified Antigravity login to a managed account](https://github.com/stablyai/orca/pull/71845).
- Made the slash command picker [hide blocked commands regardless of capitalization](https://github.com/stablyai/orca/pull/68205).

**[agy-family](https://github.com/xy-tuoren/agy-family)** — A dashboard for tracking shared Antigravity usage and quotas in Google AI family groups.

- Enabled one administrator to [manage multiple family dashboards](https://github.com/xy-tuoren/agy-family/pull/40) on the same device, keeping each dashboard’s account and sync state separate.
- Extended [usage tracking](https://github.com/xy-tuoren/agy-family/pull/6) to Orca, T3 Code, and standalone ACP sessions. Added a safeguard to [skip Orca usage when account ownership is unclear](https://github.com/xy-tuoren/agy-family/pull/32).
- Improved [weekly quota estimates](https://github.com/xy-tuoren/agy-family/pull/36) when some devices haven’t synced yet and added [device update notices and manual sync instructions](https://github.com/xy-tuoren/agy-family/pull/8).

**[agy-family-control](https://github.com/Cunningham520/agy-family-control)** — A desktop plugin and self-hosted hub for managing shared Antigravity quotas.

- Added [opt-in HTTP support for private networks](https://github.com/Cunningham520/agy-family-control/pull/2), with explicit approval on each desktop before it can sync with a local hub.

**[ekko-studio](https://github.com/EKKOLearnAI/ekko-studio)** — A local-first workspace for chatting and coding with multiple AI agents.

- Fixed a [gateway startup failure in Docker](https://github.com/EKKOLearnAI/ekko-studio/pull/645).

### Frameworks & Libraries

**[nsh](https://github.com/longbridge/nsh)** — A Rust framework for building native interfaces across desktop, mobile, and the web.

- Fixed [Android packaging for libraries that use Java records](https://github.com/longbridge/nsh/pull/5811) and added support for [Tailwind `calc()` expressions](https://github.com/longbridge/nsh/pull/4837).
- Fixed [Liquid Glass corner radii](https://github.com/longbridge/nsh/pull/4858) and [content clipping](https://github.com/longbridge/nsh/pull/4895) on macOS. Updated [nsh-compat](https://github.com/longbridge/nsh-compat/pull/78) to recognize interactive glass in API compatibility checks.

**[MyGo](https://github.com/egoist/mygo)** — A Go framework for building desktop apps with native interfaces or web frontends.

- Added [display scale tracking](https://github.com/egoist/mygo/pull/3562) for windows moving between monitors and [resize notifications](https://github.com/egoist/mygo/pull/3564) for terminal grids.

### Applications & Infrastructure

**[Bowel](https://github.com/21stware/bowel)** — A cross-platform proxy client built on mihomo (Clash Meta).

- Kept the connections list from jumping as traffic rates changed on [desktop](https://github.com/21stware/bowel/pull/612) and [mobile](https://github.com/21stware/bowel/pull/613). Fixed [live sorting after an expanded connection disappears](https://github.com/21stware/bowel/pull/635).
- Added [provider-defined ordering](https://github.com/21stware/bowel/pull/435) to node pickers and fixed [false TUN warnings on macOS](https://github.com/21stware/bowel/pull/468) and [window restoration on Windows](https://github.com/21stware/bowel/pull/478).
- [Localized the TUI settings page](https://github.com/21stware/bowel/pull/451), improved [contrast in light terminals](https://github.com/21stware/bowel/pull/414), and fixed [inconsistent theme fonts](https://github.com/21stware/bowel/pull/477). Limited the [log viewer’s Escape shortcut](https://github.com/21stware/bowel/pull/640) to the Logs tab.

**[MailX](https://github.com/GuqierMcl/MailX)** — A local-first email client that brings multiple inboxes together with built-in AI tools.

- Added an [All Unread view across folders](https://github.com/GuqierMcl/MailX/pull/518) and brought the [server-side Archive folder of an Exchange primary mailbox](https://github.com/GuqierMcl/MailX/pull/547) into the Archive view.
- Integrated [Magpie and xAI](https://github.com/GuqierMcl/MailX/pull/359) as AI providers and fixed [stale unread badges](https://github.com/GuqierMcl/MailX/pull/519) on the Windows taskbar and system tray.

**[VanishMe](https://github.com/XiNian-dada/VanishMe)** — A browser extension that protects privacy by masking browser fingerprints.

- Unified [domain matching](https://github.com/XiNian-dada/VanishMe/pull/7) and fixed site exceptions.

**[shadcn-vue-admin](https://github.com/Whbbit1999/shadcn-vue-admin)** — An admin dashboard template built with Vue 3, shadcn-vue, and Vite.

- Preserved the [sidebar scroll position](https://github.com/Whbbit1999/shadcn-vue-admin/pull/118) across page changes.

**[NodeGet-board](https://github.com/NodeSeekDev/NodeGet-board)** — A web dashboard for monitoring and managing servers with NodeGet.

- Built the [server management dashboard](https://github.com/NodeSeekDev/NodeGet-board/pull/19) with views for servers, access tokens, and site settings.
