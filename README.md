# Kaitet MCP server

A local MCP server for coding agents. It tells your agent which attack paths a Terraform change adds,
removes or changes, before you apply or merge it. It removes the values Terraform marks sensitive
before anything is sent to Kaitet, and it never runs Terraform.

This repository holds the released files only. Each version is a file on the
[releases page](https://github.com/Kaitet-Inc/mcp/releases).

## Install

You need Node.js 20.19 or later and a Kaitet account. `npx` runs a release from its URL, so there is
nothing to install first. The download needs no GitHub token or account.

Set the version once. Use the latest one on the releases page:

```
VERSION=0.10.0
KAITET_MCP="https://github.com/Kaitet-Inc/mcp/releases/download/v$VERSION/kaitet-mcp-$VERSION.tgz"
```

In the commands below, replace `<your Kaitet>` with the address you sign in at. They are written for
macOS and Linux shells; on Windows, put the full URL where `"$KAITET_MCP"` stands.

**An Enterprise workspace with SSO** can sign in through the browser:

```
npx -y "$KAITET_MCP" login --url https://<your Kaitet>
```

Then add the server to your agent. For Claude Code:

```
claude mcp add kaitet -- npx -y "$KAITET_MCP"
```

**Every other workspace** uses a Kaitet API key. Create one in Kaitet under Account → Security:
read-only to check changes, read and write to create and sync models. Then:

```
claude mcp add kaitet -e KAITET_API_KEY=kt_... -e KAITET_API_URL=https://<your Kaitet> -- npx -y "$KAITET_MCP"
```

The `README.md` inside each release file has the full reference: other MCP clients, the tools and CI
use. The GitHub Action it describes is in a private repository and is not part of these releases; in
CI, run the `assess` and `sync` commands from the release file.

## Upgrade

Run both lines again with the new version, written here as `x.y.z`: `KAITET_MCP` keeps the old address
until you do. Then remove the server:

```
VERSION=x.y.z
KAITET_MCP="https://github.com/Kaitet-Inc/mcp/releases/download/v$VERSION/kaitet-mcp-$VERSION.tgz"
claude mcp remove kaitet
```

and run your `claude mcp add` command from above again.

## Licence

The MCP server and the App Layer Scanner inside it are proprietary. See [LICENSE](LICENSE). You may
use them only with Kaitet.
