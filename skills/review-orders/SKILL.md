---
name: review-orders
description: Review a day's orders for the connected MenuBeacon restaurant. Use when the owner asks how today is going, which orders came in, what is still open or unpaid, or wants a recap of one day.
---

Use this skill to give a restaurant owner a short, accurate picture of one day's orders. It uses the MenuBeacon tools `get_order_summary` and `get_recent_orders`. Both only read data. If the owner gives a different instruction, follow the owner.

## Steps

1. Work out the day. If the owner names no day, leave `date` out: the tools then use the restaurant's own today. For a named day, pass `date` as `YYYY-MM-DD`.
2. Call `get_order_summary` for that day. It returns the number of orders by status, the order value and the unpaid value per currency, and how many orders from the last 90 days still await payment.
3. If the owner wants to see single orders, call `get_recent_orders` for the same day. It returns up to 20 orders, newest first, with status, payment status, order type, table, total and currency. Use the `status` filter when it helps:
   - `open` for orders still in the kitchen
   - `completed` for finished orders
   - `awaiting_payment` for unpaid orders from the last 90 days (this filter ignores `date`)
4. Answer in this order: how many orders, the split by status, the total value, what is unpaid, then any orders that need attention (open or unpaid) with their type, table and total.

## Rules

- Report amounts per currency. Never add amounts in different currencies together.
- Say so when a list was cut at 20 orders. Do not present 20 as the full count: the count comes from `get_order_summary`.
- The tools never return guest names, phone numbers, emails or payment methods. Do not guess them.
- These tools cannot change, cancel or refund an order. If the owner asks for that, say it is done in the MenuBeacon dashboard.
- For a week, a month or any longer period, use `get_sales_summary` and `get_top_items` instead. A range can cover at most 366 days.
- If a tool says the account must be connected, ask the owner to connect MenuBeacon and try again.
