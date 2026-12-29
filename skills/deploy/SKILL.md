---
name: deploy
description: Deploy or update OsmoMailer (OsmoraMails, Osmora-Mails) on Cloudflare, Docker or Vercel, or install official and community plugins.
---

# Deploy Osmora-Mails and install plugins

The person wants their own Osmora-Mails online, or a plugin added to it. You do the work; they make the choices and enter the secrets.

The docs are the truth. Read them first, from the Osmora-Mails folder or at `https://github.com/0xProfTrade/OsmoraMails/tree/main/docs`. Do not copy them from memory.

## How to talk

- Plain words. Say what will happen and what it costs, not how it works inside.
- Name the real things: the host, the accounts, the tokens and what each can do.

## Secrets

- Ask for tokens and passwords with a secret input only.
- Never print them, commit them, put them in a file Git tracks, or type them in a command.
- Give each token the fewest permissions. Say what each permission is for.
- The person makes the first admin password themselves, in the browser.

## Deploy

1. **Ask where.** Only if they have not said. Cloudflare is the simplest. Docker runs on their own server. Vercel needs more services.
2. **Read the guide:** `README.md` ("Deploy with an AI agent"), then one of `docs/deploy-cloudflare.md`, `docs/deploy-docker.md`, `docs/deploy-vercel.md`. `docs/deployment.md` covers storage and updates.
3. **Say the plan, then wait for a yes.** What gets created, what they must provide (domain, accounts, tokens), what it may cost, and that it goes live.
4. **Do it** as the guide says. Keep the names the guide says to keep. Do not run database migrations by hand: the `/setup` page does it.
5. **Hand over.** Give the address and what is left. They open `/setup`, make the admin account and add their domain. Then use the `manage` skill if they want help with the rest.

If a step fails, read the guide's troubleshooting section and `docs/troubleshooting.md`. Say what failed in plain words.

## Update

Follow "Updating Osmora-Mails" in `docs/deployment.md` (Cloudflare, Vercel) or "Update" in `docs/deploy-docker.md`. Back up first. Ask before updating a live site.

## Install a plugin

Plugins are downloaded from GitHub when Osmora-Mails is built. Which line to add depends on whose plugin it is. Details: `docs/apps-and-plugins.md` and `docs/releasing-a-plugin.md`.

Read `AGENTS.md` first. Never edit, reset or stage `osmoramails.config.json`. Show the user any needed entries and preserve existing pins. Before updating Cloudflare, verify the target Worker and preserve environment-specific bindings, secrets, queues and routes.

1. **Official plugin.** A bare ID like `app-email` resolves to `Osmora-Capital/plugin-app-email`. Check `npx osmoramails list`. If `packages/plugin-<id>` exists, inspect its manifest and version first. Keep existing checkouts; a CLI pin mismatch is not permission to move or overwrite them. For a missing plugin preview `npx osmoramails add app-email --dry-run` using the requested ID. After approval run without `--dry-run` in the project root. This downloads local files; verify the selected version and rebuild. For a running installation use Admin → Plugins or `manage_plugins` when available.
2. **Community plugin.** Show the user `"<owner>/0xProfTrade-<id>": "<version>"` under `plugins` for a remote release. Check `listEntry` in `scripts/resolve-plugins-utils.mjs` against the manifest ID. For local checkouts use the bare ID. Use exact versions and rebuild or redeploy after approval.

Before adding someone else's plugin:

- Tell the person it runs inside their Osmora-Mails, next to their mail, and show what it asks for (`capabilities`, `requires` in its `package.json`). Let them decide.
- Check that the release tag, the version and the id match.
- If `plugins` is empty, every official plugin is built. One new line would drop the rest, so add the official ones first (`DEFAULT_PLUGINS` in `scripts/resolve-plugins-utils.mjs`).
- The Docker prebuilt image has only the official plugins. Others need a build from source.

Ask before pushing: pushing usually changes the live site right away.
