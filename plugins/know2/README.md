# Know2 for Claude

Trace a claim about a public company back to the passage that supports it. Know2 connects Claude to company filings, earnings calls, announcements and your own research projects. The included `know2-research` skill helps Claude turn a question into a set of research notes and a report you can check, one citation at a time.

## Connect your account

You need a Know2 account with external agent access enabled. During the beta, access is limited to invited accounts.

If you use Claude Code and haven’t installed the plugin yet, run this in a session (v2.1.275 or later).

```text
/plugin install know2 --marketplace InvRet/know2-plugin
```

1. In Claude Code, open `/mcp` and select **know2**. In Claude, open **Connectors** on the installed plugin’s page and choose **Connect**.
2. Sign in to Know2 in your browser. Review the requested permissions and choose **Allow**. Start with read access if you just want to explore.
3. Ask Claude which Know2 account is connected and what it can do.

## Try it with Micron

- **Read** — “Find Micron Technology (MU) in Know2. List the research cards I can read and open the one most relevant to high-bandwidth memory. Tell me if there is no match.”
- **Plan** — “Create a Know2 project for Micron. Add a section asking how HBM affects capital spending. Show me the estimated cost and stop before starting research.”
- **Check a claim** — “In my Micron project, find a passage about capital spending. Quote it with the source and date if available. Explain what it establishes and what remains uncertain.”

## Permissions and costs

**Read** lets Claude view accessible company pages, projects, cards, reports and source excerpts. **Write** lets Claude create projects, add sources, replace project instructions and edit cards. **Spend** lets Claude use Know2 credits, called knowledge beans, for research and report synthesis.

The skill asks for approval after showing a block research estimate. Actual usage can vary. Combining cards into a draft report also uses credits. Review the evidence and any AI-generated conclusions before relying on them. You decide whether to publish on Know2. The plugin provides research assistance and cannot place trades or move funds.

## What happens to your data

The plugin includes a skill and a remote connection to [Know2](https://www.know2.co). It runs no local server. Claude sends tool inputs, such as a company ticker, search terms, project IDs or edits, to Know2. Know2 returns results such as research notes and cited excerpts. You can open the original passages in Know2.

When you add a source, Know2 can save your text, fetch a public URL you specify or issue a temporary upload link. In Claude Code, uploading a local file can involve running `curl` to send the selected file to Know2. Review the command and file before approving it. Research can also include public web searches. Know2 stores project content and may send relevant inputs and selected material to AI providers to perform the tasks you request.

## Help and privacy

If sign-in fails, check that your account has beta access. If an action is unavailable, check the permissions you granted. You can revoke access under [API Tokens → Connected apps](https://www.know2.co/settings/api-tokens). Disconnecting leaves your projects in Know2.

[Setup guide](https://www.know2.co/helpcenter/agent-connect) · [Privacy policy](https://www.know2.co/privacy) · [Contact support](mailto:support@invret.co)
