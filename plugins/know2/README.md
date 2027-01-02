# Know2 for Claude

[Know2](https://www.know2.co) makes value investing easier by helping you understand the business behind a stock.

Every day, Know2 brings together company filings, earnings calls, management interviews and research shared by other investors
so you can trace a claim back to the original passage and do your own deep research.

## Just ask

Mention Know2 in your question so Claude knows to look there.

- “Use Know2 to explain how Costco makes money when it keeps prices so low.”
- “Are Moutai distributors holding more inventory than a year ago? Show me the evidence in Know2.”
- “I think AI will keep Micron’s profits growing. What in Know2 could prove me wrong?”

Your own notes and files count too, including files shared in your research groups. You don’t need to set up a project.

- “What do my notes and my group’s files in Know2 say about Moutai’s inventory? Where do they disagree?”
- “Save this as a private note in Know2 and keep the sources.”

## Connect your account

You need a Know2 account with external agent access enabled. During the beta, access is limited to invited accounts.

If you use Claude Code and haven’t installed the plugin yet, run this in a session (v2.1.275 or later).

```text
/plugin install know2 --marketplace InvRet/know2-plugin
```

1. In Claude Code, open `/mcp` and select **know2**. In Claude, open **Connectors** on the installed plugin’s page and choose **Connect**.
2. Sign in to Know2 in your browser. Review the requested permissions and choose **Allow**. Start with read access if you just want to explore.
3. Ask Claude which Know2 account is connected and what it can do.

## Permissions and costs

**Read** lets Claude view accessible company pages, projects, cards, reports and source excerpts, including your own notes and files and those of groups you belong to. **Write** lets Claude save private notes, create projects, add sources, replace project instructions and edit cards. **Spend** lets Claude use Know2 credits, called knowledge beans, for research and report synthesis.

The skill asks for approval after showing a block research estimate. Actual usage can vary. Combining cards into a draft report also uses credits. Review the evidence and any AI-generated conclusions before relying on them. You decide whether to publish on Know2. The plugin provides research assistance and cannot place trades or move funds.

## What happens to your data

The plugin includes a skill and a remote connection to [Know2](https://www.know2.co). It runs no local server. Claude sends tool inputs, such as a company ticker, search terms, project IDs or edits, to Know2. Know2 returns results such as research notes and cited excerpts. You can open the original passages in Know2.

When you add a source, Know2 can save your text, fetch a public URL you specify or issue a temporary upload link. In Claude Code, uploading a local file can involve running `curl` to send the selected file to Know2. Review the command and file before approving it. Research can also include public web searches. Know2 stores project content and may send relevant inputs and selected material to AI providers to perform the tasks you request.

## Help and privacy

If sign-in fails, check that your account has beta access. If an action is unavailable, check the permissions you granted. You can revoke access under [API Tokens → Connected apps](https://www.know2.co/settings/api-tokens). Disconnecting leaves your projects in Know2.

[Setup guide](https://www.know2.co/helpcenter/agent-connect) · [Privacy policy](https://www.know2.co/privacy) · [Contact support](mailto:support@invret.co)
