# Claude

对话型助手：只做深挖。首推：各套餐都能接，免费套餐也行。 / A chat assistant: deep dives only. Suggested first: every plan can connect, the free plan too.

[English](#english)

## 接入之前要知道的

- **不接也能用。** 内置助手已经在做解读和每日摘要；要和助手聊着深挖，或要自己的定时助手，才需要接入。不想接，回 KeepEssence 原样用。
- 接入地址：`https://keepessence.app/mcp`。所有人相同，不是凭据。
- 接入只有一个动作：在 KeepEssence 的允许页上点「允许」。允许页上给这个助手起个名字，勾选它能干的步骤。
- **接入之后，你存入的内容会被送到这只助手运行的地方。** 允许页上会写明是哪里；不想让内容去那里，就不要点「允许」。
- 接好之后它出现在「助手设置」里，随时可以撤销，撤销立即生效。

## 适用账号、谁发起、地址粘贴到哪

- 适用账号：Claude 的个人账号，免费、Pro、Max 都行。团队版、企业版先要组织的 Owner 添加，成员再各自连接。
- 谁发起：你，在电脑上的 Claude 里。Claude 把浏览器转到 KeepEssence 的允许页。
- 地址粘贴到：「Add custom connector」里填服务器地址的那一栏（Claude 官方称它 remote MCP server URL）。名字那一栏填 KeepEssence。

## 步骤

1. 在电脑上打开 Claude，进 Customize → Connectors，点 + Add → Add custom connector。
2. 名字填 KeepEssence，服务器地址那一栏粘贴接入地址，点 Continue。
3. 看它检测出的认证选项：Authentication 选 Sign in now；OAuth client 保持它给的选项，不用填 Client ID；Request headers 留空（KeepEssence 没有固定凭据这条路）。按页面往下点 Continue，最后点 Add。
4. 添加后如果连接器旁显示 Connect，点它。浏览器打开 KeepEssence 的允许页。
5. 在允许页登录（要用管理档），核对想接入的名字和内容会被送到哪里，起名字，点「允许」。允许页上只有「深挖」这一步可选。

团队版、企业版：由组织的 Owner 在 Organization settings → Connectors 点 Add → Custom → Web 添加，名字和地址同上；成员再到 Customize → Connectors 找到它，点 Connect。

在对话里用它：输入框左下角的「+」→ Connectors，打开 KeepEssence 的开关。

## 授权之后：两头都看到才算接好

| 在哪看 | 算接好的样子 |
|---|---|
| Claude 这一边 | Customize → Connectors 里有 KeepEssence。新开一个对话，打开它，说「列出 KeepEssence 里最近值得深挖的条目」。如果产品显示 KeepEssence 已成功返回候选列表，这次调用就成功了。返回空列表也算成功。只看到助手的文字答复时，这次调用仍未确认。有几条，看深挖队列、最近一份每日摘要里值得深挖的，和已解读、还没进每日摘要的条目。 |
| KeepEssence 的「助手」 | 出现你起的名字，写着「对话型」和「深挖」，状态是「还没来过」。名字出现，只说明你点过「允许」；Claude 第一次连上来，状态才变成「某某时间来过」，这只说明它连上过，不说明某一次调用成功。 |

接好之后，要让「深挖」缺省找它：在「谁做哪一步」里把「缺省深挖助手」选成它。不选也行，点「深挖」时可以现选。

### 没接上时

| 看到什么 | 怎么办 |
|---|---|
| 允许页提示它已经不在了，或者打不开 | 授权请求放了几分钟没点，或已经用过。回到 Claude 重新发起：在 Customize → Connectors 里点 KeepEssence 的 Connect；找不到 Connect，就先 Remove，再从第 1 步添加一遍。在 KeepEssence 里没有什么要做的。 |
| 你点了「拒绝」 | Claude 不会连上。想接，回 Claude 重新发起。 |
| 允许页说「这台设备不是管理档，不能允许助手接入」 | 换到管理档的设备或浏览器里登录，再回 Claude 重新发起。 |

## 限制

- 各套餐都能接；免费套餐只能有一个自定义连接器。
- Claude 第一次存回笔记时会问你是否允许。
- 允许页上只有「深挖」这一步可选。

## 验证状态

步骤出自 Claude 官方的[个人版指南](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)（2026-11-29 读过）。没有用真实的 Claude 账号接通过：QA 只在隔离环境用模拟客户端验过 KeepEssence 一侧的允许页、回调和列表。官方指南没有写个人版添加之后连接器显示什么，所以第 4 步写成「如果显示 Connect」。

## 怎么深挖

- 从助手那边：对它说「深入今天每日摘要里讲某某的那条」。它从 KeepEssence 取到那一条，开始聊。
- 从 KeepEssence 这边：在一份解读或每日摘要的一条上点「深挖」，选现在去深挖，再选用谁。能自动打开的，KeepEssence 打开那个助手并填好开场话；不能的，复制开场话过去发出。
- 对话型助手做不了精读。加入深挖队列的条目由定时型助手精读。
- 深挖的时候可以让助手再去查，或者做它那边预先配好的事。那是助手那边的事，KeepEssence 看不到，也不管。
- 聊完说「存成笔记」，助手才存回。助手不能存的，回 KeepEssence 点「把结果贴回来」。没有笔记存回来也没关系。

---

## English

## Before you connect

- **You can use KeepEssence without connecting anything.** The built-in assistant already does the analysis and the daily digest. Connect one only to talk a deep dive through with an assistant, or to have a scheduled assistant of your own. If you do not want to, go back to KeepEssence and carry on as it is.
- Connect address: `https://keepessence.app/mcp`. It is the same for everyone and is not a credential.
- Connecting is one action: pressing Allow on the KeepEssence allow page. On that page you name the assistant and tick the steps it may do.
- **Once connected, what you save is sent to where this assistant runs.** The allow page says where that is; if you do not want your content to go there, do not press Allow.
- After that it is listed in Assistants, where you can revoke it at any time. Revoking takes effect at once.

## Which account, who starts it, where the address goes

- Works with: a personal Claude account; Free, Pro and Max all work. On Team and Enterprise an Owner adds it first, then each member connects.
- Who starts it: you, in Claude on a computer. Claude sends the browser to the KeepEssence allow page.
- Paste the address into: the box under Add custom connector where the server address goes (Claude calls it the remote MCP server URL). The name box takes KeepEssence.

## Steps

1. On a computer, open Claude, go to Customize → Connectors, and choose + Add → Add custom connector.
2. Enter KeepEssence as the name, paste the connect address into the server address box, and press Continue.
3. Look at the authentication it detected: under Authentication choose Sign in now; leave OAuth client on the option it offers, with no Client ID; leave Request headers empty (KeepEssence has no fixed credential). Press Continue as the page goes on, and finally Add.
4. If the connector shows Connect after it is added, press it. The browser opens the KeepEssence allow page.
5. On the allow page sign in (with a Manage device), check who wants to connect and where your content goes, give it a name, and press Allow. On the allow page, deep dive is the only step on offer.

Team and Enterprise: an Owner adds it under Organization settings → Connectors with Add → Custom → Web, same name and address; each member then finds it under Customize → Connectors and presses Connect.

To use it in a conversation: press + at the lower left of the box, then Connectors, and turn KeepEssence on.

## After you allow: it is connected when you see it at both ends

| Where | What it looks like when it works |
|---|---|
| Claude | KeepEssence is listed under Customize → Connectors. Start a new conversation, turn it on, and say "List the items worth a deep dive in KeepEssence." If the product shows that KeepEssence returned a candidate list successfully, the call worked. An empty list counts. If all you see is the assistant's reply, the call is still unconfirmed. How many items there are depends on the deep-dive queue, what is worth a deep dive in the latest daily digest, and analysed items that are not in a daily digest yet. |
| KeepEssence, the assistant list (Assistants → Assistants on the web, Assistants → Assistant on the iPhone) | A row appears with the name you gave it, marked "Chat" and "Deep dive", with the status "Has not come yet". The name appearing only means you pressed Allow; once Claude has connected for the first time, the status changes to when it came, which only says it connected, not that a call worked. |

Once connected, to make Deep dive look for it by default, choose it under "Who does which step" in the row for the default deep-dive assistant (the web calls it "Default assistant for a deep dive", the iPhone app "Default for deep dives"). You can also leave that and choose it when you press Deep dive.

### If it did not connect

| What you see | What to do |
|---|---|
| The allow page says it is no longer available, or does not open | The request sat for a few minutes, or was used already. Go back to Claude and start again: under Customize → Connectors press Connect on KeepEssence; if there is no Connect, press Remove first and add it again from step 1. There is nothing to do in KeepEssence. |
| You pressed "Refuse" | Claude does not connect. To connect, start again in Claude. |
| The allow page says "This device does not have the Manage permission, so it cannot allow an assistant." | Sign in on a device or browser with the Manage permission, then start again in Claude. |

## Limits

- Every plan can connect; the free plan allows one custom connector.
- The first time Claude saves a note, it asks whether you allow it.
- On the allow page, deep dive is the only step on offer.

## Status of the steps

The steps come from Claude's own [personal-plan guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) (read on 2026-11-29). They have not been run with a real Claude account: QA checked only KeepEssence's side (the allow page, the callback and the list) in isolation with a simulated client. The guide does not say what the connector shows after a personal plan adds it, so step 4 says "if it shows Connect".

## How to deep dive

- From the assistant: tell it "dig into the item about such-and-such in today's daily digest". It fetches that item from KeepEssence and the conversation starts.
- From KeepEssence: press Deep dive on an analysis or on an item in a daily digest, choose to go now, and choose which assistant. Where it can, KeepEssence opens that assistant with the opening line filled in; where it cannot, copy the opening line and send it there.
- A chat assistant cannot do a deep read. Items added to the deep-dive queue are read in depth by a scheduled assistant.
- During a deep dive you can ask the assistant to look things up, or to do what it is set up to do on its side. That happens on the assistant's side; KeepEssence cannot see it and has no part in it.
- When you are done, say "save it as a note"; only then does the assistant save it. If the assistant cannot save, go back to KeepEssence and press "Paste the result back". Saving no note is fine too.
