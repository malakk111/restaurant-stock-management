# Restaurant stock management with n8n

An n8n workflow that takes restaurant orders, tracks their status and deducts ingredients from stock. Google Sheets stores the data, and two Telegram bots handle restocking and the kitchen.

## How it works

```mermaid
flowchart TD
    A[Stock bot: Burger 20] --> B[Find item in Stock] --> C[Add quantity] --> D[Reply with new total]
    E[Order form] --> F[Get next order number] --> G[Save order as In Kitchen]
    F --> H[Notify kitchen on Telegram]
    G --> I[Increase order number]
    J[Orders bot: 4 done or 4 cancel] --> K{Status}
    K -->|cancel| L{Stock already deducted?}
    L -->|yes| M[Refuse: order is ready]
    L -->|no| N[Mark order cancelled]
    K -->|done| O{Order cancelled?}
    O -->|yes| P[Refuse: order was cancelled]
    O -->|no| Q[Mark order done] --> R{Stock already deducted?}
    R -->|yes| S[Say it was deducted before]
    R -->|no| T[Read recipe and deduct ingredients] --> U[Confirm on Telegram]
```

| Flow | Trigger | What to send |
|---|---|---|
| Restock | Stock bot | Item name, then a whole number: `Burger 20` |
| New order | n8n form | Name, mobile, menu item and quantity |
| Order status | Orders bot | Order number, then status: `4 done` or `4 cancel` |

A finished order is marked `stock_updated`, so sending `done` twice does not deduct stock twice.

## Google Sheet

Create one spreadsheet with these four tabs. Two column names and one tab name end with a space, and the workflow expects it.

| Tab | Columns |
|---|---|
| `Stock` | `id`, `Item`, `number`, `unit` |
| `NewOrders` | `Date`, `Item`, `Quantity`, `CustomerName `, `MobileNumber`, `Status`, `Order Number `, `stock_updated` |
| `LastNumber` | `LastNumber`, with the first order number in row 2 |
| `RecipeSheet ` | `menu_item`, `ingredient`, `qty_per_unit` |

Each `RecipeSheet ` row is one ingredient of one menu item. Ingredient names must match `Item` in the `Stock` tab exactly.

## Setup

1. Create two Telegram bots with [@BotFather](https://t.me/BotFather): one for stock, one for orders.
2. In n8n, import [`workflow.json`](workflow.json).
3. Add your Google Sheets credential to every Google Sheets node.
4. Add the stock bot credential to `Telegram Trigger` and `Send a text message`, and the orders bot credential to the other Telegram nodes.
5. Replace `YOUR_GOOGLE_SHEET_ID` in every Google Sheets node, and `YOUR_TELEGRAM_CHAT_ID` in `Send a text message1`.
6. Activate the workflow.

Credentials, sheet IDs and chat IDs were removed from this file.

## Known limits

- The bots do not check who is messaging them. Restrict the Telegram triggers to your own chat IDs before real use.
- Stock can go below zero, because orders are not checked against it.
- Item names are case-sensitive when restocking, and an unknown item gets no reply.

## Built with

n8n, Google Sheets, Telegram Bot API, JavaScript
