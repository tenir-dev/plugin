---
name: tenir-new-version
description: "Ship a new version of a workload that Tenir keeps, with its scenarios brought up to date. Use when someone says \"ship this\", or wants to update, release or roll out an agent that Tenir keeps."
---

Call the tool `guide` of the MCP server `tenir` with the topic `new-version`, and follow what it says, step by step. Without that tool, run `tenir guide new-version`: it prints the same.

The guide comes with the installed `tenir`, so it always fits that release. Do not go by what you remember of Tenir instead.

If `tenir` is not installed, say so. It comes with the person's Tenir account, so they install it themselves: on https://accounts.tenir.dev/install, the first command. Wait until they say that it is there.

Then the person signs in with `tenir login`, and starts a new session here so that the tools appear. If that asks for a Client ID, somebody else set Tenir up: https://docs.tenir.dev/coding-agent/ says what to get from them.
