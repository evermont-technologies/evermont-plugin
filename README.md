![Evermont](.claude-plugin/icon.png)

# Evermont

Evermont gives insurers, MGAs and other insurance professionals the evidence
behind pricing, product and underwriting decisions. Use it in Claude, Codex and
ChatGPT to compare competitors' rate changes and filed rates, watch new filings
in the states and lines you care about, and check every figure against its
source page. Evermont makes no decision about any individual policyholder.

## What's included

- **The Evermont connector**: one remote MCP connection to `https://api.evermont.ai/mcp`. You sign
  in with your Evermont account (OAuth); the plugin itself stores no
  credentials or other secrets.
- **Skills** that tell the agent which Evermont tools to use and in what
  order:
  - **evermont-research**: market and regulatory questions answered from filings and state guidance, with sources: compare rate changes, check supporting pages and open public SERFF filings.
  - **evermont-monitoring**: a regular watch on competitors' filings: weekly review, big rate moves, monthly summary.

## Before you start

You need an Evermont organization account. If your company does not have
one yet, contact us at https://evermont.ai/contact or hi@evermont.ai.

## Install

### Claude Code

Install the connector and skills:

```
/plugin marketplace add evermont-technologies/evermont-plugin
/plugin install evermont@evermont
```

Then open `/mcp`, select Evermont, and sign in with your Evermont account.

Connector-only fallback:

```bash
claude mcp add --scope user --transport http evermont https://api.evermont.ai/mcp
```

Then open `/mcp`, select Evermont, and sign in with your Evermont account.
Copy each folder in `skills/*` to `~/.claude/skills/` for research, pricing comparisons and competitor monitoring.

### Claude Cowork and claude.ai

[Open Evermont in Claude](https://claude.ai/directory/connectors/evermont).
Click **Connect** or **Install**. If you see **Request**, ask your admin.
Sign in if asked, check your team and access, then click **Approve**.
Use **Try in chat** if shown. For [manual setup](https://evermont.ai/docs#claude),
use `https://api.evermont.ai/mcp`.

The plugin, with the skills, is also in Claude's plugin directory: find it under
**Customize > Plugins > Discover**. You can also add this repository as a marketplace from **Customize > Plugins > Add > Add marketplace**. After
installing, open the plugin's **Connectors** tab and sign in.

### ChatGPT

[Open Evermont in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6af27fbe05548191b8872941a1b6143f), or search **Evermont**
under **Plugins**. Click **Install plugin**, sign in with your Evermont account
and click **Approve**. In a new chat, type **@Evermont**.

If your workspace admin has not allowed the plugin, ask them to, or on ChatGPT
on the web choose **Plugins > + > Add custom MCP server**, name it Evermont MCP,
enter `https://api.evermont.ai/mcp` as the server URL, choose OAuth authentication and accept the
risk warning, then **Create as a plugin** and sign in. Custom servers with full
read and write access need a Business, Enterprise or Edu workspace.

### Codex

Codex uses the same OpenAI plugin directory as ChatGPT: install Evermont from it
and sign in when asked. Or connect the server yourself by adding this block to
`~/.codex/config.toml`:

```toml
[mcp_servers.evermont]
url = "https://api.evermont.ai/mcp"
startup_timeout_sec = 20
tool_timeout_sec = 200
```

Running `codex mcp add evermont --url https://api.evermont.ai/mcp` starts OAuth automatically.
After adding the TOML block manually, run `codex mcp login evermont`, or in the Codex IDE extension
(gear menu > **MCP servers**) or the ChatGPT desktop app
(**Settings > MCP servers**) select **Authenticate** next to evermont. Then
complete the sign-in in your browser. To use the skills without the plugin,
copy each folder in `skills/` to `~/.agents/skills/`.

## Check the connection

Ask your agent: *"Which Evermont account am I using, and how much of my monthly allowance have I used?"*

Try these:

- **Compare the market.** "Compare two recent NC homeowners rate filings in SERFF. Show each requested change and link to its supporting page."
  Open the cited page to check the figure. Ask which sources were missing.
- **Compare filed rates.** "Compare the base rates and age factors three Pennsylvania pet insurers filed for dogs, with a link to each rate page."
  Check each factor against the linked rate page before comparing
  premiums.

## Data and privacy

This plugin contains only Markdown skills, JSON manifests and one icon image. It runs
no programs, hooks or scripts on your computer, and it connects to one
server, `https://api.evermont.ai/mcp`. When your agent calls an Evermont tool, the tool's inputs
(for example search terms, companies, states and lines) are sent over HTTPS to that server and handled under your
organization's Evermont account. Apart from connection details (your sign-in
token, your IP address and client software information), Evermont receives
only those inputs, not your conversation history.
Evermont uses the service providers named in its privacy policy to run the
service, and that policy says what reaches an AI provider. Results can include temporary download links to public
SERFF documents. Evermont records each
tool call in your organization's usage history. See the privacy policy and
terms below.

## Links

- Documentation: https://evermont.ai/docs
- Privacy policy: https://evermont.ai/privacy
- Terms of service: https://evermont.ai/terms
- Support: https://evermont.ai/contact or hi@evermont.ai

## License

Proprietary to Evermont Inc. See [LICENSE](LICENSE) for the
terms under which you may use this plugin with the Evermont service.
