---
name: know2-research
description: Write an investment research report with Know2 (the know2 MCP tools) — you plan and write, Know2's research agent reads filings, calls and the user's files block by block and drafts evidence-backed cards. Use when the user, in any language, asks to research a company or question on Know2, to have Know2 gather the material while you write, to turn Know2 draft cards into a report or plain-language prose, or to cite Know2 evidence.
---

# Research reports with Know2

Know2's tools are in the know2 MCP server. Every result carries `next`, which says what to do next: follow it.

Talk to the user in their language. Write block names, questions and cards in the language of the report.

## Who does what

| Who | Does what |
|---|---|
| You (the orchestrator) | Settle the reader and the outline, write the research memory, pick each block's questions and sources, read the drafts, rewrite every card for the reader, remove repetition, keep one voice |
| Know2's agent | For each block, finds evidence in the sources for its questions (evidence blocks, `eb_id`) and writes one draft card with citations |
| The user | Approves spending knowledge beans, and publishes on the web at the end (you never publish) |

Each `[^n]` on a card points to one evidence block in `sources`, which opens the original passage. That is what a Know2 card is worth: never lose it when rewriting.

Know2 never hands out whole documents: only what has been researched (cards, reports, company pages) and evidence block excerpts. Every fact you use must be in some evidence block.

## Before you start

- `whoami`: who you are connected as and what you may do (`read`, `write`, `spend` knowledge beans, and the daily limit). An action outside those levels fails with `ScopeDenied`: ask the user to reconnect and tick that level, or change it in Know2 under Settings → API tokens.
- Ask the user: who the report is for, what tone, roughly how many chapters, and which materials they already have.

## Workflow

### 1. Project and sources

- Existing project: `list_projects` → `get_project` (research memory, blocks and their phases, source list).
- New project: `create_project` with the company's `ticker` (look it up with `search_companies`), so the company's annual reports, earnings calls and announcements are all in the project's sources. Then `add_block` for each chapter, naming each block as a plain-language question.
- A company: `get_company` (who it is, its wiki contents); read any card with `get_card`.
- The user's own material:
  - A passage of text (an interview, notes, something you read for the user): `add_text_source`
  - An article or file on the web: `add_url_source`
  - A file on the user's computer: `get_upload_link`, then run the curl command it returns in a terminal (fill in the file path)
  - Then poll `get_source_status` until it is `indexed`

### 2. Research memory

