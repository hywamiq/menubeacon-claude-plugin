---
name: weekly-review
description: Review a week or a month of the connected MenuBeacon restaurant: sales against the period before, best sellers, busy hours, kitchen wait, tables and dish ratings. Use when the owner asks how the week or month went, wants a business review, or asks what to improve.
---

Use this skill to give a restaurant owner an honest review of one period and at most three things to act on. Every tool it uses only reads data. If the owner gives a different instruction, follow the owner.

## Steps

1. Work out the period. With none named, use the last 7 full days of the restaurant: call `get_sales_summary` with no dates first to learn the restaurant's own today, then use the 7 days before it. Dates are `YYYY-MM-DD`. A range can cover at most 366 days.
2. Call `get_sales_summary` for the period and again for the period of the same length just before it. Compare orders and sales per currency.
3. Call `get_top_items` for the period. Each item comes with its trend against the period before.
4. Call `get_order_metrics` for the period to read orders by hour and by weekday, the average food wait and the slowest items.
5. Call `get_table_metrics` for the period if the restaurant uses table QR codes, to see which tables bring orders.
6. Call `get_guest_feedback` to read thumbs up and thumbs down per dish.
7. Answer in this order:
   - The headline: orders and sales against the period before, per currency, as a plain difference and a percentage.
   - What sold: the top items and any clear riser or faller.
   - When: the busiest hours and weekdays, and the quiet ones.
   - Kitchen: the average wait, how many orders went over the target, the slowest items.
   - Guests' ratings: the best and worst rated dishes.
   - At most three suggestions, each tied to a number you just reported.

## Rules

- Report amounts per currency. Never add amounts in different currencies together.
- The sales summary counts orders placed. Best sellers and table figures count only orders with money collected. Say so when the two do not match, instead of treating it as an error.
- Dish ratings cover the whole time since the restaurant started, not the chosen period. Best and worst rated list only dishes with at least 5 ratings. Say so.
- With few orders in the period, say that the numbers are too small to show a trend. Do not invent one.
- A suggestion is advice. To change a price or mark an item sold out, create a proposal with the matching tool and let the owner approve it in MenuBeacon.
- If a tool says the feature is not available for this restaurant, leave that part out and say so in one line.
- The tools never return guest names, phone numbers, emails or payment methods. Do not guess them.
