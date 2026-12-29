---
name: know2-research
description: Write an investment research report with Know2 (the know2 MCP tools) — you plan and write, Know2's research agent reads filings, calls and the user's files block by block and drafts evidence-backed cards. Use when the user asks to research a company or question on Know2, to turn Know2 draft cards into a report, or to cite Know2 evidence. 用户说「在 Know2 上做一份 XX 报告」「用 Know2 查资料、你来写」「把这几张底稿卡改成大白话」时用。
---

# 用 Know2 做研究报告

Know2 的工具都在 know2 这个 MCP 里。每个结果带 `next`，说下一步做什么，照着走。

## 分工

| 谁 | 做什么 |
|---|---|
| 你（编排方） | 定读者和大纲、写研究记忆、逐块定研究问题和资料、读底稿、把各张卡改写给读者、去重、统一口吻 |
| Know2 的 Agent | 每个板块按问题在资料里找证据（证据块，`eb_id`），写一张带出处的底稿卡 |
| 用户 | 同意花知识豆、最后在网页上发布（发布你不做） |

卡上的每个 `[^n]` 对应 `sources` 里的一个证据块，点开能跳回原文那一段。这是 Know2 卡片的价值，改写时不能弄丢。

Know2 不给整份原文：只给研究过的东西（卡、报告、公司页）和证据块摘录。要用的事实必须在某个证据块里。

## 开始前

- `whoami`：看连的是谁、能做什么（`read` 读、`write` 写、`spend` 花知识豆，以及每天上限）。缺档位的动作会报 `ScopeDenied`：请用户重新连接时勾上，或在 Know2「设置 → API 令牌」调。
- 问清楚：报告给谁看、什么口吻、大概几章、手上有哪些资料。

## 流程

### 1. 项目和资料

- 已有项目：`list_projects` → `get_project`（研究记忆、板块和阶段、资料清单）。
- 新项目：`create_project`，带上公司的 `ticker`（`search_companies` 查），这家公司的年报、电话会、公告就都在项目资料里。再按章 `add_block`，板块名写成大白话问题。
- 看公司：`get_company`（公司是谁、Wiki 目录），要看哪张卡用 `get_card`。
- 用户自己的资料：
  - 一段文字（访谈、笔记、你替用户读过的东西）：`add_text_source`
  - 网上的文章或文件：`add_url_source`
  - 用户电脑上的文件：`get_upload_link`，在终端跑它给的 curl（把文件路径填进去）
  - 然后 `get_source_status` 等到 `indexed`

### 2. 研究记忆

`set_research_memory` 整篇换掉（≤8000 字，只有项目创建者能写），Know2 的 Agent 每个板块都读。写：目标；读者和口吻；大纲（每章讲什么、**不讲什么**）；口径和术语（财年、单位、译名）。

### 3. 逐块研究

同时最多 2 个板块在做（第 3 个报 `blocks_full`）。先做最基础的那块，读完它的底稿再定后面的。

1. `start_block_research`：1～5 问，每问 ≤200 字，写成能在资料里搜到答案的大白话，去掉前面板块答过的。
   **会花知识豆**：先不带 `confirm_cost` 调一次，拿到预估（`estimate`），告诉用户「这一块大约 N 知识豆」，用户同意后再带 `confirm_cost: true` 调。报 `daily_limit` 是这个连接今天花到上限了，告诉用户。
2. `get_block_sources`：`selected` 是默认勾上的，`gist` 是这份讲什么。按前面底稿的反馈调：`search_files` 按文件名找、`add_block_sources` 加、`remove_block_source` 去掉。
3. `confirm_block_sources`（`web_search` 另外搜网上公开资料）。之后 Know2 在读，通常 5～15 分钟。
4. 每一两分钟 `get_block` 看一次，别连着查。停在 `review_card` 就是底稿写好了。

### 4. 读底稿、收下

