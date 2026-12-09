<p align="center"><img src="assets/msg91-logo.png" alt="MSG91" width="120"></p>

# MSG91 MCP

Lets AI assistants work with [MSG91](https://msg91.com): find the right MSG91 API for SMS, OTP, WhatsApp, Email, Voice and more, read its parameters, and call it correctly.

This is a remote MCP server (Streamable HTTP) at `https://mcp.msg91.com/mcp`. Nothing to install and no API key for the server itself.

## Tools
| Tool | What it does |
|---|---|
| `search_msg91_docs` | Search the MSG91 documentation with a natural-language question |
| `get_msg91_api_docs` | Browse the MSG91 API docs module by module, down to one endpoint as an OpenAPI file |
| `quickstart-msg91` | How to run any MSG91 API from the terminal |
| `call_any_api_of_msg91` | Call an MSG91 API on your signed-in account (can send SMS, WhatsApp, email and voice messages) |


## Connect from Cline
Install it from the Cline MCP Marketplace, or open **MCP Servers → Configure MCP Servers** and add this to `cline_mcp_settings.json`:
```json
{
  "mcpServers": {
    "msg91": {
      "type": "streamableHttp",
      "url": "https://mcp.msg91.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```
Agent-driven install steps are in [llms-install.md](llms-install.md).

## Connect from Claude Code
```bash
claude mcp add --transport http msg91 https://mcp.msg91.com/mcp
```

## Calling the MSG91 API
Run any MSG91 endpoint from your terminal (Node.js 18+):
```bash
npx docstar-cli msg91 <module> <endpoint> --<flag> "<value>"
# e.g.
npx docstar-cli msg91 whatsapp send-message-in-text --integrated_number "91XXXXXXXXXX" \
  --recipient_number "91YYYYYYYYYY" --content_type "text" --text "Hello"
```
The CLI asks for your MSG91 authkey in the terminal and can save it. Do not paste your authkey into an AI chat.

## MCP Registry
[server.json](server.json) is the listing for the official MCP Registry, as `com.msg91/mcp`. The `com.msg91` name is proven by owning the `msg91.com` domain.

One-time setup: create a signing key and publish its public half on `msg91.com` (Git Bash or any shell with OpenSSL):
```bash
openssl genpkey -algorithm Ed25519 -out mcp-registry-key.pem
echo "v=MCPv1; k=ed25519; p=$(openssl pkey -in mcp-registry-key.pem -pubout -outform DER | tail -c 32 | base64)"
```
Add the printed line as a TXT record on `msg91.com`. Keep `mcp-registry-key.pem` private and out of this repo.

Publish (bump `version` first for any later change):
```bash
mcp-publisher login dns --domain msg91.com --private-key "$(openssl pkey -in mcp-registry-key.pem -noout -text | grep -A3 'priv:' | tail -n +2 | tr -d ' :\n')"
mcp-publisher publish
```

## Links
- Website: https://msg91.com

## Using with GitHub Copilot

This repository is also a GitHub Copilot plugin (Agent Plugins v1.0.0): `plugin.json`, `mcp.json` for the remote server, and a skill, [`skills/msg91-messaging-workflows`](skills/msg91-messaging-workflows/SKILL.md), that tells Copilot how to use the MSG91 tools and what to ask you before it acts.

### Install
In Copilot CLI:
```bash
copilot plugin install walkover-mcp/msg91
```
or, inside an interactive session, `/plugin install walkover-mcp/msg91`. To add only the server, without the skill:
```bash
copilot mcp add --transport http msg91 https://mcp.msg91.com/mcp
```

### Sign in
There is no API key. The first time a tool needs your account, Copilot CLI opens a browser window for the MSG91 sign-in (OAuth). If `/mcp` shows the `msg91` server as `needs-auth`, run `/mcp auth msg91` (use the server name `/mcp` shows). The plugin stores no credentials.

### First test prompt
> Using MSG91, which endpoint sends an OTP by SMS and what parameters does it need? Read the docs only; send nothing.

### What the skill adds
- **Find the right MSG91 API and its exact parameters**: `quickstart-msg91`, `search_msg91_docs`, then `get_msg91_api_docs` down to one endpoint as an OpenAPI file, summarised with required parameters and what depends on your MSG91 account.
- **Add OTP or notification sending to an application**: writes the integration with the auth key, template ids and sender values read from environment variables, a mocked test, and no call to the live API.
- **Prepare and send one test message**: a confirmation block with channel, endpoint, recipient, content and cost note, then one call (or a command you run yourself in your own terminal).

### Safety
- Nothing is sent without a confirmation block (channel, endpoint, recipient, content, possible charges) and an explicit yes.
- Test sends go only to a recipient you name in the conversation, one at a time.
- The MSG91 auth key is never asked for, printed, stored or committed; code reads it from the environment.
- Sign-in to the MCP server is OAuth in your browser; the plugin stores no credentials.
- What each tool reads, sends and changes is listed in [`skills/msg91-messaging-workflows/references/safety-and-data.md`](skills/msg91-messaging-workflows/references/safety-and-data.md).

The `npx docstar-cli` example in "Calling the MSG91 API" above is a separate command-line tool that you run yourself in your own terminal. This plugin does not install it or run it. Copilot only prepares the command for you, and the CLI asks for your MSG91 auth key in your terminal, never in the chat.

## Using with Hermes Agent

This repository is also a Hermes Agent plugin. The package marks the MSG91 server `trust: untrusted`, so Hermes asks you before each MSG91 tool call that is not marked read-only.

### Install
```bash
hermes plugins install msg91
hermes plugins enable msg91
```

### Sign in (two steps)
```bash
hermes mcp add msg91 --url https://mcp.msg91.com/mcp --auth oauth
hermes config set mcp_servers.msg91.trust untrusted
```
The first command opens the MSG91 sign-in (OAuth); Hermes stores and refreshes the token. It also writes an `mcp_servers.msg91` entry in `config.yaml`, and that entry replaces the package's own server entry. On Hermes 0.23.6 and earlier this drops the package's `trust: untrusted`, so the second command puts it back and keeps the approval prompt. You can instead add the line yourself:
```yaml
mcp_servers:
  msg91:
    trust: untrusted
```
Keep the trust line on newer Hermes versions too. YOLO mode (`/yolo`, `--yolo`) and `approvals.mode: off` also skip this prompt, so leave them off while the MSG91 server is enabled.
