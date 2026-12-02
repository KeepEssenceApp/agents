# connectors：各家产品怎么接

每个产品一页，中文在前，英文在后。内容出自 spec 的 [接入一个助手](https://github.com/KeepEssenceApp/spec/blob/main/product/connect.md)；那一页改了，这里跟着改。
One page per product, Chinese first, English after. Taken from the spec's connect page; when that page changes, these follow.

接入地址 / Connect address：`https://keepessence.app/mcp`

| 产品 | 类 | 能做 | 步骤 |
|---|---|---|---|
| [Claude](claude.md) | 对话型 | 深挖 | 有 |
| [ChatGPT](chatgpt.md) | 对话型 | 深挖 | 有 |
| [Gemini](gemini.md) | 对话型 | 深挖 | 有 |
| [自己部署的 agent](self-hosted-agent.md) | 定时型；对话型也走这一页，只勾深挖 | 解读、汇总、深挖 | 有 |
| [只能粘贴请求头的 agent](paste-only-agent.md)（备选，用接入凭据） | 对话型或定时型 | 按勾的步骤 | 有，待验证：还没有上线 |
| [Muse](muse.md) | 定时型 | 解读、汇总、深挖 | 待验证 |

首推 Claude：各套餐都能接，免费套餐也行。ChatGPT 个人套餐只能读，Gemini 限美国、18 岁以上、英文。这是适用面，不是验证结果：没有一家用真实账号接通过，所以任何一页和界面上都不写「已验证」，每页末尾的「验证状态」写明依据和现状。不接也能用：内置助手已经在做解读和每日摘要。
Claude first: every plan can connect, the free plan too; ChatGPT personal plans can only read, Gemini is limited to the United States, age 18 or over, English. That is where each one applies, not a verification result: none has been connected with a real account, so no page and no screen says "verified", and the "status" section at the end of each page says what it rests on. Nothing has to be connected: the built-in assistant already does the analysis and the daily digest.

## 两条路

缺省的路，也是首选的路：把接入地址填进产品或 agent 那边，它自己发起 OAuth，你在 KeepEssence 的允许页上点「允许」，凭据由它自己接收、保存、续用。点几下就完，不复制、不粘贴任何凭据。上表里除了「只能粘贴请求头的 agent」那一行，每一行都走这条路。自己部署的 agent 不论定时型还是对话型都走它；对话型的在允许页只勾「深挖」。
The default way, and the first choice: the connect address goes into the product or the agent, it starts OAuth itself, you press Allow on the KeepEssence allow page, and it receives, keeps and renews its own credential. A few clicks, with no credential to copy or paste. Every row above takes this way except the row "只能粘贴请求头的 agent" (an agent that can only be given a fixed header). An agent you run yourself takes it whether it is scheduled or chat; a chat one ticks only Deep dive on the allow page.

备选的路：自己运行的 agent 发起不了 OAuth、只能粘贴一行固定请求头时，在 KeepEssence 里创建一条接入凭据，复制一次，粘贴进去。能走缺省的路就不用它。
The fallback: when an agent you run yourself cannot start OAuth and can only be given one fixed request header, create a connect credential in KeepEssence, copy it once and paste it in. Do not use it where the default way works.

一个产品或 agent 支持哪条路，只看证据：它自己实际走完了授权（备选的路是带着接入凭据），并且有一次成功的调用。没有这个证据的写「待验证」。
Which way a product or an agent supports is shown only by evidence: it completing the authorization itself (for the fallback, holding a connect credential) and making one successful call. Without that, the page says "to be verified".

## 写这些页的规矩

- 只写查实过的步骤。没查实的产品写「待验证」，不编步骤（规则 D13）。
- 每一页都写明：内容会被送到这只助手运行的地方（规则 D10）。
- 任何一页、任何一个例子里都没有真的凭据。要用到凭据的例子从环境变量读，命令只打印状态码。
- 每一页都写明：适用账号、谁发起连接、地址粘贴到哪一栏；授权之后两头（产品那边、KeepEssence 的「助手」）怎样算接好；没接上时（请求失效、点了「拒绝」、不是管理档）从哪里重新发起。
- 不按品牌给助手开特例：对话型只能深挖，定时型可以解读、汇总、深挖（规则 D11）。
- 新增一个产品：先在 spec 的 `connect.md` 里补上查实过的步骤，再在这里加一页。
