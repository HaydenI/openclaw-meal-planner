# OpenClaw Meal Planner Skill

A highly-optimized, token-friendly meal planning skill for the [OpenClaw](https://github.com/openclaw) agent framework. 

This skill turns your AI agent into a zero-waste, budget-conscious meal planner. It tracks your current pantry inventory, remembers your past meals to avoid repetition, and integrates directly with the Kroger MCP to find the best prices and automatically build your weekly shopping cart.

## Features

- **Zero-Waste Planning**: Reads your `pantry-fridge.csv` to prioritize meals that use up expiring ingredients before suggesting new ones.
- **Budget Conscious**: Calculates per-meal cost and strictly adheres to your configurable weekly budget.
- **Kroger MCP Integration**: Automatically searches for the best prices, prioritizes Kroger brand/sale items, and uses `bulk_add_to_cart` once you approve the list.
- **Smart History Tracking**: Avoids suggesting meals you've eaten in the last 14 days or had more than 3 times in a month.
- **Token Optimized**: Built with condensed schemas and declarative constraints to minimize token usage while maintaining strict adherence to logic.

## Installation

1. Clone or copy this directory into your OpenClaw skills folder:
   ```bash
   cd ~/.openclaw/workspace/skills/
   git clone https://github.com/HaydenI/openclaw-meal-planner.git meal-planner
   ```
2. (Optional) Ensure the Kroger MCP is configured and active in your OpenClaw environment to enable automated grocery cart building.

## File Structure

- `SKILL.md` - The core instruction file loaded by the OpenClaw agent.
- `meal-planner-config.json` - Your saved user preferences (budget, diet, restrictions). The agent will ask and populate this on first run if it's missing.
- `pantry-fridge.csv` - Tracks your on-hand items using a simple `item, quantity, expiry_date, added_date` format.
- `meal-history/` - A directory where the agent stores past weekly meal plans (`MM-DD-YYYY.txt`) to avoid repetitive suggestions.

## Usage

Simply ask OpenClaw:
- *"Plan my meals for the week."*
- *"I have $75. What's a good protein-focused meal plan for the next 5 days?"*
- *"What can I make for dinner using what's already in my fridge?"*
- *"Build my grocery list and add it to my Kroger cart."*

## Configuration

You can manually edit `meal-planner-config.json` at any time to adjust your settings:
```json
{
  "dietary_preferences": "Protein Focused",
  "dietary_restrictions": [],
  "weekly_budget": "75 USD",
  "meal_type_preference": "30-min dinners, fast lunches, flavorful",
  "week_start_day": "Sunday",
  "last_updated": "2026-04-23"
}
```

## Contributing

Pull requests are welcome! If you have ideas on how to further optimize the prompt logic or add support for additional grocery APIs, feel free to open an issue or submit a PR.
