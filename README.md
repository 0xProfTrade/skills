# OsmoMailer (OsmoraMails) agent skills

[Agent Skills](https://agentskills.io) that teach coding agents how to build for [Osmora-Mails](https://github.com/0xProfTrade/OsmoraMails).

| Skill | Use it for |
| --- | --- |
| [`create`](skills/create/) | Say what you want Osmora-Mails to do. Your agent builds it as a plugin, checks it, and helps you publish it |
| [`publish`](skills/publish/) | Publish an extension release and open a pull request to list it or update its version in the library |
| [`deploy`](skills/deploy/) | Put your own Osmora-Mails online (Cloudflare, Docker or Vercel), update it, and install plugins |
| [`manage`](skills/manage/) | Set up and run your Osmora-Mails: domains, mailboxes, accounts, plugins, backups |

## Install

```sh
npx skills add 0xProfTrade/skills
```

Run this in your project, select the skills and your coding agent, then start a new agent session. For OpenCode, install all four in the current project:

```sh
npx skills add 0xProfTrade/skills -a opencode --skill create publish deploy manage -y
npx skills list
```

These are instructions for your AI agent. Installation does not connect to a mailbox, grant admin rights or deploy anything. `manage` uses your existing authorized MCP connection, scoped API access or admin UI. `publish` can release to GitHub independently of the optional extensions catalog.

Source: [OsmoraMails/skills](https://github.com/0xProfTrade/OsmoraMails/tree/main/skills). License: AGPL-3.0.

## Use

Open your agent and ask, for example:

- "Post to my Slack channel when a customer writes to support@"
- "Add a button in the composer that inserts my meeting link"
- "Let me use Zoom for video calls"
- "Deploy Osmora-Mails to my Cloudflare account"
- "Install this plugin on my Osmora-Mails"
- "Add the domain example.com and make a mailbox"

The agent asks only if something is unclear, tells you what it will build, and waits for your yes.
