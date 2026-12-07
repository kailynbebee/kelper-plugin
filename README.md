# Kelper for Claude

The Claude plugin for [Kelper](https://kelper.co), a household's notes held in common. Its one skill, `kelper-household`, teaches Claude to file what you mention about your home (pets, repairs, the HOA, meals, trips, plans together) into your household's Kelper, answer from what's there, say what it assumed, and otherwise stay quiet. It never reminds or nudges.

## What it reads and writes

The skill does nothing on its own. It works through the Kelper connector at `https://kelper.co/mcp`, which you sign in to with your Kelper account. Through it, Claude reads your household's pages and adds or changes pages when you ask it to. Everything in Kelper is shared with everyone in your household. The skill never stores passwords, card numbers, or other secrets.

## Install

Kelper is invite-only for now, so you need an account first.

1. **Add the connector.** In Claude, go to Settings › Connectors › Add custom connector and paste `https://kelper.co/mcp`. Under advanced settings, paste the client ID that came with your invite. Sign in when Claude asks.
2. **Add this plugin.** In the Claude app, add a plugin marketplace from GitHub, `kailynbebee/kelper-plugin`, turn on **Sync automatically**, and install `kelper`. If you installed Kelper from a zip before, remove that copy so two don't load. In Claude Code, run `/plugin marketplace add kailynbebee/kelper-plugin`, then `/plugin install kelper@kelper`, and turn on auto-update for the marketplace in `/plugin`.

Updates arrive on their own after that.

## License

Copyright 2026 Kailyn Bebee. All rights reserved. You may install and use this plugin with your own Kelper account; you may not copy, modify, or redistribute it. See [LICENSE](LICENSE). The Kelper name and logo, the app, and its connector aren't covered.