`set_research_memory` replaces the whole thing (at most 8,000 characters; only the project's creator can write it). Know2's agent reads it for every block. Cover: the goal; the reader and the tone; the outline (what each chapter covers and **what it does not**); conventions and terms (fiscal year, units, name translations).

### 3. Research block by block

At most 2 blocks can be in progress at once (a third fails with `blocks_full`). Start with the most basic block, and read its draft before you settle the blocks after it.

1. `start_block_research`: 1–5 questions, each at most 200 characters, in plain language whose answer can be found in the sources. Drop what earlier blocks already answered.
   **This spends knowledge beans**: call it once without `confirm_cost` to get the `estimate`, tell the user "this block costs about N knowledge beans", and call again with `confirm_cost: true` only after the user agrees. `daily_limit` means this connection has hit today's spending limit: tell the user.
2. `get_block_sources`: `selected` files are ticked by default, and `gist` says what each file is about. Adjust using what earlier drafts taught you: `search_files` finds files by name, `add_block_sources` adds them, `remove_block_source` drops one.
3. `confirm_block_sources` (`web_search` also searches public web pages). Know2 then reads, usually for 5–15 minutes.
4. Check `get_block` every minute or two, not back to back. When it stops at `review_card`, the draft is ready.

### 4. Read the draft and accept it

In `get_block`: `card.markdown` is the draft, and `card.sources` adds the file, page and excerpt for each `eb_id`. `evidence` lists every evidence block of the block: `cited` says whether the text cites it, and `citable: false` means the researcher ruled it out, so it must not be cited. The three closing sections the agent appends (sources, points to confirm, and highlights left out of the card) tell you what is still unused.

Then `finish_block`: this version is kept as the draft (read-only) and the block moves to a new version, which is the one you edit from now on. Use this block's draft to settle the next block's questions and sources.

### 5. Rewrite: edit all cards in one context

Once every block is accepted, read all the cards in one go and rewrite them following the research memory, with `update_card`:

- Rewrite the text for the reader and the tone, and delete anything another card already says (keep it only in the chapter it belongs to). A card's title is one full-sentence question; change it with `title`.
- **Cite only evidence blocks**: citable ones from this block's `evidence`, or ones you found with `search_evidence` / `read_evidence`. Never copy an `eb_id` from another block, and never make one up.
- Write `sources` as `[{"index": "1", "eb_id": 123}, …]`, matching the `[^n]` in the text one to one; do not write footnote definitions in the text. If they do not match, `update_card` changes nothing and tells you what is wrong.
- Never lose or invent a number: every number in the new text must appear in the excerpt of an evidence block it cites.
- Leave the three closing sections as they are (report synthesis strips them).
- `unlinked_eb_ids` in the result are evidence blocks that did not get linked: use another passage, or delete that sentence.
- If the update fails because the card was modified by someone else, the user edited it on the web: `get_block` again and redo your edit. Draft cards and old versions are refused; the error's `latest_card_id` is the card to edit.

### 5.1 Filling in facts

When a fact is missing, you do not need to rerun the block:

1. `search_evidence`: words or a regex, case-insensitive; Simplified and Traditional Chinese match each other. Each hit is a passage of the original with its `eb_id`, file and page, and can be cited directly. `block_id` limits the search to this block's sources, `file_id` to one file. If nothing turns up, try other wording: the words the source itself uses (the Chinese term in a Chinese filing, "gross margin" in an English one), a number, a person's name as written in the source.
2. For context: `read_evidence` widens a hit before and after (80 lines at most in total). The widened passage is a new `eb_id`: cite that one.
3. If the project does not have the document: get it first (`add_url_source`, or ask the user for it), wait until it is indexed, then `search_evidence` with its `file_id`.
4. Passages you searched but never cited are cleared after 7 days. Each file allows only so many passages a day: on a 429, use what you already have.

### 6. Synthesize the report

`start_report_synthesis` (by default it uses each block's current card that has content), `get_synthesis_status` for progress, `get_report` to read the draft. Give the user the report link, and **leave publishing to the user**.

## Links for the user

- A project: `https://www.know2.co/projects/<project_id>`. Click a block in the left column; its conversation is on the right
- A card: `https://www.know2.co/shared/card/<card_id>`
- An evidence block in its original document: `https://www.know2.co/file/<file_id>?eb=<eb_id>`

## When something goes wrong

| What you see | What to do |
|---|---|
| `start_block_research` asks for `confirm_cost` | Expected: tell the user the estimate, and call again with `confirm_cost: true` once they agree |
| `daily_limit` | This connection has hit today's spending limit: ask the user to raise it on the token page, or to start this block on the web |
| `blocks_full` | `finish_block` a block in progress first |
| `started` | This block has already started: `get_block` to see where it is |
| 402 | Not enough knowledge beans: tell the user |
| `ScopeDenied` | This connection lacks that level: ask the user to reconnect and tick it |
| `RateLimited` | Too many calls: wait `retry_after` seconds |
| `confirm_block_sources` says it cannot confirm yet | Sources are still being gathered: wait, then `get_block_sources` again |
| `finish_block` fails with `not_ready` | The draft is not ready: `get_block` again a little later |
| `search_evidence` fails with `sources_not_confirmed` | This block's sources are not confirmed yet: search the whole project without `block_id` |
| `read_evidence` fails with `not_expandable` | Already at the edge or at 80 lines: search again with other words |
