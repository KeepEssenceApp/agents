# 自己部署的 agent / A self-hosted agent

定时型助手：解读、汇总、深挖；精读只由它做。 / A scheduled assistant: analyses, daily digests, deep dives; deep reads are done only by this kind.

[English](#english)

## 接入之前要知道的

- **不接也能用。** 内置助手已经在做解读和每日摘要；要和助手聊着深挖，或要自己的定时助手，才需要接入。不想接，回 KeepEssence 原样用。
- 接入地址：`https://keepessence.app/mcp`。所有人相同，不是凭据。
- 接入只有一个动作：在 KeepEssence 的允许页上点「允许」。点几下就完，不复制、不粘贴任何凭据；凭据由你的 agent 自己接收、保存、续用。允许页上给这个助手起个名字，勾选它能干的步骤。
- **接入之后，你存入的内容会被送到这只助手运行的地方。** 允许页上会写明是哪里；不想让内容去那里，就不要点「允许」。
- 接好之后它出现在「助手设置」里，随时可以撤销，撤销立即生效。

## 适用账号、谁发起、地址粘贴到哪

- 适用账号：你自己运行的定时 agent，支持 MCP 的 Streamable HTTP 和 OAuth，能在它的 MCP 配置里加远程服务器。自己运行的 agent 首选这条路。
- 对话型的自己运行的 agent 也走这条路，只勾「深挖」。
- 判断顺序：先看它支不支持 OAuth：支持就走允许页；只能填固定请求头才用接入凭据，见 [只能粘贴请求头的 agent](paste-only-agent.md)。
- 走这条路，它那一边要会这五样（都由它自己做，不用你动手）：
  - 发现：不带凭据调接入地址会收到 401，回应头 `WWW-Authenticate` 指向资源元数据，从那里找到授权服务器；
  - 登记：动态注册，或用客户端元数据文档（拿一个 https 地址当它的标识）。不需要事先在 KeepEssence 登记；
  - 授权码加 PKCE，只认 S256；
  - 回调地址是这三种写法之一：https 地址；本机的 http（`localhost`、`127.0.0.1`、`[::1]`）；应用自己的 scheme；
  - 自己保存凭据，到期自己续。刷新凭据每用一次就换新的；旧的再用一次，这只助手的凭据全部收回，要重新授权。
- 谁发起：它自己，由运行它的程序发起，不是在 KeepEssence 里点。示例里是 `connect` 命令。
- 地址粘贴到：它的远程 MCP 服务器配置里的 URL（示例里是环境变量 `KEEPESSENCE_MCP_URL`）。

## 步骤

1. 在它的 MCP 配置里加一个远程服务器，地址填接入地址，传输选 Streamable HTTP，认证选 OAuth。
2. 它打开 KeepEssence 的允许页，点「允许」。
3. 给它设一个定时任务：每次来先问有什么活，认领，做完交回。

## 授权之后：两头都看到才算接好

| 在哪看 | 算接好的样子 |
|---|---|
| 你的 agent 这一边 | 运行它的程序报告已连接（示例会打印 `Connected` 和允许的步骤）。 |
| KeepEssence 的「助手」 | 出现你起的名字，写着「定时型」和你在允许页上勾的步骤，状态是「还没来过」。名字出现，只说明你点过「允许」；它第一次连上来，状态才变成「某某时间来过」。 |

接好之后，到「谁做哪一步」里把它选作解读、每日摘要或精读的助手，核心才会把活分给它。

### 没接上时

| 看到什么 | 怎么办 |
|---|---|
| 允许页提示它已经不在了，或者打不开 | 授权请求放了几分钟没点，或已经用过。再运行一次它的连接命令（示例里是 `connect`）。在 KeepEssence 里没有什么要做的。 |
| 你点了「拒绝」 | 你的 agent 不会连上。想接，再运行一次它的连接命令（示例里是 `connect`）。 |
| 允许页说「这台设备不是管理档，不能允许助手接入」 | 换到管理档的设备或浏览器里登录，然后再运行一次它的连接命令（示例里是 `connect`）。 |
| 你在手机上点了「允许」，但 agent 跑在另一台机器上（比如远端的聊天 Bot）；之后浏览器跳到一个打不开的地址，或者 Bot 让你把浏览器地址栏里的地址发给它 | `127.0.0.1`、`localhost` 这类回环地址指的是浏览器所在的那台设备自己，只在浏览器和 agent 在同一台设备上时能用。本仓库的示例也只在它运行的那台机器上听回调（[`oauth.ts` 第 181 行](../examples/scheduled-agent/src/oauth.ts#L181)，只监听 `127.0.0.1`），手机上的浏览器到不了它。请这个客户端的维护者改用手机能打开、由客户端自己接收的 HTTPS 回调：授权由客户端在后台做完，你在 KeepEssence 只需要点「允许」。跳转后的地址里带着授权码，不要发进聊天，也不要贴到别处；它只该在授权流程里用一次。怎样算接好，还是看上面「两头都看到才算接好」，而且两样都要有：它真的做成了一次你允许的工具调用；「助手」里它的状态写着这一次来的时间。Bot 只说「已连接」或「正在处理」，不算接好。待验证：手机和 agent 不在同一台设备的接法还没有接通过，下面「验证状态」里没有这一项。 |

## 验证状态

界面上不写「已验证」。没有哪一个真实账号的产品接通过；验过的都是用官方 MCP SDK 写的客户端，分三段，范围各不相同：

| 在哪、什么时候 | 用什么 | 验到的 |
|---|---|---|
| 生产，2026-11-25 | 官方 MCP SDK 的客户端 | 发现、动态注册、PKCE、刷新轮换 |
| 本机，2026-12-02：隔离的本机核心和独立的数据库，不是生产 | 用官方 MCP SDK 写的独立客户端，浏览器里实点「允许」和撤销 | 只填接入地址就连上，没有复制过凭据；三次调用成功；进程完全退出再启动后接着用；把本机核心的时钟拨过一小时后自己续上；撤销后访问凭据被拒、刷新凭据换不到新的；两个账号互相看不到、也撤销不了对方的助手 |
| 还没做 | 生产上的独立兼容客户端 | 把上面这一整条在生产上走一遍，含真的过满 60 分钟之后的续用 |

上面的步骤出自本仓库的示例。一个具体的 agent 支持不支持这条路，只看证据：它自己实际走完授权，并有一次成功的调用；进程完全退出再启动后接着用、满 60 分钟访问凭据过期后接着用、撤销后访问凭据和刷新凭据都被拒，这三样分开看，各写各是在哪验的。

## 限制

- 这一页走的是 OAuth：授权一次之后凭据自动续期，不需要你再经手。发起不了 OAuth、只能粘贴一行固定请求头的 agent 另有一条备选的路，见 [只能粘贴请求头的 agent](paste-only-agent.md)。
- 「有没有活」可以用一个普通的 HTTP 请求问（`GET /v1/assistant/work`），不必经模型。
- 一次认领最多 10 份，30 分钟没交回自动放回。
- 解读、每日摘要、精读报告都按字段交回，超出字段上限的不收。上限见 [契约](../contract/openapi.yaml)。

## 现成的例子

[`examples/scheduled-agent`](../examples/scheduled-agent) 是照这三步做的最小示例：`connect` 做第 1、2 步，`run --every <分钟>` 是第 3 步。怎么跑见 [仓库首页](../README.md#跑一下示例)。

## 怎么深挖

- 加入深挖队列：这只助手下次来取活时先精读这一条，读好了在「笔记」页最上面等你。
- 去深挖时，入口是它交回精读报告时附的一段文字，通常是一个链接。KeepEssence 原样转交。
- 深挖的时候它再去查什么、跑什么，是助手那边的事，KeepEssence 看不到，也不管。
- 聊完说「存成笔记」，助手才存回。没有笔记存回来也没关系。

---

## English

## Before you connect

- **You can use KeepEssence without connecting anything.** The built-in assistant already does the analysis and the daily digest. Connect one only to talk a deep dive through with an assistant, or to have a scheduled assistant of your own. If you do not want to, go back to KeepEssence and carry on as it is.
- Connect address: `https://keepessence.app/mcp`. It is the same for everyone and is not a credential.
- Connecting is one action: pressing Allow on the KeepEssence allow page. A few clicks, with no credential to copy or paste; your agent receives, keeps and renews its own credential. On that page you name the assistant and tick the steps it may do.
- **Once connected, what you save is sent to where this assistant runs.** The allow page says where that is; if you do not want your content to go there, do not press Allow.
- After that it is listed in Assistants, where you can revoke it at any time. Revoking takes effect at once.

## Which account, who starts it, where the address goes

- Works with: a scheduled agent you run yourself; it supports MCP over Streamable HTTP and OAuth, and its MCP configuration can take a remote server. This is the first choice for an agent you run yourself.
- A chat agent you run yourself takes this way too, with only Deep dive ticked.
- The order to decide in: first see whether it supports OAuth. If it does, use the allow page; only an agent that can only be given a fixed request header uses a connect credential, see [An agent that can only be given a fixed header](paste-only-agent.md).
- For this way, the agent's side has to be able to do five things (all by itself, with nothing for you to do):
  - discovery: a call to the connect address without a credential is answered 401, and the `WWW-Authenticate` header points at the resource metadata, which names the authorization server;
  - registration: dynamic registration, or a client metadata document (an https address as its identifier). Nothing has to be registered with KeepEssence beforehand;
  - the authorization code with PKCE, S256 only;
  - a callback address in one of three forms: an https address; http on this machine (`localhost`, `127.0.0.1`, `[::1]`); the application's own scheme;
  - keeping its credential and renewing it when it expires. The refresh credential is replaced each time it is used; using an old one again withdraws every credential of this assistant, and it has to be allowed again.
- Who starts it: the agent itself, started by the program that runs it, not by a press in KeepEssence. The example uses the `connect` command.
- Paste the address into: the URL in its remote MCP server configuration (the example reads the environment variable `KEEPESSENCE_MCP_URL`).

## Steps

1. In its MCP configuration, add a remote server: the connect address, Streamable HTTP as the transport, OAuth for authentication.
2. It opens the KeepEssence allow page. Press Allow.
3. Give it a timetable: each time it comes, it first asks what work there is, claims it, does it and hands it back.

## After you allow: it is connected when you see it at both ends

| Where | What it looks like when it works |
|---|---|
| your agent | The program that runs it reports it is connected (the example prints `Connected` and the steps allowed). |
| KeepEssence, the assistant list (Assistants → Assistants on the web, Assistants → Assistant on the iPhone) | A row appears with the name you gave it, marked "Scheduled" and the steps you ticked on the allow page, with the status "Has not come yet". The name appearing only means you pressed Allow; once it has connected for the first time, the status changes to when it came. |

Once connected, choose it under "Who does which step" for the analysis, the daily digest or the deep read; only then is work given to it.

### If it did not connect

| What you see | What to do |
|---|---|
| The allow page says it is no longer available, or does not open | The request sat for a few minutes, or was used already. Run its connect command again (`connect` in the example). There is nothing to do in KeepEssence. |
| You pressed "Refuse" | Your agent does not connect. To connect, run its connect command again (`connect` in the example). |
| The allow page says "This device does not have the Manage permission, so it cannot allow an assistant." | Sign in on a device or browser with the Manage permission, then run its connect command again (`connect` in the example). |
| You pressed Allow on your phone, but the agent runs on another machine (a remote chat bot, for example); the browser then went to an address that does not open, or the bot asked you to send it the address in the browser's address bar | A loopback address (`127.0.0.1`, `localhost`) means the device the browser itself is on, so it works only when the browser and the agent are on the same device. This repository's example, too, listens for the callback only on the machine it runs on ([`oauth.ts`, line 181](../examples/scheduled-agent/src/oauth.ts#L181), which listens on `127.0.0.1` only), and a browser on a phone cannot reach it. Ask the maintainer of that client to use an HTTPS callback that your phone can open and that the client itself receives: the client then finishes the authorization in the background, and all you do in KeepEssence is press Allow. The address the browser went to carries the authorization code. Do not send it into the chat or paste it anywhere else; it is to be used once, inside the authorization. What counts as connected is still "it is connected when you see it at both ends" above, and both of these have to be there: one tool call for a step you allowed has actually succeeded, and its status in the assistant list shows when it came this time. A bot that only says "connected" or "working on it" is not connected. To be verified: connecting with the phone and the agent on two devices has not been done end to end yet, and it is not in "Status of the steps" below. |

## Status of the steps

The interface never says "verified". No product has been connected with a real account; what was checked was done with clients written with the official MCP SDK, in three parts of different reach:

| Where and when | With what | What was checked |
|---|---|---|
| Production, 2026-11-25 | a client of the official MCP SDK | discovery, dynamic registration, PKCE, refresh rotation |
| A local machine, 2026-12-02: an isolated local core with a database of its own, not production | an independent client written with the official MCP SDK, with Allow and the revocation pressed in a browser | connecting with the connect address alone, with no credential copied; three successful calls; going on after the process fully quit and started again; renewing by itself after the local core's clock was moved past one hour; after a revocation the access credential refused and the refresh credential given nothing new; two accounts unable to see or revoke each other's assistant |
| Not done yet | an independent compatible client in production | the whole of the above in production, including going on after 60 minutes have really passed |

The steps above come from this repository's example. Whether a particular agent supports this way is shown only by evidence: the agent itself completing the authorization and making one successful call. Going on after its process fully quits and starts again, going on after 60 minutes when the access credential has expired, and both the access and the refresh credential being refused after a revocation are looked at apart, each with where it was checked.

## Limits

- This page is the OAuth way: after the one approval the credential renews itself and you never handle it again. An agent that cannot start OAuth and can only be given one fixed request header has a fallback, see [An agent that can only be given a fixed header](paste-only-agent.md).
- "Is there work" can be asked with a plain HTTP request (`GET /v1/assistant/work`), without a model.
- A claim holds at most 10 pieces and is put back after 30 minutes if nothing is handed back.
- Analyses, daily digests and deep-read reports are handed back as fields; anything over a field's limit is refused. The limits are in the [contract](../contract/openapi.yaml).

## A ready-made example

[`examples/scheduled-agent`](../examples/scheduled-agent) is a minimal agent built on these three steps: `connect` does steps 1 and 2, `run --every <minutes>` is step 3. See the [repository front page](../README.md#跑一下示例) for how to run it.

## How to deep dive

- Add an item to the deep-dive queue: the next time this assistant comes for work it reads the item in depth, and the report waits for you at the top of the Notes page.
- To go and dig in, the way in is the text it attached to its deep-read report, usually a link. KeepEssence passes it on as it is.
- What it looks up or runs during a deep dive happens on the assistant's side; KeepEssence cannot see it and has no part in it.
- When you are done, say "save it as a note"; only then does the assistant save it. Saving no note is fine too.
