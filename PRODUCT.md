# Synerixis Ops MCP — Product

## Synerixis Customer Support / Synerixis 智能客服

Synerixis Customer Support is a customer support workspace for cross-border e-commerce sellers. Buyer messages from connected stores and channels arrive in one inbox, and the order and tracking are shown beside the conversation. Once enabled, AI can reply to buyers automatically within the scenarios the merchant has authorized. Complex questions, and messages that arrive outside working hours, get a polite note that a team member will follow up. Two-way translation shows the buyer's original message and the agent's working language together.

Synerixis 智能客服是面向跨境电商卖家的客服工作台。已连接店铺和渠道的买家消息汇入同一个收件箱，会话旁显示订单和物流。商家开启后，AI 能在商家授权的场景里自动回复买家。复杂问题和非工作时间收到的消息，会礼貌告知买家将由专人跟进。双向翻译把买家原文和坐席的工作语言放在一起显示。

- Stores and channels: Shopify ([App Store listing](https://apps.shopify.com/synerixis)), Shoplazza, WooCommerce (plugin from the official site), WhatsApp, Amazon order lookup with support-email forwarding, and support email. Storefront chat plugins for Odoo, Bagisto, Magento, nopCommerce and ERPNext are in public repositories.
- AI does not promise refunds, cancellations, shipping changes or delivery dates on its own. Refunds are confirmed by the merchant.
- Plans, USD per month: Free $0 (1 shop, 1 seat, 100 AI resolution points on registration), Starter $39 (3 shops, 2 seats, 2,000 per month), Pro $129 (10 shops, 5 seats, 10,000 per month), Enterprise by arrangement. Points are charged only when AI successfully resolves a question.
- Details: [CUSTOMER-SUPPORT.md](./CUSTOMER-SUPPORT.md) · [https://www.synerixis.com](https://www.synerixis.com) · [Pricing](https://www.synerixis.com/pricing/)

## The MCP connector / MCP 连接器

**What this is / 这是什么**

A thin [MCP](https://modelcontextprotocol.io) surface for the Synerixis merchant **unified inbox**. External assistants (Grok Bot, Cursor, Claude Desktop) list stores and conversations, read order context, save drafts, review AI replies that are waiting in the inbox, and send — **only after the host approves** write tools.

跨境卖家统一收件箱的轻量 MCP 壳。助手可列店铺/会话、看订单、存草稿、查看收件箱里等待处理的 AI 回复并发送；写操作必须经宿主批准。这个批准只约束外部助手，不影响 Synerixis 的 AI 在授权场景里自动回复买家。重活在正式 API，本仓无本地数据库。

**Audience (public beta):** independent **Shopify / Amazon** sellers on Synerixis. Still testing — feedback: support@synerixis.com.

**Default transport:** remote HTTPS  
`https://api.synerixis.com/api/ops-mcp/v1/mcp` + `Authorization: Bearer sxk_…`  
(stdio / `npx` is optional — see `.mcp.stdio.json`.)

**Quota language:** balance is **AI resolve points / AI解决点** (`get_quota`). Do not call them 结案.

**Hard bans (API 403):** autosend, refunds, logistics writes, secrets/credentials. Never invent those outcomes for the merchant. These bans apply to the connector. They do not mean Synerixis AI cannot reply automatically; see the product section above.

**Subscription:** `get_subscription` is read-only (tier, expiry, renew portal). It does not create a checkout. Meta personal-assistant channel is still out (P1).

**Docs for agents:** install this plugin → load skill `synerixis-ops-inbox` (plus connect / pending-AI skills). Humans: [USAGE.md](./USAGE.md), [AUTH.md](./AUTH.md), [REMOTE.md](./REMOTE.md).
