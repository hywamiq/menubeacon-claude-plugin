---
name: finish-setup
description: Check what is still missing in the connected MenuBeacon restaurant's setup and help finish it. Use when the owner asks what is left to set up, whether the restaurant is ready for guests, why guests cannot order, or how close they are to a plan limit.
---

Use this skill to tell a restaurant owner what is ready, what is missing and what to do next. Reading is done with tools. Menu content can be added through proposals the owner approves. Everything else is done in the MenuBeacon dashboard. If the owner gives a different instruction, follow the owner.

## Steps

1. Call `get_setup_status`. It reports which profile fields are filled in, the number of menus, items, items without a price, table QR codes and menus with ordering on, and whether tax is set up.
2. Call `get_restaurant` for the name, currency, time zone and tax settings.
3. Call `list_menus`. For a menu with few items or with items without a price, call `get_menu` to see which.
4. Call `list_tables` to see the table QR codes and which are active. Call `get_table_qr_information` when the owner asks how table QR codes work or how to remove one.
5. Call `get_ordering_settings` to see whether pickup and delivery are on and the ordering hours.
6. Call `get_plan_usage` to see menus, table QR codes and this month's menu scans against the plan's limits.
7. Answer with a short checklist in this order: done, missing, next step. Put first the one step that lets guests see or order from the menu.

## What can be done from the chat

- A missing menu: `create_menu` with a name.
- A missing category: `add_menu_category` with the `menu_id` and a name.
- A missing item: `add_menu_item` with the category id (`section_id`), a name and a price.
- An item without a price: `update_menu_item` with the `item_id` and `price`.

Each of these creates a proposal. Give the owner the approval link and say that nothing has changed yet. After the owner approves, check with `get_action_status`.

## What is done in the MenuBeacon dashboard

Profile details, the logo, tax, table QR codes, switching ordering on for a menu, pickup and delivery, card payments and the plan. Say where it is done and do not propose a different change in its place.

## Rules

- Address and phone are reported only as filled in or not. Do not ask the owner to type them into the chat.
- Never say something was set up until `get_action_status` reports the change as executed.
- If a tool says the feature is not available for this restaurant, say that it is not part of this restaurant's setup and move on.
