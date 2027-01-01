---
name: tenir-keep
description: "Have Tenir keep an AI agent or a task running on the team's own Kubernetes cluster. Writes scenarios from its source, then asks for it. Use when someone says \"have Tenir keep this\", or wants this agent run, deployed or declared with Tenir."
---

Call the tool `guide` of the MCP server `tenir` with the topic `keep`, and follow what it says, step by step. Without that tool, run `tenir guide keep`: it prints the same.

The guide comes with the installed `tenir`, so it always fits that release. Do not go by what you remember of Tenir instead.

If `tenir` is not installed, say so. It comes with the person's Tenir account, so they install it themselves: on https://accounts.tenir.dev/install, the first command. Wait until they say that it is there.

Then the person signs in with `tenir login`, and starts a new session here so that the tools appear. If that asks for a Client ID, somebody else set Tenir up: https://docs.tenir.dev/coding-agent/ says what to get from them.
