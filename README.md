# VibeView agent skills

[![npm](https://img.shields.io/npm/v/vibeview?label=vibeview%20CLI)](https://www.npmjs.com/package/vibeview)
[![GitHub MCP registry](https://img.shields.io/badge/GitHub-MCP%20registry-24292f?logo=github)](https://github.com/mcp/vibeview/vibeview)
[![vibeview/skills MCP server](https://glama.ai/mcp/servers/vibeview/skills/badges/score.svg)](https://glama.ai/mcp/servers/vibeview/skills)

Skills and an MCP server that let a coding agent verify its work on a **live cloud device**: upload a build, start an iOS, Android, Apple TV, Android TV, Roku or web session, drive the app by UI-tree refs, read logs, take screenshots, run tests, and stop when only a human can act.

[VibeView](https://vibeview.io) streams iOS simulators, Android emulators, Apple TV and Android TV simulators, Roku devices and cloud Chrome browsers to people and to agents. No Mac, no local simulator, no device on the desk. Docs: [AI agent control](https://vibeview.io/docs/agent-control).

<p align="center">
  <img src="assets/agent-session.png" alt="Claude Code using the VibeView MCP server: it starts an iPhone session, reads the UI tree, taps a card by its ref, takes a screenshot and stops the session" width="800">
</p>

## What your agent can do

- **Check its own change in your React Native app.** It starts `vibeview dev` against your local Metro, so every edit hot-reloads on the cloud device, then it looks at the screen and the logs to see whether the change works.
- **Check a web app, including the one running on your computer.** It opens your site in a cloud Chrome, at desktop or phone size, even at a `localhost` address: no deploy between a code change and the check.
- **Build the app in the cloud and run that build.** React Native, Expo, Flutter, Capacitor, Kotlin Multiplatform or native iOS and Android: with a shell, it runs `vibeview build --cloud` (no Mac needed for iOS), then starts a device on the finished build. It can pick the OS version, and install a new or earlier build into a session that is already running.
- **Drive the app like a person.** It reads the screen as a UI tree with short refs (`@e7`), taps, types and swipes by ref or by visible text, sends several actions in one call, waits for an element instead of sleeping, presses TV remote buttons, opens deep links, cuts the network, and takes screenshots.
- **Write and run tests.** It writes a test from plain-language steps, or from a sentence that VibeView turns into steps and checks, then runs one test or whole groups and reads which step failed and why. Runs replay the recorded steps and use AI only where the screen changed; each run can take its own test data and secrets. On iOS, Android and Apple TV, runs also record the app's CPU, memory and FPS.
- **Let VibeView look for itself.** `explore` (with an optional goal) has VibeView's AI use the app on its own device and report what it found; `map_app` walks every screen it can reach and builds the app's screen map.
- **Run the same tests in CI and on pull requests.** `vibeview run-checks` runs an app's tests or chosen groups from any CI, and the VibeView GitHub App verifies a pull request on its own or when someone comments `@vibeview verify`.
- **Hand off to you** when a step needs a person, such as a login or a payment, with a link to the live session.

It works on iPhone, iPad, Android phones and tablets, Apple TV, Android TV, Roku and web apps. You can watch every session live in the dashboard while the agent works.

<p align="center">
  <img src="assets/device-iphone-duo.png" alt="An iPhone Duo session in the VibeView dashboard, half folded, with the UI tree panel listing elements by ref (@e0, @e1, …)" width="800">
</p>

<p align="center">
  <img src="assets/device-appletv.png" alt="An Apple TV session in the VibeView dashboard" width="49%">
  <img src="assets/device-roku.png" alt="A Roku session in the VibeView dashboard" width="49%">
</p>

## Install

You need the `vibeview` CLI, logged in:

```bash
npm install -g vibeview
vibeview login
```

Then pick whichever fits your agent.

**Any agent that reads skills** (Claude Code, Cursor, Codex, and others via the `skills` CLI):

```bash
npx skills add vibeview/skills
```

**Claude Code, as a plugin** (installs the skill and registers the MCP server in one step):

```text
/plugin marketplace add vibeview/skills
/plugin install vibeview@vibeview
```

**Claude Code, from the CLI you already installed** (copies the skill into `~/.claude/skills/` and offers to register the MCP server):

```bash
vibeview agent-setup
```

**Any MCP client**: run `vibeview mcp` over stdio.

```json
{
  "mcpServers": {
    "vibeview": { "command": "vibeview", "args": ["mcp"] }
  }
}
```

With Claude Code specifically: `claude mcp add vibeview -- vibeview mcp`.

## What's here

| Path | What it is |
| --- | --- |
| `skills/vibeview-agent/SKILL.md` | The agent workflow: build requirements, the dev loop, verifying with `ui-tree`, screenshots and logs, TV d-pad navigation, the human hand-off rule, cleanup, and the full command reference for both the CLI and MCP. |
| `.claude-plugin/` | Claude Code plugin manifest: the skill plus the `vibeview mcp` server. |
| `.mcp.json` | The same MCP server in the standard root-level form that plugin and MCP directories scan for. |

## Where this comes from

The canonical copy of the skill ships inside the `vibeview` npm package (`vibeview agent-setup` copies it from there). This repository mirrors it so agents and registries can discover it on GitHub. Versions track the CLI.

Issues and questions: support@vibeview.io.
