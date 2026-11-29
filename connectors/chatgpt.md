# ChatGPT

对话型助手：只做深挖。 / A chat assistant: deep dives only.

[English](#english)

## 接入之前要知道的

- **不接也能用。** 内置助手已经在做解读和每日摘要；要和助手聊着深挖，或要自己的定时助手，才需要接入。不想接，回 KeepEssence 原样用。
- 接入地址：`https://keepessence.app/mcp`。所有人相同，不是凭据。
- 接入只有一个动作：在 KeepEssence 的允许页上点「允许」。允许页上给这个助手起个名字，勾选它能干的步骤。
- **接入之后，你存入的内容会被送到这只助手运行的地方。** 允许页上会写明是哪里；不想让内容去那里，就不要点「允许」。
- 接好之后它出现在「助手设置」里，随时可以撤销，撤销立即生效。

## 适用账号、谁发起、地址粘贴到哪

- 适用账号：chatgpt.com 的网页版，手机上接不了，也用不了。个人套餐接上后只能读；Business、Enterprise、Edu 能直接存回笔记。
- 谁发起：你，在电脑上的 chatgpt.com 里。
- 地址粘贴到：Add custom MCP server 里的 Server URL。

## 步骤

1. 在电脑上打开 `chatgpt.com/plugins`，点 + → Add custom MCP server。
2. 名字填 KeepEssence，Server URL 粘贴接入地址，认证选 OAuth。
3. 看过风险提示后确认，点 Create as a plugin，再安装它。
4. 浏览器打开 KeepEssence 的允许页，点「允许」。

## 授权之后：两头都看到才算接好

| 在哪看 | 算接好的样子 |
|---|---|
| ChatGPT 这一边 | 在 ChatGPT 里装好了 KeepEssence。开一个对话用到它，说「列出 KeepEssence 里最近值得深挖的条目」。如果产品显示 KeepEssence 已成功返回候选列表，这次调用就成功了。返回空列表也算成功。只看到助手的文字答复时，这次调用仍未确认。有几条，看深挖队列、最近一份每日摘要里值得深挖的，和已解读、还没进每日摘要的条目。 |
| KeepEssence 的「助手」 | 出现你起的名字，写着「对话型」和「深挖」，状态是「还没来过」。名字出现，只说明你点过「允许」；ChatGPT 第一次连上来，状态才变成「某某时间来过」，这只说明它连上过，不说明某一次调用成功。 |

接好之后，要让「深挖」缺省找它：在「谁做哪一步」里把「缺省深挖助手」选成它。不选也行，点「深挖」时可以现选。

### 没接上时

| 看到什么 | 怎么办 |
|---|---|
| 允许页提示它已经不在了，或者打不开 | 授权请求放了几分钟没点，或已经用过。回到 ChatGPT，把上面几步重新做一遍。在 KeepEssence 里没有什么要做的。 |
| 你点了「拒绝」 | ChatGPT 不会连上。想接，回到 ChatGPT，把上面几步重新做一遍。 |
| 允许页说「这台设备不是管理档，不能允许助手接入」 | 换到管理档的设备或浏览器里登录，然后回到 ChatGPT，把上面几步重新做一遍。 |

## 验证状态

没有用真实账号接通过：QA 只在隔离环境用模拟客户端验过 KeepEssence 一侧的允许页、回调和列表。上面的步骤出自该产品的官方说明或本仓库的示例，界面上不写「已验证」。

## 限制

- 只能在网页上接和用，手机上不行。
- 个人套餐只能读：聊完后在 KeepEssence 的这次深挖上点「把结果贴回来」。
- Business、Enterprise、Edu 能直接存回，每次会让你确认。
- 允许页上只有「深挖」这一步可选。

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

- Works with: the web version at chatgpt.com; it cannot be connected or used on a phone. Personal plans can only read after connecting; Business, Enterprise and Edu can save notes directly.
- Who starts it: you, at chatgpt.com on a computer.
- Paste the address into: the Server URL under Add custom MCP server.

## Steps

1. On a computer, open `chatgpt.com/plugins` and choose + → Add custom MCP server.
2. Enter KeepEssence as the name, paste the connect address as the Server URL, and choose OAuth for authentication.
3. Read the risk notice and confirm, press Create as a plugin, then install it.
4. Your browser opens the KeepEssence allow page. Press Allow.

## After you allow: it is connected when you see it at both ends

| Where | What it looks like when it works |
|---|---|
| ChatGPT | KeepEssence is installed in ChatGPT. Use it in a conversation and say "List the items worth a deep dive in KeepEssence." If the product shows that KeepEssence returned a candidate list successfully, the call worked. An empty list counts. If all you see is the assistant's reply, the call is still unconfirmed. How many items there are depends on the deep-dive queue, what is worth a deep dive in the latest daily digest, and analysed items that are not in a daily digest yet. |
| KeepEssence, the assistant list (Assistants → Assistants on the web, Assistants → Assistant on the iPhone) | A row appears with the name you gave it, marked "Chat" and "Deep dive", with the status "Has not come yet". The name appearing only means you pressed Allow; once ChatGPT has connected for the first time, the status changes to when it came, which only says it connected, not that a call worked. |

Once connected, to make Deep dive look for it by default, choose it under "Who does which step" in the row for the default deep-dive assistant (the web calls it "Default assistant for a deep dive", the iPhone app "Default for deep dives"). You can also leave that and choose it when you press Deep dive.

### If it did not connect

| What you see | What to do |
|---|---|
| The allow page says it is no longer available, or does not open | The request sat for a few minutes, or was used already. Go back to ChatGPT and do the steps above again. There is nothing to do in KeepEssence. |
| You pressed "Refuse" | ChatGPT does not connect. To connect, go back to ChatGPT and do the steps above again. |
| The allow page says "This device does not have the Manage permission, so it cannot allow an assistant." | Sign in on a device or browser with the Manage permission, then go back to ChatGPT and do the steps above again. |

## Status of the steps

Not connected with a real account: QA checked only KeepEssence's side (the allow page, the callback and the list) in isolation with a simulated client. The steps above come from the product's own documentation or from this repository's example; the interface never says "verified".

## Limits

- It can only be connected and used on the web, not on a phone.
- Personal plans can only read: when the conversation is done, press "Paste the result back" on that deep dive in KeepEssence.
- Business, Enterprise and Edu can save directly, and ask you to confirm each time.
- On the allow page, deep dive is the only step on offer.

## How to deep dive

- From the assistant: tell it "dig into the item about such-and-such in today's daily digest". It fetches that item from KeepEssence and the conversation starts.
- From KeepEssence: press Deep dive on an analysis or on an item in a daily digest, choose to go now, and choose which assistant. Where it can, KeepEssence opens that assistant with the opening line filled in; where it cannot, copy the opening line and send it there.
- A chat assistant cannot do a deep read. Items added to the deep-dive queue are read in depth by a scheduled assistant.
- During a deep dive you can ask the assistant to look things up, or to do what it is set up to do on its side. That happens on the assistant's side; KeepEssence cannot see it and has no part in it.
- When you are done, say "save it as a note"; only then does the assistant save it. If the assistant cannot save, go back to KeepEssence and press "Paste the result back". Saving no note is fine too.