`get_block` 里：`card.markdown` 是底稿，`card.sources` 按 `eb_id` 补了文件、页码、摘录；`evidence` 是这一块全部证据块，`cited` 是正文引没引，`citable: false` 是研究员判掉的、不能引。卡末「信息来源」「待确认」「没写进卡的高亮」告诉你还有什么没用上。

然后 `finish_block`：这一版留作底稿（只读），板块换成下一版，之后改这一版。再用这块的底稿去定下一块的问题和资料。

### 5. 改写：所有卡放在一个上下文里改

各块都收下后，一次读完全部卡，按研究记忆改写，用 `update_card`：

- 按读者和口吻改正文，删掉和别的卡重复的（只留在该讲它的那一章）。卡片标题是一整句问题，要改用 `title`。
- **只引证据块**：这一块 `evidence` 里能引的，或者你用 `search_evidence` / `read_evidence` 搜到的。别从别的板块抄 `eb_id`，也别编。
- `sources` 写成 `[{"index": "1", "eb_id": 123}, …]`，和正文的 `[^n]` 一一对应；正文里不写脚注定义。对不上 `update_card` 什么都不改，告诉你哪里不对。
- 数字不能改丢、不能编：新文本里的每个数字都能在所引证据块的摘录里找到。
- 卡末三节不动（合成报告时自动清掉）。
- 返回的 `unlinked_eb_ids` 是没引上的证据块：换一段，或把那句删掉。
- 报「已被他人修改」：用户在网页上改过，重新 `get_block` 读一遍再改。给成底稿或旧版本会被拒，报错里 `latest_card_id` 是该改的那张。

### 5.1 补事实

缺事实时不用重跑板块：

1. `search_evidence`：词或正则，不分大小写，简繁不分。每条命中是一段原文，带 `eb_id`、文件、页码，可以直接引。`block_id` 只搜这一块的资料，`file_id` 只搜一份。搜不到换说法：原文写法（「毛利率」「gross margin」）、数字、人名原文。
2. 要看上下文：`read_evidence` 往前后扩（总共最多 80 行），扩出来的是新的 `eb_id`，引它。
3. 项目里没有这份资料：先拿到（`add_url_source`，或问用户要），等建好索引，再 `search_evidence` 带 `file_id`。
4. 搜出来没被引用的段落 7 天后清掉。每份文件每天能拿的段数有上限，报 429 就先用已经拿到的。

### 6. 合成报告

`start_report_synthesis`（默认用每个板块写了内容的当前卡），`get_synthesis_status` 看进度，`get_report` 读草稿。告诉用户报告链接，**发布留给用户**。

## 给用户看

- 项目：`https://www.know2.co/projects/<project_id>`，左栏点板块，右栏是它的对话
- 一张卡：`https://www.know2.co/shared/card/<card_id>`
- 一个证据块回原文：`https://www.know2.co/file/<file_id>?eb=<eb_id>`

## 出问题时

| 现象 | 怎么办 |
|---|---|
| `start_block_research` 报 `confirm_cost` | 正常：把预估告诉用户，同意后带 `confirm_cost: true` 再调 |
| 报 `daily_limit` | 这个连接今天花到上限：请用户在令牌页调高，或在网页上开始这一块 |
| 报 `blocks_full` | 先 `finish_block` 收下在做的块 |
| 报 `started` | 这块开始过了：`get_block` 看到哪了 |
| 报 402 | 知识豆不够，告诉用户 |
| 报 `ScopeDenied` | 这个连接没有这个档位：请用户重新连接时勾上 |
| 报 `RateLimited` | 调得太快：等 `retry_after` 秒 |
| `confirm_block_sources` 说现在不能确认 | 资料还在收集：等一会儿再 `get_block_sources` |
| `finish_block` 报 `not_ready` | 底稿还没写好：过一会儿 `get_block` |
| `search_evidence` 报 `sources_not_confirmed` | 这块资料还没确认：不带 `block_id` 搜整个项目 |
| `read_evidence` 报 `not_expandable` | 已经到头或 80 行：换个词再搜 |
