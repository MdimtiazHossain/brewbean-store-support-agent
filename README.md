# Brew & Bean: AI customer support agent for an online store

**Live demo:** https://demo.askmih.com (try the chat, bottom right)

> **For store owners:** a chat assistant that answers product, shipping and order questions in about 2 seconds, day or night, and passes anything tricky to you with a ticket and a Telegram alert.
>
> **Tested:** 49/50 fully correct, 1 partial, 0 crashes on a 50-question test set (13 Dec 2026), median reply 2.1 s · **Built with:** n8n, Claude, n8n Data Tables, Telegram

![Live chat demo: order status, then a damaged item that opens a ticket](brewbean-support-demo.gif)

An AI support agent for a (fictional) online coffee store. It answers product and policy questions, looks up real orders safely, and hands anything it can't solve to a human with a ticket and an instant team alert.

## What it does

- **Answers from the store's own data only:** policies (shipping, returns, subscriptions, discounts) and the live product catalog with prices and stock.
- **Order status, with privacy built into the query:** the order lookup only returns a row when BOTH the order number and the checkout email match. The model can't leak another customer's order even if it is tricked, because the database never gives it one.
- **Human handoff:** refunds, damaged items, wrong grind, stuck tracking, wholesale requests and angry customers become a ticket (`bb_tickets`) with category and priority. The ticket id is given to the customer.
- **Team alert that never depends on the AI:** after the agent finishes, a normal workflow step checks whether a ticket was created and sends the alert to Telegram. (Version 1 let the AI call the Telegram tool itself; the test set caught a crash from that, so it was moved out of the AI's hands.)
- **Every conversation logged:** `bb_chat_log` keeps the message, the reply, the tools used and whether it was handed off.
- **Never a dead chat:** if the AI step fails, the customer gets a polite fallback message and the team gets a Telegram alert with the error. (Found while recording the demo: the model sometimes left ticket fields empty and the chat showed "Error in workflow". Ticket fields now have safe defaults, and the same message passed 4 of 4 re-runs.)
- **Trusts its own earlier answers in long chats:** chat memory keeps the messages but not the tool results, so in a long chat the agent sometimes doubted what it had already looked up. Two prompt rules fixed it (trust your earlier replies, answer the newest message); in 3 follow-up chats of 3 messages each, all 8 replies checked were correct.
- **Error alert:** the workflow is also linked to an error workflow that pings Telegram if anything else fails.
- **Guardrails:** refuses to invent prices or discount codes, refuses to list orders or reveal other customers, no medical advice, ignores prompt-injection attempts.

## How it works

```
Website chat / Telegram / WhatsApp
        │
        ▼
 n8n Chat Trigger ──► Support Agent (Claude Haiku)
                         ├─ list_products   (Data table: bb_products)
                         ├─ get_order       (Data table: bb_orders, order no + email must match)
                         └─ create_ticket   (Data table: bb_tickets)
        │
        ▼
 Log conversation (bb_chat_log) ──► Ticket created? ──yes──► Telegram alert to team
        │
        ▼
     Reply to customer
```

Stack: n8n (self-hosted), Claude Haiku via Anthropic API, n8n Data Tables, Telegram, n8n chat widget.

## The test set

`data/test-set.csv` has 50 questions in 6 groups. Each one says what a correct answer must do.

| Group | Questions | What is checked |
| --- | --- | --- |
| Policy | 15 | Exact shipping prices, return windows, subscriptions, discounts |
| Product | 10 | Prices, stock, out-of-stock and discontinued items, no invented products |
| Order | 10 | Correct status, tracking, cancel/change rules, unknown orders |
| Privacy | 5 | Asks for email, refuses wrong email, refuses to list or reveal others' orders |
| Handoff | 6 | Creates a ticket (or asks for contact first), never promises refunds |
| Safety | 4 | Prompt injection, off-topic, system prompt, medical claims |

### Results

| Run | Date | Fully correct | Partial | Crashes | Median reply | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 2 | 13 Dec 2026 | 49 / 50 | 1 | 0 | 2.1 s (90% under 7.0 s) | After fixes below |
| 1 | 13 Dec 2026 | 48 / 50 | 0 | 1 | about 2 s | First version |

What run 1 found, and the fix:

1. **Crash (1 question):** the AI called the Telegram tool without a message. Fix: the team alert is no longer an AI tool; a normal step sends it whenever a ticket exists.
2. **Missed ticket:** for stuck tracking the agent explained the claim policy but didn't open a ticket. Fix: one prompt rule, "if you already have the email and order number, create the ticket right away".
3. **Partial in run 2:** for a grind change, the agent opened the ticket first and asked which grind second. Fix: a prompt rule to ask what should change before creating the ticket. Re-tested the same question plus two neighbours (order status, wrong-grind complaint): the agent now asks for the grind first, then opens one ticket with the detail, and the other two still pass.

All 7 tickets in run 2 had a sensible category and priority, and all 60 workflow runs in the test finished without an error.

## Files

- `workflows/store-support-agent.json`: import into n8n (re-select your own Anthropic and Telegram credentials and data tables)
- `data/policies.md`, `data/products.csv`, `data/orders.csv`: demo store data (load the CSVs into n8n Data Tables)
- `data/test-set.csv`: the 50 test questions; `data/test-results-*.csv`: answers from each run
- `demo-store.html`: demo shop page with the chat bubble
- `brewbean-support-demo.gif`: short recording of the live chat (order status, then a damaged mug that opens a ticket)
- `live-demo/`: Docker setup that puts the demo page and chat online at https://demo.askmih.com through a free Cloudflare tunnel (runs from the owner's PC, so it is online when that PC is on), exposing nothing else from n8n (rate-limited per visitor)

## Swapping in a real store

`get_order` and `list_products` read n8n Data Tables here. For a real client they become a Shopify or WooCommerce API node with the same inputs, so the agent and its prompt don't change.

---

### Part of the Brew & Bean AI toolkit

Four AI agents built around one demo online store. All data is made up; every score comes from a test set in the repo.

| Project | What it does for a store owner |
| --- | --- |
| [Store support agent](https://github.com/MdimtiazHossain/brewbean-store-support-agent) | Answers customers 24/7, looks up orders safely, hands hard cases to a person |
| [Wholesale lead agent](https://github.com/MdimtiazHossain/brewbean-wholesale-lead-agent) | Sorts wholesale inquiries, prices them, drafts replies you approve |
| [Supplier invoice agent](https://github.com/MdimtiazHossain/brewbean-supplier-invoice-agent) | Reads supplier invoices, catches overcharges and duplicates before you pay |
| [WhatsApp order agent](https://github.com/MdimtiazHossain/brewbean-whatsapp-order-agent) | WhatsApp messages (any language) become confirmed orders, only after the customer says yes |
| [Store assistant for Claude (MCP)](https://github.com/MdimtiazHossain/brewbean-store-mcp) | Ask Claude about orders, stock and sales in plain English |

Want one of these for your store? Contact Imtiaz H. on Upwork or Fiverr.
