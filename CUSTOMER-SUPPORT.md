# Synerixis Customer Support (Synerixis 智能客服)

This page introduces Synerixis Customer Support, the customer service product that the MCP connector in this repository connects to. Setup for the connector itself is in [README.md](./README.md).

Official site: [https://www.synerixis.com](https://www.synerixis.com)

---

## English

### Overview

Synerixis Customer Support is a customer support desk for cross-border online sellers. A seller with shops on more than one platform gets buyer messages from all of them in a single inbox. The order and its tracking sit next to the conversation. After the merchant turns it on, AI can reply to buyers automatically, as long as the question falls under a scenario the merchant has authorized. Questions that need a person, and messages that arrive outside working hours, get a polite note saying someone from the team will follow up.

### Intended users

The product is intended mainly for small cross-border teams that operate a limited number of shops and seats, while buyer messages arrive from Shopify, Shoplazza, a WooCommerce site, WhatsApp or email. The first requirement is to collect those messages in one place and reply promptly, rather than to deploy a full ticketing suite. Synerixis is focused on three functions: the inbox, translation, and AI replies. The [comparison page](https://www.synerixis.com/compare/) describes this in more detail.

### The inbox

Every connected shop and channel delivers into the same merchant desk. Conversations that are waiting for a reply, or already overdue, stay on the desk. Overdue alerts are part of the Pro plan.

A mobile version is also available. Open [https://app.synerixis.com/h5/](https://app.synerixis.com/h5/) in the phone browser and sign in with a merchant or seat account.

### Orders next to the conversation

Next to each conversation the desk shows the buyer's order, the payment status, the shipment status, and the tracking. This information is used primarily for "Where is my order" inquiries. Turn on order lookup and AI answers it from the order and tracking status. This works for Shopify, Shoplazza and WooCommerce, and for Amazon once order lookup is authorized.

### How the automatic replies work

In the AI settings, the merchant ticks the scenarios AI is allowed to handle. Automatic sending is a separate switch. With both on, a reply that matches a ticked scenario is sent to the buyer without a person pressing send. With no scenario ticked, nothing goes out automatically. If the plan does not include automatic sending, the page says so and asks for an upgrade to Pro or Enterprise.

AI prepares the reply from the current conversation and order. It will not promise a refund, a cancellation, a change to shipping, or a delivery date on its own. Refunds are confirmed by the merchant. Order changes are made by the merchant by default, unless the merchant has allowed AI order edits and a rule matches; even then, the change remains within that permission.

Outside working hours, or when the question needs a person, the buyer is informed that the message was received and that a team member will follow up.

### Translation

The buyer's own words stay visible, with the translation into the agent's working language beside them. Agents do not need to paste the text into an external translation site. AI answers in the working language set for the store. Free includes basic two-way translation. Starter and Pro include unlimited translation.

### The chat button on the store

Online stores can show a Synerixis chat button (Synerixis Chat). A buyer sends a message there, and the message appears in the Synerixis inbox. On Shopify and Shoplazza the button is switched on after the store is connected. WooCommerce stores install the Synerixis Storefront Chat plugin.

### Stores and channels

| Store or channel | How it connects |
| --- | --- |
| Shopify | [Synerixis Customer Support](https://apps.shopify.com/synerixis) is on the Shopify App Store. |
| Shoplazza (店匠) | The Synerixis app is on the Shoplazza App Market. Installing it is free. |
| WooCommerce | Download Synerixis Storefront Chat 0.2.2 from the [official site](https://www.synerixis.com/integrations/woocommerce/). It is not on the official WooCommerce marketplace yet. |
| WhatsApp | Connect the number with Facebook / Meta authorization. |
| Instagram | Authorize an Instagram professional account and attach it to an existing shop. Only direct messages are received. |
| Messenger | Authorize a Facebook Page and attach it to an existing shop. Only direct messages are received. |
| Amazon | Authorize order lookup to see Amazon orders. Buyer messages reach the inbox by forwarding the support email. Messages inside Amazon's own buyer-seller messaging are not read directly. |
| Support email | Verify the From address, forward mail to the address Synerixis gives you, and reply from the same mailbox. |

There are also storefront chat plugins for [Odoo](https://github.com/sdrom2008/synerixis-odoo-storefront-chat), [Bagisto](https://github.com/sdrom2008/synerixis-bagisto-storefront-chat), [Magento / Adobe Commerce](https://github.com/sdrom2008/synerixis-magento-storefront-chat), [nopCommerce](https://github.com/sdrom2008/synerixis-nopcommerce-storefront-chat) and [ERPNext](https://github.com/sdrom2008/synerixis-erpnext-storefront-chat), each in its own public repository. They add the same chat button to the store pages, and the messages arrive in the same inbox. The Odoo module is on Odoo Apps.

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

A point is used only when AI actually resolves the question. If the question is not resolved, or goes to a person, no point is taken. Paying yearly means paying for 12 months at once, 10% below the monthly price. The final price is the amount shown at checkout. See the [pricing page](https://www.synerixis.com/pricing/).

### Working the inbox from an outside assistant

Synerixis Ops MCP, the connector in this repository, lets Grok Bot, Cursor or Claude Desktop work in the merchant's inbox. Through it an assistant can list stores and conversations, search by order number or buyer email, read a thread with its order, check AI resolution points and the subscription, save a reply, assign a conversation, or change its status. Sending, and every other write, waits for the person using the assistant to approve it, and the call carries `confirm=true`. The API logs the attempt. That approval applies only to the assistant connection. It is separate from whether Synerixis AI replies to buyers automatically.

The connector is in public beta. [README.md](./README.md) has the install steps, and [Manage the inbox with Grok Bot / Cursor](https://www.synerixis.com/help/external-assistant/) is the merchant guide.

### Questions

**What is Synerixis Customer Support?**
A customer support desk for cross-border sellers. Buyer messages from the connected stores and channels go into one inbox, the order and tracking are shown beside them, and AI can reply to buyers automatically within the scenarios the merchant authorized.

**Can the AI reply to buyers automatically?**
Yes, when the merchant has turned on automatic sending and ticked the scenarios AI may handle. Replies in those scenarios go out on their own. If nothing is ticked, nothing is sent automatically.

**What happens outside working hours?**
The buyer is told politely that the message was received and that a team member will follow up.

**Can the AI offer a refund or promise a delivery date?**
No. It does not promise refunds, cancellations, shipping changes or delivery dates on its own. The merchant confirms refunds.

**Which stores can be connected?**
Shopify, Shoplazza and WooCommerce. WhatsApp, Instagram, Messenger, Amazon order lookup with email forwarding, and a support email address can be connected as well. Plugins for Odoo, Bagisto, Magento, nopCommerce and ERPNext are in public repositories.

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

### 概述

Synerixis 智能客服（Synerixis Customer Support）是面向跨境网店卖家的客服工作台。店铺分布在多个平台时，各平台买家发来的消息进入同一个收件箱，订单和物流显示在会话旁边。商家开启后，对于属于已授权场景的问题，AI 能自动回复买家。需要人工处理的问题，以及非工作时间收到的消息，系统会礼貌告知买家将由专人跟进。

### 适用对象

主要面向跨境中小团队。这类团队的店铺数量和坐席数量不多，买家消息来自 Shopify、店匠、WooCommerce 自建站、WhatsApp 或邮箱。首要需求是将这些消息集中到一处并及时回复，而不是先部署完整的工单系统。Synerixis 的功能范围集中在收件箱、翻译和 AI 回复。[对比页](https://www.synerixis.com/compare/)对此有更详细的说明。

### 收件箱

已连接的店铺和渠道，消息均进入同一个商家台。等待回复和已经超时的会话保留在工作台上。超时未回提醒包含在 Pro 套餐中。

商家台提供手机版。使用手机浏览器打开 [https://app.synerixis.com/h5/](https://app.synerixis.com/h5/)，商家账号或坐席账号都能登录。

### 会话旁的订单信息

每条会话旁边会显示这位买家的订单、付款状态、发货状态，以及物流。该信息主要用于处理「订单到哪了」一类查询。开启查单自动答后，AI 按订单和运单状态回复。该功能适用于 Shopify、店匠和 WooCommerce；Amazon 需先授权查单。

### 自动回复机制

商家在 AI 设置里勾选允许 AI 处理的场景。自动发送是另一个开关。两项均开启后，命中已勾选场景的回复无需人工点击发送，直接发送给买家。未勾选任何场景时，不会自动发送。若当前套餐不包含自动发送，页面会提示升级到 Pro 或 Enterprise。

AI 根据当前会话和订单信息生成回复。它不会自己承诺退款、取消订单、改物流或到货日期。退款由商家确认。改单默认由商家处理，除非商家允许 AI 改单并且命中了规则；即使如此，改动也仅限于许可范围。

在团队非工作时间，或者问题需要人工处理时，系统会告知买家消息已收到，并将由专人跟进。

### 翻译

买家原文保留在页面上，旁边显示译成坐席工作语言的译文，无需再将文字复制到外部翻译网站。AI 用店铺设定的工作语言回复。Free 含基础双向翻译，Starter 和 Pro 的翻译不限量。

### 店铺上的聊天按钮

网店可以展示 Synerixis 聊天按钮（Synerixis Chat）。买家在该入口发送消息后，消息进入 Synerixis 收件箱。Shopify 和店匠在店铺连接完成后启用该按钮。WooCommerce 店铺需安装 Synerixis 店面聊天插件。

### 店铺和渠道

| 店铺或渠道 | 接入方式 |
| --- | --- |
| Shopify | [Synerixis Customer Support](https://apps.shopify.com/synerixis) 已上架 Shopify 应用商店。 |
| 店匠 / Shoplazza | Synerixis 应用在店匠应用市场，安装免费。 |
| WooCommerce | 从[官网](https://www.synerixis.com/integrations/woocommerce/)下载 Synerixis 店面聊天 0.2.2。该插件尚未在 WooCommerce 官方市场上架。 |
| WhatsApp | 用 Facebook / Meta 授权绑定号码。 |
| Instagram | 使用 Instagram 专业号授权，挂到已有店铺，只接收私信。 |
| Messenger | 使用 Facebook 主页授权，挂到已有店铺，只接收私信。 |
| Amazon | 授权查单后能看到 Amazon 订单。买家消息通过转发客服邮箱进入收件箱，Amazon 站内的买家消息不会被直接读取。 |
| 客服邮箱 | 验证发信邮箱，将邮件转发到 Synerixis 提供的地址，回复也从该邮箱发出。 |

另外还有 [Odoo](https://github.com/sdrom2008/synerixis-odoo-storefront-chat)、[Bagisto](https://github.com/sdrom2008/synerixis-bagisto-storefront-chat)、[Magento / Adobe Commerce](https://github.com/sdrom2008/synerixis-magento-storefront-chat)、[nopCommerce](https://github.com/sdrom2008/synerixis-nopcommerce-storefront-chat) 和 [ERPNext](https://github.com/sdrom2008/synerixis-erpnext-storefront-chat) 的店面聊天插件，各自放在公开仓库里。它们在店铺页面加上同样的聊天按钮，消息也进同一个收件箱。Odoo 模块已经在 Odoo Apps 上架。

官网首页将 TikTok Shop 和 Shopee 标注为进行中，将 Lazada 和 Temu 标注为规划中。

### 语言

官网和 Shopify 应用商店页面有 13 种语言：英语、简体中文、繁体中文、日语、韩语、泰语、越南语、印度尼西亚语、马来语、西班牙语、葡萄牙语（巴西）、法语、德语。

### 价格

价格以美元计，按月收取。

| 套餐 | 价格 | 店铺 | 席位 | AI解决点 |
| --- | --- | --- | --- | --- |
| Free | $0 | 1 | 1 | 注册时 100 |
| Starter | $39 | 3 | 2 | 每月 2,000 |
| Pro | $129 | 10 | 5 | 每月 10,000 |
| Enterprise | 联系客服 | 面议 | 面议 | 面议 |

仅在 AI 成功解决问题时扣除 AI解决点。未解决或转交人工处理的，不扣点。年付为一次支付 12 个月，价格比按月支付低 10%。最终价格以结账页显示为准。详见[定价页](https://www.synerixis.com/pricing/)。

### 用外部助手处理收件箱

本仓库里的 Synerixis Ops MCP 让 Grok Bot、Cursor 或 Claude Desktop 进入商家的收件箱。助手可以列出店铺和会话，按订单号或买家邮箱搜索，连同订单一起读一条会话，查 AI解决点和订阅，保存回复，分配会话，或者改会话状态。发送和其他写操作，都要等使用助手的人批准，调用里带 `confirm=true`，API 会记下这次操作。该批准仅约束外部助手连接，与 Synerixis 的 AI 是否自动回复买家无关。

连接器目前是公开测试版。安装步骤在 [README.md](./README.md)，商家说明见[用 Grok Bot / Cursor 管收件箱](https://www.synerixis.com/help/external-assistant/)。

### 常见问题

**Synerixis 智能客服是什么？**
面向跨境卖家的客服工作台。已连接店铺和渠道的买家消息进一个收件箱，旁边显示订单和物流；在商家授权的场景里，AI 能自动回复买家。

**AI 能否自动回复买家？**
会。前提是商家打开了自动发送，并勾选了允许 AI 处理的场景。这些场景中的回复会自动发出。未勾选任何场景时，不会自动发送。

**非工作时间如何处理？**
系统会礼貌告知买家消息已收到，并将由专人跟进。

**AI 会承诺退款或承诺到货日期吗？**
不会。它不会自己承诺退款、取消订单、改物流或到货日期。退款由商家确认。

**能接哪些店铺？**
Shopify、店匠、WooCommerce。WhatsApp、Instagram、Messenger、Amazon 查单与邮件转发、客服邮箱也可以接入。Odoo、Bagisto、Magento、nopCommerce、ERPNext 的插件在公开仓库里。

**多少钱？**
Free 是 $0，Starter 每月 $39，Pro 每月 $129。Enterprise 请联系 support@synerixis.com。

### 链接

- 官网：https://www.synerixis.com
- 定价：https://www.synerixis.com/pricing/
- 帮助中心：https://www.synerixis.com/help/
- 产品手册：https://www.synerixis.com/help/product/
- Shopify 应用商店：https://apps.shopify.com/synerixis
- 商家台：https://app.synerixis.com
- 客服：support@synerixis.com

Synerixis 由香港注册的協同智源有限公司（Synerixis Limited）运营。
