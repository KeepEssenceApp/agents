# 只能粘贴请求头的 agent：用接入凭据 / An agent that can only be given a fixed header: the connect credential

备选的路，对话型或定时型都可以。 / The fallback way, for a chat or a scheduled assistant.

[English](#english)

## 先看它能不能走允许页

- 判断顺序：先看它支不支持 OAuth。支持就走允许页，见 [自己部署的 agent](self-hosted-agent.md)：点几下就接好，不用复制粘贴，凭据由它自己接收、保存、续用。
- 只有它发起不了 OAuth、只能填一个地址加一行固定的请求头时，才用这一页。
- Claude、ChatGPT、Gemini 不用这条路。

## 接入之前要知道的

- **不接也能用。** 内置助手已经在做解读和每日摘要；要和助手聊着深挖，或要自己的定时助手，才需要接入。
- 接入地址：`https://keepessence.app/mcp`。所有人相同，不是凭据。
- 接入凭据是凭据。它只在创建的那一刻显示一次，可以复制；离开那一页就再也看不到，KeepEssence 也查不回来。
- **拿着这条接入凭据的程序，能按你勾的步骤读你的内容、交回结果。内容会被送到它运行的地方；KeepEssence 不知道那是哪里。**
- 它没有期限，不用续。创建之后这只助手出现在「助手设置」里，随时可以撤销，撤销立即生效：同一条接入凭据的下一次调用被拒绝。

## 适用、谁发起、粘贴到哪

- 适用：你自己运行的 agent，支持 MCP 的 Streamable HTTP，发起不了 OAuth，但能在配置里给远程服务器加请求头。
- 谁发起：你，在 KeepEssence 网页的「助手设置 → 接入一个助手」里选「自己部署的 agent（只能粘贴请求头）」。要用管理档的设备。这一版 iPhone 上没有这个选项。
- 粘贴到：接入地址填进它的远程 MCP 服务器配置里的 URL；请求头加一行 `Authorization: Bearer `，后面接这条接入凭据。

## 步骤

1. 起名字，选对话型或定时型，勾它能干的步骤。步骤和规矩与允许页相同：对话型只有「深挖」，至少勾一步，名字不能和已有的助手重复。
2. 点「创建接入凭据」。页面显示这条接入凭据和「复制」，下面是接入地址和要粘贴的那一行请求头，各有「复制」。
3. 复制，放进你的 agent 的配置里。离开这一页就看不到它了。

## 每一步让它能做什么

没有只读的步骤：每一步都带一样改动。

| 步骤 | 能读到 | 能改动 |
|---|---|---|
| 解读 | 等着解读的条目和它们的内容、你的规则；能在每日摘要和笔记里按文字查找 | 认领活，交回解读 |
| 每日摘要 | 当天的解读、你的规则；能在每日摘要和笔记里按文字查找 | 认领活，交回每日摘要 |
| 精读 | 深挖队列里的条目和它们的内容、你的规则；能在每日摘要和笔记里按文字查找 | 认领活，交回精读报告 |
| 深挖 | 值得深挖的条目的列表、其中一条的内容 | 记下你和它开始深挖了哪一条；把笔记存回来 |

## 放进配置的时候

- 请求头是一行：名字 `Authorization`，值是 `Bearer`、一个空格、再接这条接入凭据。
- 别把接入凭据写进会提交的文件、命令行、日志、截图或聊天。让你的 agent 从环境变量，或只有你能读的文件（权限 0600）里读它。下面的例子把它放在当前 shell 的一个普通变量 `ke_cred` 里，不导出，用完就清掉；例子里没有任何真的凭据。
- 响应状态可以先用一个普通的请求看一下，不必经模型。在 bash 或 zsh 里分两步做。

  如果这个 shell 开着命令跟踪（`set -x`，也叫 `xtrace`），先运行 `set +x` 关掉它，再做下面两步。不关的话，下面第二段里带接入凭据的请求头会显示在屏幕上，或写进跟踪日志。拿不准有没有开着，也先运行一次 `set +x`：没开着的时候它什么也不做。

  先单独运行这一行。它什么也不显示，在等你粘贴：粘贴接入凭据，回车。粘贴的内容不回显，也不进命令历史。

  ```
  IFS= read -rs ke_cred
  ```

  再运行这几行：

  ```
  printf 'Authorization: Bearer %s\n' "$ke_cred" |
    curl -sS -o /dev/null -w '%{http_code}\n' https://keepessence.app/mcp \
      -H @- -H 'Content-Type: application/json' \
      -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"check","version":"1"}}}'
  unset ke_cred
  ```

  打印 `200`，只说明这一次请求的响应状态是 200，还不算接通：接通要看到你的 agent 带着接入凭据、在你勾的步骤之内的一次工具调用成功返回，见下面「创建之后：两头都看到才算接好」。打印 `401`，是这只助手已经撤销，或粘贴时少了字。这几行只打印状态码。

  命令跟踪关着的时候，接入凭据不回显，不进命令历史，也不进命令行参数和环境：它只在当前 shell 的这一个变量里，没有导出；请求头由 shell 自带的 `printf` 写好，从标准输入交给 curl（`-H @-`）；最后一行把变量清掉。`-H @-` 要 curl 7.55.0 或更新的版本，`curl --version` 能看到你的版本。

  第一行要单独运行；接入凭据只在它等着的时候粘贴。别把两段一起粘贴，也别在第一行运行之前粘贴：那样接入凭据可能被当成一条命令，或被别的命令读走，显示在屏幕上，甚至留在命令历史里。
- 给写 agent 的人：工具调用超出它的步骤时，HTTP 状态仍是 200，结果里 `isError` 是 `true`（`_meta.status` 是 403）；看成不成功要看 `isError`，不能只看状态码。撤销之后才是 HTTP 401。

## 创建之后：两头都看到才算接好

| 在哪看 | 算接好的样子 |
|---|---|
| 你的 agent 这一边 | 它带着接入凭据的一次调用成功。最直接的检查：让它列出值得深挖的条目（要勾了「深挖」）；返回空列表也算成功。 |
| KeepEssence 的「助手」 | 创建之后马上出现你起的名字，带「接入凭据」的标记，写着对话型或定时型和它能干的步骤，状态是「还没来过」。它第一次带着接入凭据连上来，状态才变成「某某时间来过」。列表和别的任何页面都不显示接入凭据本身。 |

定时型的接好之后，到「谁做哪一步」里把它选作解读、每日摘要或精读的助手，核心才会把活分给它。

### 没接上时

| 看到什么 | 怎么办 |
|---|---|
| 你的 agent 被拒绝（它那边是 401） | 这只助手已经撤销，或粘贴时少了字。接入凭据查不回来：在 KeepEssence 里撤销这只助手，新建一条，重新粘贴。 |
| 创建时说已经有一只助手叫这个名字 | 换个名字，或先撤销原来那只。 |
| 「助手设置」里没有「接入一个助手」 | 这台设备不是管理档。换到管理档的设备或浏览器里登录。 |

## 规矩

- 一条接入凭据对应一只助手。不能原地更换，也不能给已有的助手补发：丢了、可能被别人看到了，都是撤销后新建。
- 改名、改步骤和别的助手一样，在「助手」列表里改，接入凭据不变。
- 一个账号一天最多创建 10 条（按 UTC 的一天算）。

## 验证状态

待验证：这条路还没有上线。核心这一头只在本机的自动测试里验过（创建、只显示一次、撤销后 401、账号隔离）；没有用真实账号、也没有用任何一个具体的 agent 接通过。某一个 agent 支持不支持这条路，要它自己带着接入凭据调通一次才算。界面上不写「已验证」。

## 限制

- 这一版不做：在 iPhone 上创建、原地更换、给接入凭据选期限。
- 「有没有活」可以用一个普通的 HTTP 请求问（`GET /v1/assistant/work`），不必经模型。
- 一次认领最多 10 份，30 分钟没交回自动放回。

---

## English

## First see whether it can use the allow page

- The order to decide in: first see whether it supports OAuth. If it does, use the allow page, see [A self-hosted agent](self-hosted-agent.md): a few clicks, nothing to copy or paste, and the agent receives, keeps and renews its own credential.
- Use this page only when it cannot start OAuth and can only be given an address and one fixed request header.
- Claude, ChatGPT and Gemini do not use this way.

## Before you connect

- **You can use KeepEssence without connecting anything.** The built-in assistant already does the analysis and the daily digest. Connect one only to talk a deep dive through with an assistant, or to have a scheduled assistant of your own.
- Connect address: `https://keepessence.app/mcp`. It is the same for everyone and is not a credential.
- A connect credential is a credential. It is shown only once, at the moment it is created, and can be copied; once you leave that page it cannot be seen again, and KeepEssence cannot look it up.
- **Whatever program holds this connect credential can read your content and hand results back, within the steps you tick. Your content is sent to wherever it runs; KeepEssence does not know where that is.**
- It has no expiry and needs no renewing. Once created, the assistant is listed in Assistants, where you can revoke it at any time. Revoking takes effect at once: the next call with the same connect credential is refused.

## What it works with, who starts it, where things go

- Works with: an agent you run yourself that supports MCP over Streamable HTTP, cannot start OAuth, and can be given a request header for a remote server in its configuration.
- Who starts it: you, in KeepEssence on the web, under Assistants → Connect an assistant, by choosing "An agent you run yourself (fixed header only)". It takes a device with the Manage permission. In this version the iPhone does not have this choice.
- Where things go: the connect address goes in the URL of its remote MCP server configuration; add one request header, `Authorization: Bearer ` followed by this connect credential.

## Steps

1. Give it a name, choose Chat or Scheduled, and tick the steps it may do. The steps and their rules are those of the allow page: a chat assistant can only deep dive, at least one step is ticked, and the name is not one another assistant already has.
2. Press "Create a connect credential". The page shows the connect credential with Copy, and under it the connect address and the request header line to paste, each with Copy.
3. Copy it and put it in your agent's configuration. Once you leave the page it cannot be seen again.

## What each step lets it do

There is no step that only reads: every step comes with a change.

| Step | Reads | Changes |
|---|---|---|
| Analysis | the items waiting for an analysis with their content, and your rules; it can look up text in daily digests and notes | claims work and hands in analyses |
| Daily digest | the day's analyses and your rules; it can look up text in daily digests and notes | claims work and hands in the daily digest |
| Deep read | the items in the deep-dive queue with their content, and your rules; it can look up text in daily digests and notes | claims work and hands in deep reads |
| Deep dive | the list of items worth a deep dive, and the content of one of them | records which item you started a deep dive on with it; saves notes back |

## When you put it in the configuration

- The request header is one line: the name `Authorization`, the value `Bearer`, one space, then this connect credential.
- Do not write the connect credential into a file that gets committed, a command line, a log, a screenshot or a chat. Have your agent read it from an environment variable, or from a file only you can read (mode 0600). The example below keeps it in one plain variable of the current shell, `ke_cred`, which is not exported and is cleared at the end; no example here holds a real credential.
- The response status can be checked first with one plain request, without a model. Do it in bash or zsh, in two steps.

  If command tracing is on in this shell (`set -x`, also called `xtrace`), run `set +x` to turn it off before the two steps below. If it stays on, the request header with the connect credential in it, from the second block below, is shown on the screen or written to the trace log. If you are not sure whether it is on, run `set +x` anyway: it does nothing when tracing is off.

  First run this line on its own. It shows nothing and waits for you: paste the connect credential, then press Enter. What you paste is not echoed and is not kept in the shell history.

  ```
  IFS= read -rs ke_cred
  ```

  Then run these lines:

  ```
  printf 'Authorization: Bearer %s\n' "$ke_cred" |
    curl -sS -o /dev/null -w '%{http_code}\n' https://keepessence.app/mcp \
      -H @- -H 'Content-Type: application/json' \
      -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"check","version":"1"}}}'
  unset ke_cred
  ```

  `200` tells you only that the response status of this one request is 200. It does not yet mean the agent is connected: for that you need to see one tool call within the steps you ticked, made by your agent with the connect credential, come back successfully; see "After creating it: it is connected when you see it at both ends" below. `401` means the assistant was revoked, or part of the credential was lost in pasting. These lines print the status only.

  With command tracing off, the connect credential is not echoed, is not kept in the shell history, and does not appear in command line arguments or in the environment: it stays in that one variable of the current shell, which is not exported; the shell's own `printf` writes the header line and hands it to curl on standard input (`-H @-`); the last line clears the variable. `-H @-` needs curl 7.55.0 or later; `curl --version` shows yours.

  Run the first line on its own, and paste the connect credential only while it is waiting. Do not paste the two blocks together, and do not paste the connect credential before the first line is running: it may then be taken as a command, or read by another command, and be shown on the screen or even kept in the shell history.
- For whoever writes the agent: a tool call outside its steps still has the HTTP status 200, with `isError` set to `true` in the result (`_meta.status` is 403); read `isError` to tell whether a call worked, not the status alone. Only after a revocation is the HTTP status 401.

## After creating it: it is connected when you see it at both ends

| Where | What it looks like when it works |
|---|---|
| your agent | One call it makes with the connect credential succeeds. The most direct check: have it list the items worth a deep dive (it needs the Deep dive step); an empty list counts as success. |
| KeepEssence, the assistant list | Right after creating it, a row appears with the name you gave it, marked "Connect credential", with Chat or Scheduled and the steps it may do, and its status reads "has not come yet". Once it first connects with the connect credential, the status changes to when it came. Neither the list nor any other page shows the connect credential itself. |

For a scheduled one, choose it under "Who does which step" for the analysis, the daily digest or the deep read; only then is work given to it.

### If it did not connect

| What you see | What to do |
|---|---|
| Your agent is refused (it sees 401) | The assistant was revoked, or part of the credential was lost in pasting. A connect credential cannot be looked up: revoke the assistant in KeepEssence, create a new one, and paste again. |
| Creating it says another assistant already has this name | Use another name, or revoke the other one first. |
| Assistants has no "Connect an assistant" | This device does not have the Manage permission. Sign in on a device or browser that has it. |

## Rules

- One connect credential belongs to one assistant. It cannot be replaced in place or issued again for an existing assistant: if it is lost, or someone else may have seen it, revoke the assistant and create a new one.
- Renaming it and changing its steps work as for any other assistant, in the assistant list; the connect credential stays the same.
- One account creates at most 10 in a day (a UTC day).

## Status of the steps

To be verified: this way is not live yet. The core's side was checked only in automated tests on a local machine (creating, shown once, 401 after revoking, accounts kept apart); it has not been connected with a real account or with any particular agent. Whether a given agent supports this way is shown only by that agent making one successful call with a connect credential. The interface never says "verified".

## Limits

- Not in this version: creating one on the iPhone, replacing one in place, choosing an expiry for it.
- "Is there work" can be asked with a plain HTTP request (`GET /v1/assistant/work`), without a model.
- A claim holds at most 10 pieces and is put back after 30 minutes if nothing is handed back.
