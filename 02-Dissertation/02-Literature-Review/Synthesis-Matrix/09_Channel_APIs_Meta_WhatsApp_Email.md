# 09: Channel APIs (Facebook / Instagram, WhatsApp, Email)

**Relevance:** These are the implementation constraints for Agents 1 and 2. They cover how campaigns are posted, how comments and messages reach the system, what each message costs and what the rules are. **Always check the official Meta docs, because they change often.**

---

## 1. Facebook Pages / Instagram: comments → private reply (comment-to-DM)

| Point | Detail | Source |
|---|---|---|
| Comment events | Subscribe to webhooks: `feed` (Page) / `comments`, `live_comments` (Instagram). Webhooks are recommended over polling to avoid rate limits. | https://developers.facebook.com/documentation/pages-api/comments-mentions ; https://developers.facebook.com/documentation/instagram-platform/webhooks |
| **Private replies** | Send **one** private message to a commenter using the comment ID. This turns a public "price?" into a DM. | https://developers.facebook.com/documentation/business-messaging/messenger-platform/discovery/private-replies ; https://developers.facebook.com/documentation/instagram-platform/private-replies |
| Time window | Within **7 days** of the comment (IG Live: only during the broadcast). | same |
| Delivery | IG: goes to the inbox if the user follows the account, otherwise to Requests. | same |
| Requirements | App in **Live mode**. **Advanced Access** for comment webhooks. Page/IG business account permissions (`pages_messaging`, `pages_read_engagement`, `instagram_manage_comments`, ...). | same |
| Gotcha | Boosted/ad posts can send **duplicate webhooks**, so deduplicate on the comment ID. | Instagram webhook docs |
| Public reply | `POST /{comment-id}/replies` (IG) or `/{comment-id}/comments` (FB). | Graph API docs |
| Example workflow | n8n community template: webhook → keyword filter → public reply + DM. https://n8n.io/workflows/16300 | community |

**Identity signal for Agent 2:** the Page-scoped ID (PSID) / IG-scoped ID of the commenter links the comment to the Messenger/IG DM thread *deterministically*. To link to **WhatsApp**, you need the token/link or a phone number, which is where probabilistic matching comes in.

## 2. WhatsApp Business Platform (Cloud API)

| Point | Detail | Source |
|---|---|---|
| Pricing model | Since **1 July 2025**: **per-message pricing** for template messages, charged on delivery. It replaced conversation-based pricing. | https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing ; https://developers.facebook.com/docs/whatsapp/pricing/updates-to-pricing |
| Categories | **Marketing** (most expensive), **Utility** (free inside an open customer-service window), **Authentication**. Rates vary by country and volume tier. | same |
| Customer-service window | A user message opens a **24-hour window** in which free-form (non-template) replies are allowed. Outside it, you must use an approved **template**. | WhatsApp docs |
| Templates | Marketing broadcasts need **pre-approved templates** with variables. Agent 1 must fill templates, not send arbitrary text. | WhatsApp docs |
| Opt-in | Businesses must get **opt-in** before messaging users (WhatsApp Business Messaging Policy). *This search didn't return the policy text. Read it at* https://business.whatsapp.com/policy | ⚠️ read directly |
| Third-party pricing explainers | Sinch: https://sinch.com/blog/whatsapp-business-pricing/ ; Zoho: https://help.zoho.com/portal/es/community/topic/whatsapp-pricing-changes-pay-per-message-starting-july-1-2025 | secondary |
| Click-to-WhatsApp | FB/IG ads and posts can carry a `wa.me/<number>?text=<prefilled>` link. **Put the campaign token in the prefilled text** to get a deterministic cross-channel match. | wa.me docs |

**Design implications:**
- **Reference token idea:** `https://wa.me/9477XXXXXXX?text=Hi%20I%27m%20interested%20in%20%23SL24A7`. When the user taps it, the first WhatsApp message contains `#SL24A7`, so Agent 2 gets an exact match to the FB campaign or comment.
- Cost control: prefer replies inside the 24-hour window. Only send marketing templates to opted-in, high-propensity customers (a bandit or propensity filter).

## 3. Email

| Option | Notes |
|---|---|
| SMTP / transactional providers (Amazon SES, SendGrid, Mailgun, Brevo) | Tracking pixels and **UTM-tagged links per recipient** give a deterministic identity token (`?cid=<hash>`). |
| Deliverability | SPF, DKIM, DMARC. Since 2024, Gmail and Yahoo require bulk senders to provide one-click unsubscribe (RFC 8058). ⚠️ verify the current rules. |
| Inbound replies | Inbound parse webhooks (SendGrid Inbound Parse, SES receiving) → Agent 2. |

## 4. Development risks and mitigations
- **Meta app review / business verification** can take weeks. Apply early, and build **mock channel adapters** (a common interface: `send()`, `on_message()`) so the agents don't depend on API approval.
- Use the **WhatsApp Cloud API test number** and Facebook **test pages** during development.
