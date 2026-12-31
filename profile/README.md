# Lisa Harness

Lisa is an AI agent harness and MCP-based runtime built around an extensible, intent-driven, tool-enabled turn loop.

## Reasons to use it

**An agent that knows what "done" means:**
The harness (not the model) tracks progress and verifies the work. ✅

**Transparent built-in sandboxing:**
No direct file system access and bash runs in
[bubblewrap](https://github.com/containers/bubblewrap)
on [overlayfs](https://www.kernel.org/doc/html/latest/filesystems/overlayfs.html)
on Linux. 🛡️

**Runs locally:**
No server-side API or analytics/telemetry. Just you and your agents. 🔐

## Getting started

- **Like the project** [Star the repo](https://github.com/Lisa-Harness/lisa)! ⭐
- **Run Lisa** [Install lisa-cli](https://github.com/Lisa-Harness/lisa-cli#install)! 🚀

Lisa is a kernel, runtime, and SDK,
so running it requires a runtime "host."
The host supplies a transport,
LLM/model access,
and bootstraps the MCP and proxy servers.
It can also load packs to supply any combination of modes, proxies, servers, tools, and workflows.
[lisa-cli](https://github.com/Lisa-Harness/lisa-cli) is a full-featured pack-loading host.

## Key turn loop features

- **Intent-driven modes** reset the system prompt and control which tools are available.
- **Effect receipt collection** enables the harness to verify the model deliverables.
- **Event-driven model routing** changes the model dynamically based on runtime state.
- **Harness-enforced limits** on iterations, mode switches, tokens, and tool calls.
- **Harness-managed model context** without summarization or lossy compaction.

## Components

| Repository | Role |
| --- | --- |
| [lisa](https://github.com/Lisa-Harness/lisa) | The kernel, SDK, and runtime — start here to understand or contribute to the project |
| [lisa-cli](https://github.com/Lisa-Harness/lisa-cli) | Full-featured reference host for installing and running Lisa and packs |
| [lisa-go](https://github.com/Lisa-Harness/lisa-go) | *Experimental* Go connector SDK, MCP servers and host/embed tooling |
| [lisa-pack-*](https://github.com/orgs/Lisa-Harness/repositories?q=lisa-pack) | Loadable capability packs |

## Docs

See the [documentation index](https://github.com/Lisa-Harness/lisa/blob/main/docs/README.md),
[getting started guide](https://github.com/Lisa-Harness/lisa/blob/main/docs/GETTING_STARTED.md),
or [pack authoring guide](https://github.com/Lisa-Harness/lisa/blob/main/docs/PACK_AUTHORING_GUIDE.md).

## Contribute

- [Issues](https://github.com/Lisa-Harness/lisa/issues) — bugs and features, with a minimal reproduction
- [Contributing](https://github.com/Lisa-Harness/lisa/blob/main/CONTRIBUTING.md) and [Code of Conduct](https://github.com/Lisa-Harness/lisa/blob/main/CODE_OF_CONDUCT.md)
- [Security policy](https://github.com/Lisa-Harness/lisa/blob/main/SECURITY.md) with private vulnerability reporting
