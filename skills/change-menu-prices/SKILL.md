---
name: change-menu-prices
description: Propose menu price changes for the connected MenuBeacon restaurant and have the owner approve them. Use when the owner wants to raise or lower prices, change one item's price, or apply a percentage to a category or a whole menu.
---

Use this skill to change prices safely. A price tool in MenuBeacon never changes a price by itself. It creates a proposal, and the owner approves that exact change on a MenuBeacon page. If the owner gives a different instruction, follow the owner.

## Steps

1. Call `list_menus` to find the menu. If more than one menu could be meant, ask which one.
2. Call `get_menu` with the `menu_id` to read the categories and items with their ids and current prices. For one category, pass `category_id`. If the result has `truncated` set to true, read the menu one category at a time.
3. Tell the owner what you are about to propose: which items, the current price and the new price. If the request is unclear (which items, how much, rounding), ask before proposing.
4. Create the proposal with the tool that fits. A price is a plain number in the restaurant's currency, without a symbol. `percent` is 10 for plus 10% and -5 for minus 5%. One proposal can hold at most 150 items.
   - One item: `update_menu_item` with `item_id` and `price`.
   - Several named items: `bulk_update_prices` with `changes`, a list of `item_id` and `price` pairs.
   - A percentage for one category: `bulk_update_prices` with `percent` and `section_id` (the category id from `get_menu`).
   - A percentage for a whole menu: `bulk_update_prices` with `percent` and `menu_id`.
5. Give the owner the approval link from the result and say clearly that nothing has changed yet. The proposal expires after 15 minutes.
6. When the owner says they approved or declined it, call `get_action_status` with the `action_id` and report the outcome: done, declined, expired or failed.

## Rules

- Never say a price was changed until `get_action_status` reports the change as executed.
- Do not create the same proposal twice. Calling the tool again with the same change while it is pending returns the same proposal.
- After a proposal is approved, a second percentage change applies on top of the first. Check the current prices with `get_menu` before proposing again.
- If any of the listed prices changed between the proposal and the approval, MenuBeacon changes none of them. Read the menu again and make a new proposal.
- There is no tool that deletes an item, a category or a menu. If the owner asks to delete something, say it is done in the MenuBeacon dashboard and do not propose a different change in its place.
