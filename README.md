# Know2 for Claude and Codex

[Know2](https://www.know2.co) makes value investing easier by helping you understand the business behind a stock.

Every day, Know2 brings together company filings, earnings calls, management interviews and research shared by other investors
so you can trace a claim back to the original passage and do your own deep research.

## Just ask

Mention Know2 in your question so Claude or Codex knows to look there.

- “Use Know2 to explain how Costco makes money when it keeps prices so low.”
- “Are Moutai distributors holding more inventory than a year ago? Show me the evidence in Know2.”
- “I think AI will keep Micron’s profits growing. What in Know2 could prove me wrong?”

Your own notes and files count too, including files shared in your research groups. You don’t need to set up a project.

- “What do my notes and my group’s files in Know2 say about Moutai’s inventory? Where do they disagree?”
- “Save this as a private note in Know2 and keep the sources.”

## Deep research a company

Tell Claude or Codex which company to research and what you want to find out. Unless you've already chosen a mode,
you'll get two options.

- **Guided Research** lets you check the evidence and calculations one section at a time. Challenge a claim,
  add a file or flag what's still uncertain. Once you approve the conclusion, Know2 puts the sections
  together and keeps the wording you approved.
- **Quick Research** gives you a first draft to review all at once. Claude or Codex checks the research
  and puts the report together for you.

In both modes you control spending and decide whether to publish the report.

## Connect Know2

The plugin for **Claude Code** and **Codex** includes the Know2 MCP server
(`https://api.know2.co/mcp`) and the `know2-research` skill.
Know2 shares research and excerpts, never whole source documents.

### Claude Code

```
/plugin marketplace add InvRet/know2-plugin
/plugin install know2@know2
```

Then run `/mcp`, choose **know2** and sign in to Know2 in the browser that opens. Pick what Claude may do:
read, write, and (optionally) spend knowledge beans with a daily limit.

### Codex

```sh
codex plugin marketplace add InvRet/know2-plugin
codex plugin add know2@know2
codex mcp login know2
```

### claude.ai and Claude Desktop

Settings → Connectors → Add custom connector → `https://api.know2.co/mcp`, then **Connect** and sign in to Know2.

### With a personal access token instead of signing in

Create a token in Know2 → Settings → API tokens (choose read / write / spend), then:

```sh
claude mcp add --transport http know2 https://api.know2.co/mcp --header "Authorization: Bearer $KNOW2_API_TOKEN"
```

or in `~/.codex/config.toml`:

```toml
[mcp_servers.know2]
url = "https://api.know2.co/mcp"
bearer_token_env_var = "KNOW2_API_TOKEN"
```

## What it can do

| Area | Tools |
|---|---|
| Companies | `search_companies`, `get_company` |
| Find what’s in Know2 | `list_datasources`, `search_datasources` |
| Notes, cards and reports | `search_research`, `get_card`, `get_report`, `create_card`, `update_card` |
| Original passages | `search_evidence`, `read_evidence` |
| Projects | `get_project`, `create_project`, `set_research_memory`, `add_block` |
| Your own sources | `add_text_source`, `add_url_source`, `get_upload_link`, `get_source_status` |
| Research a block | `estimate_block_cost`, `start_block_research`, `get_block_sources`, `confirm_block_sources`, `get_block`, `finish_block` |
| Report | `start_report_synthesis`, `get_synthesis_status` |
| Account | `whoami` |

Research and report synthesis require spend permission. The agent checks the estimate for each block and
asks before spending beyond the scope you authorized.
Disconnect any time in Know2 → Settings → API tokens → Connected apps.

Help: https://www.know2.co/helpcenter/agent-connect · Privacy: https://www.know2.co/privacy
