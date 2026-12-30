---
name: tenir-explain
description: "Find out why a workload that Tenir runs is not kept, why a run failed, or why a new version did not take over, from its log and its source. Use when someone asks \"why isn't it kept?\", what happened to a run, or what Tenir waits for."
---

Call the tool `guide` of the MCP server `tenir` with the topic `explain`, and follow what it says, step by step. Without that tool, run `tenir guide explain`: it prints the same.

The guide comes with the installed `tenir`, so it always fits that release. Do not go by what you remember of Tenir instead.

If `tenir` is not installed, say so, and stop there. It has no public download at the moment: the person gets it by writing to contact@tenir.dev.

Then the person signs in with `tenir login`, and starts a new session here so that the tools appear. If that asks for a Client ID, somebody else set Tenir up: https://github.com/tenir-dev/tenir/blob/main/docs/guides/coding-agent.md#if-somebody-else-set-tenir-up says what to get from them. If `tenir` does not know the command `guide`, it is an earlier release: the person gets the newest at contact@tenir.dev. If it still does not know it then, the release that has it is not out yet: say so, and stop there.
