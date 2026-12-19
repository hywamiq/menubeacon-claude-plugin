---
name: morning-check
description: Give the owner of the connected MenuBeacon restaurant a short start-of-day picture. Use when the owner asks what to expect today, how yesterday went, what needs attention before opening, or asks for a morning check or daily briefing.
---

Use this skill to tell a restaurant owner, in under a minute of reading, how yesterday went and what needs attention today. Every tool it uses only reads data. If the owner gives a different instruction, follow the owner.

## Steps

1. Call `get_order_summary` with no `date` to read the restaurant's own today. The result names that day. Work out yesterday from it and call `get_order_summary` again with yesterday as `date` (`YYYY-MM-DD`).
2. Call `get_order_forecast` to read how many orders are expected today and on the days after it.
3. Call `get_recent_orders` with `status` set to `awaiting_payment` to see unpaid orders from the last 90 days.
4. Call `list_menus`, then `get_menu` for each live menu, and note the items that are sold out or have no price. If a menu comes back with `truncated` set to true, say that only part of it was checked.
5. Answer in this order, in a few short lines:
   - Yesterday: orders, the split by status, the value and what is unpaid.
   - Today so far: orders and anything still open.
   - Expected today: the forecast number for today, and the busiest of the coming days.
   - Needs attention: unpaid orders, sold-out items that may be back in stock, items without a price.

## Rules

- Report amounts per currency. Never add amounts in different currencies together.
- The forecast is an estimate from past orders. Say "expected" or "about", never promise a number.
- If `get_order_forecast` says the feature is not available for this restaurant, leave that part out and say so in one line.
- Do not suggest a change unless the data shows a reason. If the owner wants an item marked available again, use the `mark-sold-out` skill or `set_item_availability`.
- The tools never return guest names, phone numbers, emails or payment methods. Do not guess them.
- If a tool says the account must be connected, ask the owner to connect MenuBeacon and try again.
