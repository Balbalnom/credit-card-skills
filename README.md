# Credit Card Skills

Agent skills for credit-card rewards planning, card matching, application sequencing, Chase 5/24-aware strategy, monthly benefit reminders, and card-linked discount discovery.

> This project is for educational and informational purposes only. It is not financial, legal, tax, or credit repair advice. Credit-card offers and issuer rules change often; agents using this skill should verify current public sources.

The plugins and skills work in both Claude Code and Codex. Their reference files include dated rules, and both skills re-verify any rule more than 100 days old before relying on it.

## How It Is Packaged

Both tools install the same plugin folders and read the same `SKILL.md` files. Each tool has its own marketplace file:

- `.claude-plugin/marketplace.json` is the Claude Code marketplace. `npx plugins add` reads it too.
- `.agents/plugins/marketplace.json` is the Codex marketplace.

Each plugin folder, `plugins/credit-card-rewards/` and `plugins/credit-card-discounts/`, contains:

- `plugin.json`: general plugin manifest.
- `.codex-plugin/plugin.json`: Codex plugin manifest.
- `skills/`: the bundled skill, with its `SKILL.md`, `references/`, and `agents/openai.yaml` (Codex display settings).

## Install In Claude Code

Add the marketplace, then install one or both plugins:

```text
/plugin marketplace add Balbalnom/credit-card-skills
/plugin install credit-card-rewards@credit-card-skills
/plugin install credit-card-discounts@credit-card-skills
```

To update, refresh the marketplace and then each installed plugin from your terminal:

```bash
claude plugin marketplace update credit-card-skills
claude plugin update credit-card-rewards@credit-card-skills
claude plugin update credit-card-discounts@credit-card-skills
```

Restart Claude Code to apply the update.

## Install In Codex

### Install With `npx plugins add`

```bash
npx plugins add Balbalnom/credit-card-skills
```

Install only this plugin:

```bash
npx plugins add Balbalnom/credit-card-skills --plugin credit-card-rewards
```

Install only the discount finder plugin:

```bash
npx plugins add Balbalnom/credit-card-skills --plugin credit-card-discounts
```

That command does not install a bare `SKILL.md` directly. It reads `.claude-plugin/marketplace.json`, downloads the selected plugin from `plugins/`, then exposes the bundled skill from that plugin's `skills/` directory.

For installers that support direct skill installation:

```bash
npx skills add Balbalnom/credit-card-skills
```

### Codex App

1. Open the Codex plugin directory.
2. Add or select the marketplace for this repository after it is published.
3. Install `credit-card-rewards` or `credit-card-discounts`.
4. Start a new thread and invoke the plugin or its bundled skill.

### Codex CLI

Open Codex and use the plugin browser:

```bash
codex
/plugins
```

In the plugin browser, select the marketplace for this repository, open the plugin you want, and install it.

## Manual Local Marketplace (Codex)

For local testing before publishing, clone this repo and keep the marketplace file at `.agents/plugins/marketplace.json`:

```bash
git clone https://github.com/Balbalnom/credit-card-skills.git
cd credit-card-skills
codex
/plugins
```

The marketplace entries point to `./plugins/credit-card-rewards` and `./plugins/credit-card-discounts`, each containing a `.codex-plugin/plugin.json` manifest and bundled skills.

## Manual Skill Install

If you only want the skill without plugin packaging, clone this repo and copy it into your tool's skills folder:

```bash
git clone https://github.com/Balbalnom/credit-card-skills.git
cd credit-card-skills
```

Claude Code:

```bash
mkdir -p ~/.claude/skills
cp -R plugins/credit-card-rewards/skills/credit-card-rewards-planner ~/.claude/skills/
cp -R plugins/credit-card-discounts/skills/card-linked-discount-finder ~/.claude/skills/
```

Codex:

```bash
mkdir -p ~/.agents/skills
cp -R plugins/credit-card-rewards/skills/credit-card-rewards-planner ~/.agents/skills/
cp -R plugins/credit-card-discounts/skills/card-linked-discount-finder ~/.agents/skills/
```

