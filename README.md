# MenuBeacon

![MenuBeacon](assets/icon.png)

Ask Claude about your own restaurant in MenuBeacon, and propose menu changes that you approve in MenuBeacon.

MenuBeacon is a QR menu, ordering and payments service for restaurants. This plugin connects Claude to your MenuBeacon account. It is for restaurant owners. Guests are not involved.

## What it does

- Reads your restaurant's profile and setup checklist.
- Reads your menus, categories, items and prices.
- Reads the orders of a day or one order, and sales and best sellers for a date range.
- Reads busy hours, kitchen wait times, orders per table, the order forecast for the next seven days, and guests' thumbs up and down per dish.
- Reads item options, the menu schedule, pickup and delivery settings, and how much of your plan is used.
- Reads your tables and explains how table QR codes are managed.
- Proposes menu changes: a new menu, a category, an item, a change to an item, sold out or available, or several price changes at once.

A proposal changes nothing by itself. Claude gives you a link to a MenuBeacon page that shows the exact change. The change is made only when you approve it on that page, signed in to MenuBeacon. A proposal expires after 15 minutes.

The plugin does not take orders, take payments, issue refunds or delete anything.

## What is in the plugin

- A connector to the MenuBeacon server at mcp.menubeacon.com, with 27 tools: 21 that only read, and 6 that create a proposal for you to approve.
- Seven skills: morning check, review orders, weekly review, finish setup, mark sold out, add menu items and change menu prices.

The plugin holds no code, only settings and written instructions for Claude.

## What you need

- A MenuBeacon owner account with a verified email. Staff accounts cannot connect.
- A restaurant on the Pro plan.

## Use it

1. Add the plugin, then connect MenuBeacon under Connectors on the plugin's page.
2. Sign in to MenuBeacon, choose one restaurant, and agree to what Claude may read and propose.
3. Ask in a chat. For example:
   - What were my sales for the last 30 days?
   - Show me today's orders and what is still unpaid.
   - Raise every price in the Drinks category by 5%.

Each connection covers one restaurant. You can disconnect at any time in MenuBeacon under Settings, Connected apps.

## Data

The plugin sends your requests to the MenuBeacon server at mcp.menubeacon.com, and you sign in at app.menubeacon.com. Nothing is sent anywhere else. The tools return data about the restaurant you chose: its profile and tax settings, plan usage, menus, prices and item options, the menu schedule, pickup and delivery settings, orders (status, payment status, type, table, totals, and the items on an order with the options chosen), sales figures, order timing and kitchen wait, the order forecast, guests' thumbs up and down per dish, and tables. They never return guest names, guest phone numbers, guest emails, guest notes, payment methods or card details. Anthropic sees what you type and what the tools return to the conversation, under its own privacy policy.

## Privacy policy

https://menubeacon.com/privacy

## Support

Email support@menubeacon.com or see https://menubeacon.com/support.

## Publisher

Webteqno LTD, company number 12884834, Kemp House, City Road, London, United Kingdom.

## License

MIT. See the LICENSE file. The license covers the files in this plugin. It does not cover the MenuBeacon service.
