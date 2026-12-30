<p align="center">
  <a href="https://agentbag.dev">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/agentbag/agentbag/main/apps/web/public/brand/logo-on-dark.svg">
      <img src="https://raw.githubusercontent.com/agentbag/agentbag/main/apps/web/public/brand/logo.svg" alt="AgentBag" width="250">
    </picture>
  </a>
</p>

<h3 align="center">One setup for all your coding agents, on every machine.</h3>

<p align="center">
  <a href="https://agentbag.dev">Website</a> ·
  <a href="https://agentbag.dev/docs">Docs</a> ·
  <a href="https://github.com/agentbag/agentbag">Source</a> ·
  <a href="https://agentbag.dev/packs">Packs</a> ·
  <a href="https://whop.com/agentbag/agentbag-community/">Community</a>
</p>

You spent weeks teaching your coding agent how you work: skills, instructions, MCP servers, hooks. All of it sits in hidden folders on one computer. AgentBag keeps it in one place, your **bag**, and puts it on any machine with one command. It works with Claude Code, Codex, Copilot CLI and [more agents](https://github.com/agentbag/agentbag/blob/main/docs/agents.md).

```sh
npx agentbag setup
```

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/agentbag/agentbag/main/docs/images/bag-dark.png">
  <img src="https://raw.githubusercontent.com/agentbag/agentbag/main/docs/images/bag-light.png" alt="The dashboard: a bag with eight skills, two instructions and three MCP servers">
</picture>
</p>

## What it solves

| The problem | With AgentBag |
|---|---|
| A new laptop, and your agent knows nothing | One command brings your skills, instructions, MCP servers and hooks |
| You fixed a rule at work, and the old one is still at home | Most agents sync when a session starts. For the rest there is `agentbag sync` |
| Codex never got the skills you wrote for Claude Code | One bag, written into each agent's own folders and format |
| An edit broke your setup and there is no way back | Every change is a version. Read the diff, then `agentbag undo` |
| You don't know what a sync tool will upload | `setup` lists each folder and settings file first, and asks once |
| There is a key in your settings | Files with something that looks like a key are held back, and an MCP server is stored with the name of its secret, not the value |

## The work that comes back to you

An agent writes fast. Your time goes into sending work back. A **pack** is a small set of skills and rules written against one of those habits:

| What your agent does | The pack for it |
|---|---|
| The bug you reported comes back | [Git and quality](https://agentbag.dev/packs/git-and-quality), free and open source |
| It calls something the library no longer has | [Current docs](https://agentbag.dev/packs/current-docs) |
| It says "done", and the first thing you run fails | [Done means verified](https://agentbag.dev/packs/done-means-verified) |
| You explain the same preference again | [Project memory](https://agentbag.dev/packs/project-memory) |
| You rewrite its text before anybody else can read it | [Plain words](https://agentbag.dev/packs/plain-words) |
| The screen looks like every other one | [Design without the template look](https://agentbag.dev/packs/design-without-the-template-look) |

We have not published a measurement of our packs yet, so we don't quote a number. The free one can be read in full before you add it.

## Two ways to run it

- **On your own server.** [agentbag/agentbag](https://github.com/agentbag/agentbag) is the server, the dashboard and the command line tool, open source, with no limits and no telemetry. It runs in Docker.
- **On ours.** [agentbag.dev](https://agentbag.dev) is free for one bag on two machines. [Pro and Max](https://agentbag.dev/pricing) add more machines and the premium packs.

## Talk to us

Questions, ideas and release notes are in the [community](https://whop.com/agentbag/agentbag-community/), free to join. Bugs go to [issues](https://github.com/agentbag/agentbag/issues/new/choose). For anything private, write to contact@agentbag.dev.
