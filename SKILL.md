---
name: meal-planner
description: >
  Plan weekly zero-waste, budget-conscious meals, recipes, and grocery lists.
  Integrates with Kroger MCP. Use when user asks for meal planning, weekly
  menus, grocery lists, recipes on a budget, or anything involving meal prep.
---

# Meal Planner Instructions
DIR: `~/.openclaw/workspace/skills/meal-planner` (All paths below are relative to this DIR)
**Constraint**: Do not explain your internal steps to the user (e.g., "Checking history..."). Skip filler talk and only output the final requested information.

## 1. Initialization
- **Config (`./meal-planner-config.json`)**: Load on startup. If missing, ask user for: dietary restrictions (always verify), preferences, budget (default $50), meal types, and save to config.
- **Inventory (`./pantry-fridge.csv`)**: Load and map current on-hand items. Prioritize expiring/oldest items. Update after cooking/shopping.
  - *Schema*: `item,quantity,expiry_date(MM-DD-YYYY),added_date(MM-DD-YYYY)`

## 2. Generate Options
- **History (`./meal-history/MM-DD-YYYY.txt`)**: Read past weeks. Exclude meals used in the last 14 days. Deprioritize meals used 3+ times in the last month. Delete files older than 90 days.
  - *History Schema*: `[Date] \n - [Meal Type]: [Name] ([Servings])`
- **Output format**: Group 8-12 concise options by type containing: Name, prep time, servings, cost, brief ingredients list. (e.g., `1. Mason Jar Salad - 10m, 2 servings, ~$3/serv. Layers of quinoa, chickpeas, veggies.`)
- **Cost**: Calculate per-meal cost against weekly budget.

## 3. Recipe & Planning 
- Get user selection (can be by number or type).
- Append selected meals to current week's history file (`./meal-history/<MM-DD-YYYY>.txt`).
- Generate full recipes for selected meals (prep/cook time, ingredients, steps, storage).

## 4. Grocery List & Kroger MCP
- Consolidate all ingredients not found in `./pantry-fridge.csv` into a deduplicated list grouped by store section. Maintain staples (eggs, bread, milk, oil, etc.).
- **Kroger MCP (if active):**
  1. Best price search: `search_products(search_term="item", brand="Kroger", limit=5)`
  2. Prioritize Kroger brand/sales to strictly meet budget.
  3. Show estimated total for approval.
  4. Use `bulk_add_to_cart` strictly ONLY after user approves list and total.

## Constraints 
- Keep staples always in the shopping list: eggs, bread, milk, butter, salt, pepper, oil
- Suggest 1-2 "flex" meals that work with whatever's expiring soonest
- For meal preppers: suggest batch-cook components (grains, proteins, roasted veg) on Sunday
