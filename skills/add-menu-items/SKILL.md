---
name: add-menu-items
description: Add a menu, categories and items to the connected MenuBeacon restaurant from a list the owner gives, with the owner's approval of each change. Use when the owner wants to add new dishes, a new section or a new menu, or pastes a list of items with prices.
---

Use this skill to turn a list of dishes into menu changes. A MenuBeacon tool never changes a menu by itself. It creates a proposal, and the owner approves that exact change on a MenuBeacon page. If the owner gives a different instruction, follow the owner.

## Steps

1. Call `get_restaurant` to learn the currency. A price is a plain number in that currency, without a symbol.
2. Call `list_menus` to find the menu. If the owner wants a new menu, call `create_menu` with its name, give the owner the approval link, and wait until `get_action_status` reports it as executed before going on. Then call `list_menus` again for the new `menu_id`.
3. Call `get_menu` to read the categories and their ids, and the items already there.
4. For a category that does not exist yet, call `add_menu_category` with the `menu_id` and the name. Wait for the owner's approval, then read the menu again for the new category id.
5. Before adding items, show the owner the list you are about to propose: category, name, price and description. Ask about anything unclear, such as a missing price or a dish that is already on the menu.
6. Call `add_menu_item` once for each item, with `section_id` (the category id from `get_menu`), `name` and `price`. Add `description`, `dietary_tags` and `allergens` only when the owner gave them.
7. Give the owner the approval links and say clearly that nothing has changed yet. A proposal expires after 15 minutes, so for a long list work in groups of about ten items.
8. When the owner says they approved, call `get_action_status` for each `action_id` and report what was added and what was not.

## Rules

- Never say an item was added until `get_action_status` reports the change as executed.
- Do not invent a price, a description, an allergen or a dietary tag. An allergen list is the owner's statement to guests: use only what the owner gave, and leave it empty otherwise.
- Do not add an item that is already in that category under the same name. Ask whether the owner wants to change the existing one, and use `update_menu_item` for that.
- Sizes, extras and add-ons are options of an item. `get_item_options` shows the ones an item has. They are added and changed in the MenuBeacon dashboard, not through these tools.
- Photos are added in the MenuBeacon dashboard.
- There is no tool that deletes an item, a category or a menu.
