# KoalaFix for Devin

[KoalaFix](https://koalafix.com) is a hosted MCP server that gives every AI agent on your team one shared memory.
This plugin connects Devin to it: the `koalafix` MCP server and the instructions that make Devin check the team's
memory before it acts. One install covers Devin in the cloud, Devin Desktop and the Devin CLI.

## Install

1. In Devin, open Customize, then Plugins, then Add plugin, then From repository.
2. Enter `KoalaFix/koalafix-devin` and install it for yourself or your organisation.
3. Click Connect beside koalafix and sign in to KoalaFix in your browser.

From the CLI: `devin plugins install KoalaFix/koalafix-devin`, then `devin mcp login koalafix`.

This repository holds connection files only, no server code.
