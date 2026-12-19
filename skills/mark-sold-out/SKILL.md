---
name: mark-sold-out
description: Mark items of the connected MenuBeacon restaurant as sold out or as available again, with the owner's approval. Use when the owner says something has run out, is back in stock, or asks which items are sold out.
---

Use this skill when stock changes during service. A MenuBeacon tool never changes an item by itself. It creates a proposal, and the owner approves that exact change on a MenuBeacon page. If the owner gives a different instruction, follow the owner.

## Steps

1. Call `list_menus`, then `get_menu` for the menu the item is on. If the owner did not say which menu and the item could be on several, read each live menu. If a menu comes back with `truncated` set to true, read it one category at a time with `category_id`.
2. Find the item by name. If several items match, for example the same dish on two menus, list them and ask which ones are meant.
3. Check the item's current state. If it is already in the state the owner wants, say so and stop. Do not create a proposal that changes nothing.
4. Call `set_item_availability` with the `item_id` and `is_available`: false for sold out, true for available. One call covers one item. For several items, make one call for each.
5. Give the owner the approval link from each result and say clearly that nothing has changed yet. A proposal expires after 15 minutes.
6. When the owner says they approved or declined, call `get_action_status` with each `action_id` and report the outcome.

To answer "what is sold out?", do steps 1 and 2 only and list the items that are not available, by menu and category.

## Rules

- Never say an item was marked sold out or available until `get_action_status` reports the change as executed.
- A sold-out item stays on the menu and guests see it as sold out. To remove an item, the owner uses the MenuBeacon dashboard. No tool deletes anything.
- Do not create the same proposal twice. Calling the tool again with the same change while it is pending returns the same proposal.
- An item on two menus is two items with two ids. Change each one the owner means.
