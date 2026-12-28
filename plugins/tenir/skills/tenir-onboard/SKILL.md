---
name: tenir-onboard
description: "Install Tenir on a Kubernetes cluster, from nothing to a first task that it keeps. Use when someone says \"install Tenir\", or wants it set up on a cluster."
---

Call the tool `guide` of the MCP server `tenir` with the topic `onboard`, and follow what it says, step by step. Without that tool, run `tenir guide onboard`: it prints the same.

The guide comes with the installed `tenir`, so it always fits that release. Do not go by what you remember of Tenir instead.

If `tenir` is not installed, say so, and ask before you install it:

```bash
curl -fsSL https://dl.tenir.dev/install.sh | bash
```

Then go on with `tenir guide onboard`: it signs the person in on the way. If `tenir` does not know the command `guide`, it is an earlier release: the same line updates it. If it still does not know it then, the release that has it is not out yet: say so, and stop there.
