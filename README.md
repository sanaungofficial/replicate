# Replicate

Use a ScrollGem evidence pack to build a documented flow in your own repository. Each pack pairs observed states with screenshots, Help and developer references, and runnable acceptance cases.

## Install in Codex

Install the skill once. From the root of the project you want to work in, run:

```sh
replicate_release="$(mktemp -d)"
git clone --depth 1 --branch v0.1.2 https://github.com/sanaungofficial/replicate.git "$replicate_release"
mkdir -p .agents/skills
cp -R -n "$replicate_release/skills/replicate" .agents/skills/
```

Start Codex from that project and invoke `$replicate`. If Codex is already open and the skill does not appear, restart it.

## Load a flow

On ScrollGem, choose **Replicate this flow** and copy its prompt. ScrollGem MCP gives your coding tool the ordered screenshots as inline images, alongside the brief, docs, and tests. You can select the next group of screenshots if the response includes a next offset. For a local evidence directory, point the agent at its `manifest.json`.

```sh
codex mcp add scrollgem --url https://scrollgem.com/mcp
codex mcp login scrollgem
```

For other MCP clients, follow [ScrollGem MCP setup](https://scrollgem.com/member/explore/mcp). The Cal.com booking sample is also available on the read-only endpoint at `https://scrollgem.com/mcp/public`. REA is optional when a pack provides a replay.

## Try the skill

Open the [Cal.com booking lifecycle](https://scrollgem.com/member/explore/replicate/cal-com-booking) and copy the build prompt. You can also use the [synthetic example](examples/fixture.md) to review the workflow offline.
