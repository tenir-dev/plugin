---
name: tenir-onboard
description: "Install Tenir on a Kubernetes cluster, from nothing to a first task that it keeps. Use when someone says \"install Tenir\", or wants it set up on a cluster."
---

Call the tool `guide` of the MCP server `tenir` with the topic `onboard`, and follow what it says, step by step. Without that tool, run `tenir guide onboard`: it prints the same.

The guide comes with the installed `tenir`, so it always fits that release. Do not go by what you remember of Tenir instead.

If `tenir` is not installed, say so, and stop there. It has no public download at the moment: the person gets it by writing to contact@tenir.dev.

Then go on with `tenir guide onboard`: it signs the person in on the way. If `tenir` does not know the command `guide`, it is an earlier release: the person gets the newest at contact@tenir.dev. If it still does not know it then, the release that has it is not out yet: say so, and stop there.
