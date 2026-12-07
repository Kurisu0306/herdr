# herdr


<p align="center">
  <img src="assets/logo.png" alt="herdr" width="100" />
</p>

<p align="center">
  <a href="https://herdr.dev">herdr.dev</a> · <a href="#install">install</a> · <a href="https://herdr.dev/docs/quick-start/">quick start</a> · <a href="https://herdr.dev/docs/">docs</a>
</p>

<p align="center">
  English · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-666666?labelColor=333333" alt="Apache 2.0 license" /></a>
  <a href="https://github.com/herdrdev/herdr/releases"><img src="https://img.shields.io/github/downloads/herdrdev/herdr/total?labelColor=333333&color=666666" alt="total GitHub release downloads" /></a>
  <a href="https://github.com/herdrdev/herdr/stargazers"><img src="https://img.shields.io/github/stars/herdrdev/herdr?labelColor=333333&color=666666&logo=github" alt="GitHub stars" /></a>
  <a href="https://github.com/herdrdev/herdr/releases/latest"><img src="https://img.shields.io/github/v/release/herdrdev/herdr?label=release&labelColor=333333&color=666666" alt="latest stable release" /></a>
  <a href="https://formulae.brew.sh/formula/herdr"><img src="https://img.shields.io/homebrew/v/herdr?label=homebrew&labelColor=333333&color=666666" alt="Homebrew version" /></a>
  <a href="https://x.com/herdrdev"><img src="https://img.shields.io/badge/follow-%40herdrdev-000000?logo=x&logoColor=white" alt="follow @herdrdev on X" /></a>
</p>

<p align="center">
  <a href="https://linux.do"><img src="https://img.shields.io/badge/community-LINUX%20DO-666666?labelColor=333333" alt="LINUX DO community" /></a>
</p>

---

## this fork

an unofficial personal fork of [herdrdev/herdr](https://github.com/herdrdev/herdr) that reworks the Agents panel. it is not affiliated with or supported by the Herdr maintainers; for the official project, releases, and docs, use the upstream repository.

<p align="center">
  <img src="assets/fork-agents-panel.png" alt="the fork's agents panel grouped by space, with one space folded, and filtered by a chip" width="820" />
</p>

- **filter by space** — a row of chips under the Agents title; click one to list only that space's agents. a chip takes its space's state color while that space is blocked or done.
- **grouped and foldable** — the `grouped` order names each space above its agents, and a space folds from its header, also in the combined list of several machines.
- **same-named spaces are one group** — spaces opened on the same directory share a chip and a header.
- **state ages** — each row ends with how long the agent has been in its current state, kept across server restarts.
- **agent icons** — the `agent_icon` row token marks which agent a row belongs to.
- **optional tree layout** — `ui.sidebar.layout = "tree"` lists every space once with its agents beneath it.

the commands under [install](#install) install the official Herdr, not this fork. this fork publishes binaries for Linux (x86_64 and arm64) and Apple silicon macOS on its [releases](https://github.com/Kurisu0306/herdr/releases) page; other platforms build from source with Rust 1.96.1 and Zig 0.16.0.

```bash
asset=herdr-linux-x86_64   # or herdr-linux-aarch64, herdr-macos-aarch64
mkdir -p ~/.local/bin
curl -fsSL -o ~/.local/bin/herdr "https://github.com/Kurisu0306/herdr/releases/latest/download/$asset"
chmod +x ~/.local/bin/herdr
```

releases are tagged `fork-<upstream version>-<n>`, and `herdr --version` reports the tag in parentheses. `scripts/fork.sh` builds the fork, keeps installed releases side by side so you can switch back, and publishes a release.

the image is rendered from the terminal output of a demo session on the default configuration: each agent takes two lines, its title and how long it has been in its state, then the agent and, while it is blocked or done, its state. a space folds on each machine separately, and while a folded space holds a blocked or done agent its count takes that state's color. the tree layout needs a single machine in the sidebar: while saved ssh machines are connected, the sidebar keeps the split layout. details are in the [staged configuration docs](docs/next/website/src/content/docs/configuration.mdx).

---

https://github.com/user-attachments/assets/043ec09f-4bdd-41d5-aee0-8fda6b83e267

**the runtime your coding agents live on.**

- **detach without stopping work** — herdr keeps terminals running in a background server when you close the client or lose your SSH connection. after a server or machine restart, herdr restores the saved layout and can resume supported agent sessions; the original processes do not survive. [session state →](https://herdr.dev/docs/session-state/)
- **several machines, one window** — keep local work and saved ssh machines together, with a combined agent list and independent reconnects. [remote machines →](https://herdr.dev/docs/connecting-machines/)
- **never hunt for the stuck one** — every pane is marked working, blocked, or idle. when an agent stops and needs an answer, herdr says so.
- **agent-native** — agents drive herdr through the cli and socket api: they can spawn panes, prompt each other, and wait until another agent is genuinely blocked. [agent skill →](https://herdr.dev/docs/agent-skill/)
- **runs what you already run** — claude code, codex, cursor, opencode, grok and the rest. herdr doesn't wrap or replace them; it owns their terminals. building an agent? [add herdr support →](https://herdr.dev/docs/add-herdr-support/)
- **keyboard and mouse, both first-class** — tmux-style prefix keys *and* click, drag, split. pick per moment, not per tool.
- **plugins** — extend panes and workflows. [browse the marketplace →](https://herdr.dev/plugins/)
- **one rust binary, no electron** — runs in whatever terminal you already use.

---

## install

```bash
curl -fsSL https://herdr.dev/install.sh | sh
```

or `brew install herdr` · `mise use -g herdr` · windows: `powershell -ExecutionPolicy Bypass -c "irm https://herdr.dev/install.ps1 | iex"` · [endpoint-protected Windows](https://herdr.dev/docs/windows-beta/) · [binaries](https://github.com/herdrdev/herdr/releases)

then start it where the work lives:

```bash
herdr
```

run your agents, split panes, walk away. `ctrl+b q` detaches, `herdr` reattaches. [quick start →](https://herdr.dev/docs/quick-start/)

## docs

everything lives at [herdr.dev/docs](https://herdr.dev/docs/): [quick start](https://herdr.dev/docs/quick-start/) · [concepts](https://herdr.dev/docs/concepts/) · [supported agents](https://herdr.dev/docs/agents/) · [keyboard](https://herdr.dev/docs/keyboard/) · [configuration](https://herdr.dev/docs/configuration/) · [session state](https://herdr.dev/docs/session-state/) · [connecting machines](https://herdr.dev/docs/connecting-machines/) · [remote](https://herdr.dev/docs/persistence-remote/) · [integrations](https://herdr.dev/docs/integrations/) · [add herdr support to your agent](https://herdr.dev/docs/add-herdr-support/) · [plugins](https://herdr.dev/docs/plugins/) · [socket api](https://herdr.dev/docs/socket-api/)

## thanks

every past sponsor and backer is listed in [SPONSORS.md](./SPONSORS.md) — thank you 🐑

enterprise / partnership: hey@herdr.dev

## agent instructions

if you are an ai agent helping with this repository, read [`AGENTS.md`](./AGENTS.md) before making changes and read [`CONTRIBUTING.md`](./CONTRIBUTING.md) before opening issues or PRs.

## development

```bash
git clone https://github.com/herdrdev/herdr
cd herdr
cargo build --release

just test        # unit tests
just check       # formatting, tests, and maintenance checks
```

## license

Herdr is licensed under the [Apache License 2.0](LICENSE).
