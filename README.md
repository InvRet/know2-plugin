# Know2 for Claude and Codex

Research companies with [Know2](https://www.know2.co). Trace a claim back to the passage in a filing,
earnings call or your own file, challenge the interpretation and decide what goes into the report.
Know2 shares research and excerpts, never whole documents.

This repository is a plugin marketplace for **Claude Code** and **Codex**. The plugin adds the Know2 MCP server
(`https://api.know2.co/mcp`) and the `know2-research` skill.

## Try a research question

> Write a Know2 report on Micron. Do HBM supply agreements protect margins in a downturn?

When you request a report, the agent offers two modes unless you have already chosen one.

- **Guided Research** is recommended for investment decisions. Review each draft card, its evidence,
  calculations and uncertainties. Challenge a claim or add a file, then decide what to carry forward.
  After you confirm the overall conclusion, Know2 assembles the accepted cards without AI rewriting.
- **Quick Research** is useful for initial screening. The agent reviews the cards and assembles
  an edited first draft for you to review at the end.

In both modes you control spending and publish the report yourself. The agent manages review pauses.

## Claude Code

```
/plugin marketplace add InvRet/know2-plugin
/plugin install know2@know2
```

Then run `/mcp`, choose **know2** and sign in to Know2 in the browser that opens. Pick what Claude may do:
read, write, and (optionally) spend knowledge beans with a daily limit.

## Codex

```sh
codex plugin marketplace add InvRet/know2-plugin
codex plugin add know2@know2
codex mcp login know2
```

## claude.ai and Claude Desktop

Settings → Connectors → Add custom connector → `https://api.know2.co/mcp`, then **Connect** and sign in to Know2.

## With a personal access token instead of signing in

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
| Projects | `list_projects`, `get_project`, `create_project`, `set_research_memory`, `add_block` |
| Research a block | `start_block_research`, `estimate_block_cost`, `get_block_sources`, `search_files`, `add_block_sources`, `remove_block_source`, `confirm_block_sources`, `get_block`, `finish_block` |
| Evidence | `search_evidence`, `read_evidence`, `get_evidence` |
| Cards and reports | `get_card`, `update_card`, `start_report_synthesis`, `get_synthesis_status`, `get_report` |
| Your own sources | `add_text_source`, `add_url_source`, `get_upload_link`, `get_source_status` |
| Companies | `search_companies`, `get_company`, `whoami` |

Research and report synthesis require spend permission. The agent checks the estimate for each block and
asks before spending beyond the scope you authorized.
Disconnect any time in Know2 → Settings → API tokens → Connected apps.

Help: https://www.know2.co/helpcenter/agent-connect · Privacy: https://www.know2.co/privacy