Start a new session so the tool loads the skill metadata. For local authoring, Codex can also read skill folders from `.agents/skills` in a repo.

## Test Without Installing

You can reference the skill folder directly from a local checkout. The `$skill-name` form here and in the example prompts is Codex syntax. In Claude Code, describe the task in plain words, or type `/credit-card-rewards:credit-card-rewards-planner` or `/credit-card-discounts:card-linked-discount-finder` once the plugins are installed.

```text
Use $credit-card-rewards-planner at /path/to/credit-card-skills/plugins/credit-card-rewards/skills/credit-card-rewards-planner to build a Chase 5/24-aware card application path.
```

```text
Use $card-linked-discount-finder at /path/to/credit-card-skills/plugins/credit-card-discounts/skills/card-linked-discount-finder to find stackable discounts for a Nike purchase.
```

## Available Plugins

### Credit Card Rewards (`credit-card-rewards`)

Research current credit-card offers, compare rewards and welcome bonuses, build Chase 5/24-aware application paths, and design benefit reminder workflows.

It also includes:

- A sourced, dated table of welcome-bonus and application-velocity rules for major US issuers.
- Checks for transfer ratios, partner removals, and card refreshes that treat new and existing cardholders differently.
- Reminders based on how each credit resets: calendar year, cardmember anniversary, or statement cycle.
- Answers about which card or points in your current wallet to use.

| Skill                         | Description                                                                                                                                |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `credit-card-rewards-planner` | Finds and compares rewards cards, travel cards, airline/hotel cards, 0% APR cards, usage benefits, welcome bonuses, and application paths. |

### Credit Card Discounts (`credit-card-discounts`)

Find card-linked offers, issuer discounts, shopping portal deals, merchant promotions, coupon compatibility, and stackable savings for planned purchases.

It also includes a sourced, dated table of how the main issuer offer programs and shopping portals work: how to activate, whether they stack, when credits post, and what voids them.

Useful trigger phrases include: discount, coupon, promo code, cash back, shopping portal, Rakuten, TopCashback, Capital One Shopping, Amex Offers, Chase Offers, Citi Merchant Offers, BankAmeriDeals, statement credit, card-linked offer, best card for a brand, which card should I use, stack discounts, and find offers for my cards.

| Skill                         | Description                                                                                                                          |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `card-linked-discount-finder` | Matches cards and desired brands in both directions: best discounts for a brand, or best brands/offers for a user's current cards. |

## Example Prompts

```text
Use $credit-card-rewards-planner to compare the highest current welcome-bonus credit cards for someone who spends $4,000 per month.
```

```text
Use $credit-card-rewards-planner to find a zero-interest credit card for a large upcoming purchase and explain the tradeoffs.
```

```text
Use $credit-card-rewards-planner to create monthly reminders for my current card credits, annual fees, and bonus deadlines.
```

```text
Use $card-linked-discount-finder to find the best discounts for a purchase at Apple using my Chase, Amex, and Capital One cards.
```

```text
Use $card-linked-discount-finder to list brands where my current credit cards may have targeted or public offers this month.
```

## Repository Structure

```text
.
├── .agents/
│   └── plugins/
│       └── marketplace.json
├── .claude-plugin/
│   └── marketplace.json
├── docs/
│   └── refresh-check.md
├── plugins/
│   ├── credit-card-rewards/
│   │   ├── .codex-plugin/
│   │   │   └── plugin.json
│   │   ├── plugin.json
│   │   └── skills/
│   │       └── credit-card-rewards-planner/
│   │           ├── SKILL.md
│   │           ├── agents/openai.yaml
│   │           └── references/
│   └── credit-card-discounts/
│       ├── .codex-plugin/
│       │   └── plugin.json
│       ├── plugin.json
│       └── skills/
│           └── card-linked-discount-finder/
│               ├── SKILL.md
│               ├── agents/openai.yaml
│               └── references/
└── README.md
```

`docs/refresh-check.md` has the instructions for a scheduled Claude agent that re-checks the dated rules every 3 months and opens a pull request.
