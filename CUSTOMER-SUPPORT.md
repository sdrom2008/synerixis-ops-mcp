# Synerixis Customer Support (Synerixis 智能客服)

This page introduces Synerixis Customer Support, the customer service product that the MCP connector in this repository connects to. Setup for the connector itself is in [README.md](./README.md).

Official site: [https://www.synerixis.com](https://www.synerixis.com)

---

## English

### In short

Synerixis Customer Support is a customer support desk for cross-border online sellers. A seller with shops on more than one platform gets buyer messages from all of them in a single inbox. The order and its tracking sit next to the conversation. After the merchant turns it on, AI can reply to buyers automatically, as long as the question falls under a scenario the merchant has authorized. Questions that need a person, and messages that arrive outside working hours, get a polite note saying someone from the team will follow up.

### Who uses it

Small cross-border teams, mainly. A few shops, a few seats, and buyer messages that arrive from Shopify, Shoplazza, a WooCommerce site, WhatsApp or email. What they need first is one place to collect those messages and answer them quickly. A full ticketing suite can wait. Synerixis keeps to three things: the inbox, translation, and AI replies. The [comparison page](https://www.synerixis.com/compare/) goes through this in more detail.

### The inbox

Every connected shop and channel delivers into the same merchant desk. Conversations that are waiting for a reply, or already overdue, stay on the desk. Overdue alerts are part of the Pro plan.

There is a phone version too. Open [https://app.synerixis.com/h5/](https://app.synerixis.com/h5/) in the phone browser and sign in with a merchant or seat account.

### Orders next to the conversation

Next to each conversation the desk shows the buyer's order, whether it is paid, whether it has shipped, and the tracking. "Where is my order" is the question this helps with most. Turn on order lookup and AI answers it from the order and tracking status. This works for Shopify, Shoplazza and WooCommerce, and for Amazon once order lookup is authorized.

### How the automatic replies work

In the AI settings, the merchant ticks the scenarios AI is allowed to handle. Automatic sending is a separate switch. With both on, a reply that matches a ticked scenario goes to the buyer without anyone pressing send. With no scenario ticked, nothing goes out automatically. If the plan does not include automatic sending, the page says so and asks for an upgrade to Pro or Enterprise.

AI writes from the conversation and the order in front of it. It will not promise a refund, a cancellation, a change to shipping, or a delivery date on its own. Refunds stay with the merchant. So do order changes, unless the merchant has allowed AI order edits and a rule matches; even then the change stays inside that permission.

When the team is off duty, or the question needs a person, the buyer hears that the message arrived and that someone will follow up.

### Translation

The buyer's own words stay visible, with the translation into the agent's working language beside them. Nobody needs to paste text into a translation site. AI answers in the working language set for the store. Free includes basic two-way translation. Starter and Pro include unlimited translation.

### The chat button on the store

Online stores can show a Synerixis chat button (Synerixis Chat). A buyer writes there, and the message shows up in the Synerixis inbox. On Shopify and Shoplazza the button is switched on after the store is connected. WooCommerce stores install the Synerixis Storefront Chat plugin.

### Stores and channels

| Store or channel | How it connects |
| --- | --- |
| Shopify | [Synerixis Customer Support](https://apps.shopify.com/synerixis) is on the Shopify App Store. |
| Shoplazza (店匠) | The Synerixis app is on the Shoplazza App Market. Installing it is free. |
| WooCommerce | Download Synerixis Storefront Chat 0.2.2 from the [official site](https://www.synerixis.com/integrations/woocommerce/). It is not on the official WooCommerce marketplace yet. |
| WhatsApp | Connect the number with Facebook / Meta authorization. |
| Amazon | Authorize order lookup to see Amazon orders. Buyer messages reach the inbox by forwarding the support email. Messages inside Amazon's own buyer-seller messaging are not read directly. |
| Support email | Verify the From address, forward mail to the address Synerixis gives you, and reply from the same mailbox. |

There are also storefront chat plugins for [Odoo](https://github.com/sdrom2008/synerixis-odoo-storefront-chat), [Bagisto](https://github.com/sdrom2008/synerixis-bagisto-storefront-chat), [Magento / Adobe Commerce](https://github.com/sdrom2008/synerixis-magento-storefront-chat), [nopCommerce](https://github.com/sdrom2008/synerixis-nopcommerce-storefront-chat) and [ERPNext](https://github.com/sdrom2008/synerixis-erpnext-storefront-chat), each in its own public repository. They add the same chat button to the store pages, and the messages end up in the same inbox. The Odoo module is on Odoo Apps.

On the home page, TikTok Shop and Shopee are marked in progress. Lazada and Temu are marked planned.

### Languages

The website and the Shopify App Store listing are available in 13 languages: English, Simplified Chinese, Traditional Chinese, Japanese, Korean, Thai, Vietnamese, Indonesian, Malay, Spanish, Portuguese (Brazil), French and German.

### Pricing

US dollars, per month.

| Plan | Price | Shops | Seats | AI resolution points |
| --- | --- | --- | --- | --- |
| Free | $0 | 1 | 1 | 100 on registration |
| Starter | $39 | 3 | 2 | 2,000 per month |
| Pro | $129 | 10 | 5 | 10,000 per month |
| Enterprise | Contact support | By arrangement | By arrangement | By arrangement |

A point is used only when AI actually resolves the question. If the question is not resolved, or goes to a person, no point is taken. Paying yearly means paying for 12 months at once, 10% below the monthly price. Whatever checkout shows is the final price. See the [pricing page](https://www.synerixis.com/pricing/).

### Working the inbox from an outside assistant

Synerixis Ops MCP, the connector in this repository, lets Grok Bot, Cursor or Claude Desktop work in the merchant's inbox. Through it an assistant can list stores and conversations, search by order number or buyer email, read a thread with its order, check AI resolution points and the subscription, save a reply, assign a conversation, or change its status. Sending, and every other write, waits for the person using the assistant to approve it, and the call carries `confirm=true`. The API logs the attempt. That approval belongs to the assistant connection. It has nothing to do with whether Synerixis AI replies to buyers by itself.

The connector is in public beta. [README.md](./README.md) has the install steps, and [Manage the inbox with Grok Bot / Cursor](https://www.synerixis.com/help/external-assistant/) is the merchant guide.

### Questions

**What is Synerixis Customer Support?**
A customer support desk for cross-border sellers. Buyer messages from the connected stores and channels go into one inbox, the order and tracking are shown beside them, and AI can reply to buyers automatically within the scenarios the merchant authorized.

**Does the AI answer buyers by itself?**
Yes, when the merchant has turned on automatic sending and ticked the scenarios AI may handle. Replies in those scenarios go out on their own. If nothing is ticked, nothing is sent automatically.

**What happens at night or on days off?**
The buyer is told politely that the message was received and that a team member will follow up.

**Can the AI offer a refund or promise a delivery date?**
No. It does not promise refunds, cancellations, shipping changes or delivery dates on its own. The merchant confirms refunds.

**Which stores can be connected?**
Shopify, Shoplazza and WooCommerce. WhatsApp, Amazon order lookup with email forwarding, and a support email address can be connected as well. Plugins for Odoo, Bagisto, Magento, nopCommerce and ERPNext are in public repositories.

**What does it cost?**
Free is $0. Starter is $39 a month, Pro is $129 a month. For Enterprise, write to support@synerixis.com.

### Links

- Official site: https://www.synerixis.com
- Pricing: https://www.synerixis.com/pricing/
- Help center: https://www.synerixis.com/help/
- Product guide: https://www.synerixis.com/help/product/
- Shopify App Store: https://apps.shopify.com/synerixis
- Merchant desk: https://app.synerixis.com
- Support: support@synerixis.com

Synerixis is run by Synerixis Limited (協同智源有限公司), a company registered in Hong Kong.

---

## 中文

### 简单说

Synerixis 智能客服（Synerixis Customer Support）是给跨境网店卖家用的客服工作台。店铺开在不止一个平台上时，各处买家发来的消息都进同一个收件箱，订单和物流就在会话旁边。商家开启之后，只要问题属于商家授权过的场景，AI 能自动回复买家。需要人工处理的问题，以及非工作时间进来的消息，系统会礼貌告诉买家，稍后有专人跟进。

### 谁在用

主要是跨境小团队。店铺不多，坐席不多，买家消息却从 Shopify、店匠、WooCommerce 自建站、WhatsApp 或邮箱几头进来。他们先要解决的，是把这些消息收到一处，并且尽快回掉。完整的工单系统可以以后再说。Synerixis 只做三件事：收件箱、翻译、AI 回复。[对比页](https://www.synerixis.com/compare/)讲得更细。

### 收件箱

已连接的店铺和渠道，消息都送到同一个商家台。等待回复和已经超时的会话会留在工作台上。超时提醒在 Pro 套餐里。

手机上也能看。用手机浏览器打开 [https://app.synerixis.com/h5/](https://app.synerixis.com/h5/)，商家账号或坐席账号都能登录。

### 订单就在会话旁边

每条会话旁边会显示这位买家的订单、付没付款、发没发货，以及物流。最受益的是「订单到哪了」这类问题。打开查单自动答，AI 就按订单和运单状态来回答。Shopify、店匠、WooCommerce 都可以，Amazon 要先授权查单。

### 自动回复怎么运作

商家在 AI 设置里勾选允许 AI 处理的场景。自动发送是另一个开关。两个都打开后，命中已勾选场景的回复不用人点发送，直接到买家那里。一个场景都没勾，就不会自动发出。套餐不含自动发送的话，页面会提示，并要求升级到 Pro 或 Enterprise。

AI 按眼前的对话和订单来写回复。它不会自己承诺退款、取消订单、改物流或到货日期。退款由商家确认。改单也一样由商家来做，除非商家允许 AI 改单并且命中了规则；即便如此，改动也只在许可范围内。

团队下班了，或者问题需要人工，买家会收到说明：消息已收到，会有专人跟进。

### 翻译

买家原话保留在页面上，旁边是译成坐席工作语言的译文，不用再把文字贴到翻译网站。AI 用店铺设定的工作语言回复。Free 含基础双向翻译，Starter 和 Pro 的翻译不限量。

### 店铺上的聊天按钮

网店可以放一个 Synerixis 聊天按钮（Synerixis Chat）。买家在那里留言，消息出现在 Synerixis 收件箱。Shopify 和店匠连好店铺后打开按钮即可。WooCommerce 店铺要安装 Synerixis 店面聊天插件。

### 店铺和渠道

| 店铺或渠道 | 怎么接 |
| --- | --- |
| Shopify | [Synerixis Customer Support](https://apps.shopify.com/synerixis) 已上架 Shopify 应用商店。 |
| 店匠 / Shoplazza | Synerixis 应用在店匠应用市场，安装免费。 |
| WooCommerce | 从[官网](https://www.synerixis.com/integrations/woocommerce/)下载 Synerixis 店面聊天 0.2.2。WooCommerce 官方市场还没有上架。 |
| WhatsApp | 用 Facebook / Meta 授权绑定号码。 |
| Amazon | 授权查单后能看到 Amazon 订单。买家消息靠转发客服邮箱进入收件箱，Amazon 站内的买家消息不会被直接读取。 |
| 客服邮箱 | 验证发信邮箱，把邮件转发到 Synerixis 给的地址，回信也从这个邮箱发出。 |

另外还有 [Odoo](https://github.com/sdrom2008/synerixis-odoo-storefront-chat)、[Bagisto](https://github.com/sdrom2008/synerixis-bagisto-storefront-chat)、[Magento / Adobe Commerce](https://github.com/sdrom2008/synerixis-magento-storefront-chat)、[nopCommerce](https://github.com/sdrom2008/synerixis-nopcommerce-storefront-chat) 和 [ERPNext](https://github.com/sdrom2008/synerixis-erpnext-storefront-chat) 的店面聊天插件，各自放在公开仓库里。它们在店铺页面加上同样的聊天按钮，消息也进同一个收件箱。Odoo 模块已经在 Odoo Apps 上架。

官网首页上，TikTok Shop 和 Shopee 标的是进行中，Lazada 和 Temu 标的是规划中。

### 语言

官网和 Shopify 应用商店页面有 13 种语言：英语、简体中文、繁体中文、日语、韩语、泰语、越南语、印度尼西亚语、马来语、西班牙语、葡萄牙语（巴西）、法语、德语。

### 价格

美元，按月。

| 套餐 | 价格 | 店铺 | 席位 | AI解决点 |
| --- | --- | --- | --- | --- |
| Free | $0 | 1 | 1 | 注册时 100 |
| Starter | $39 | 3 | 2 | 每月 2,000 |
| Pro | $129 | 10 | 5 | 每月 10,000 |
| Enterprise | 联系客服 | 面议 | 面议 | 面议 |

AI 真正解决了问题才扣点。没解决，或者转给了人工，不扣。年付是一次付 12 个月，比按月付少 10%。最终价格看结账页。详见[定价页](https://www.synerixis.com/pricing/)。

### 用外部助手处理收件箱

本仓库里的 Synerixis Ops MCP 让 Grok Bot、Cursor 或 Claude Desktop 进入商家的收件箱。助手可以列出店铺和会话，按订单号或买家邮箱搜索，连同订单一起读一条会话，查 AI解决点和订阅，保存回复，分配会话，或者改会话状态。发送和其他写操作，都要等使用助手的人批准，调用里带 `confirm=true`，API 会记下这次操作。这个批准是助手连接这边的要求，和 Synerixis 的 AI 会不会自己回复买家是两回事。

连接器目前是公开测试版。安装步骤在 [README.md](./README.md)，商家看[用 Grok Bot / Cursor 管收件箱](https://www.synerixis.com/help/external-assistant/)。

### 常见问题

**Synerixis 智能客服是什么？**
给跨境卖家用的客服工作台。已连接店铺和渠道的买家消息进一个收件箱，旁边显示订单和物流；在商家授权的场景里，AI 能自动回复买家。

**AI 会自己回买家吗？**
会。前提是商家打开了自动发送，并勾选了允许 AI 处理的场景。这些场景里的回复会自己发出。什么都没勾，就不会自动发送。

**夜里或者休息日怎么办？**
系统会礼貌告诉买家消息已收到，会有专人跟进。

**AI 会答应退款，或者承诺哪天到货吗？**
不会。它不会自己承诺退款、取消订单、改物流或到货日期。退款由商家确认。

**能接哪些店铺？**
Shopify、店匠、WooCommerce。WhatsApp、Amazon 查单加邮件转发、客服邮箱也可以接。Odoo、Bagisto、Magento、nopCommerce、ERPNext 的插件在公开仓库里。

**多少钱？**
Free 是 $0，Starter 每月 $39，Pro 每月 $129。Enterprise 写信到 support@synerixis.com。

### 链接

- 官网：https://www.synerixis.com
- 定价：https://www.synerixis.com/pricing/
- 帮助中心：https://www.synerixis.com/help/
- 产品手册：https://www.synerixis.com/help/product/
- Shopify 应用商店：https://apps.shopify.com/synerixis
- 商家台：https://app.synerixis.com
- 客服：support@synerixis.com

Synerixis 由香港注册的協同智源有限公司（Synerixis Limited）运营。
