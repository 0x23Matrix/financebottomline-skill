# Finance Bottomline Skill

A Claude Code skill that builds a **personal financial bottomline model** — answering the question most financial planning tools dodge:

> *"If the worst happens, how much do I need to have saved so I don't have to make decisions against my values just because of money?"*

Most FI/retirement calculators show you a smooth, optimistic curve. This skill does the opposite: it pressure-tests your trajectory against a library of bottom-line scenarios (job loss, parental illness, AI-driven income compression, etc.) and finds your **不动摇数字** — the number past which no single shock can derail you.

## What it does

Given your assets, income, expenses, and family context, the skill walks you through 6 stages:

1. **Parameter collection** — A/B/C/D groups (assets / income / expenses / future events). Recommends the *reverse-derivation* method (`after-tax income − asset change = real expense`) over self-reported budgets.
2. **Baseline projection** — 30-year year-by-year simulation with Chinese progressive tax + housing fund; computes FI thresholds at both 4% and 6% withdrawal rates.
3. **Bottomline scenario library** — 17 stress scenarios (light/medium/heavy variants for unemployment, AI income compression, parental medical events, marriage, housing, kids; plus chain scenarios like "buy house × get laid off in same year").
4. **Insurance & allocation health check** — gaps in medical/critical-illness/accident coverage, real weighted return rate vs. model assumption, liquidity buffer adequacy.
5. **xlsx generation** — 4-sheet workbook (Parameters / Baseline / Scenario Comparison / Health Check) the user can re-edit and re-run.
6. **Key insights summary** — the 不动摇数字, the truly dangerous scenarios, the counter-intuitive findings (one-time large expenses rarely matter), and the highest-leverage hedges.

## Core principles

- **Reverse-derivation beats budgeting** — receipts are always incomplete; assets don't lie.
- **Tier scenarios light/medium/heavy** — never pick a single number for "parental medical costs"; the gap between 100k and 300k changes everything.
- **One-time vs. permanent** — buying a house, getting married, having a kid have bounded impact. *Permanent income compression* is the actual killer.
- **Lifestyle inflation trap** — FI threshold = annual expense ÷ 4%. If your spending tracks income, doubling income doesn't speed up FI.
- **The 1.5–2M RMB compounding inflection** — below it, you save your way to FI. Above it, your assets do the work and you can absorb shocks.
- **Real return rate matters** — 2% money market vs. 7% ETF compounds to wildly different outcomes. The model's 6% assumption only holds if your actual allocation matches.

## Installation

This is a Claude Code [slash command skill](https://docs.claude.com/en/docs/claude-code). Drop it into your commands directory:

```bash
# macOS / Linux
mkdir -p ~/.claude/commands
curl -o ~/.claude/commands/bottomline.md \
  https://raw.githubusercontent.com/0x23Matrix/financebottomline-skill/main/bottomline.md
```

Then in any Claude Code session, type:

```
/bottomline
```

The skill will guide you through parameter collection and produce the analysis + xlsx file.

## Trigger phrases

The skill self-activates on phrases like 「构建底线模型」「财务底线」「最坏情况能扛多久」「攒多少钱够」「FI 测算」「财务压力测试」.

## Output

- A 4-sheet xlsx workbook (default: `底线模型.xlsx` in the working directory)
- A markdown summary printed in the conversation: 不动摇数字 / dangerous scenarios / counter-intuitive findings / cheapest hedges / hidden traps

## Caveats

- Tax logic defaults to Chinese mainland (7-bracket progressive + 5险1金 + housing fund). Other jurisdictions need the `calc_tax_*` and `after_tax_income_*` functions swapped.
- Default assumptions (7% income growth, 60万 cap, 6% return rate) are calibrated to a Chinese tier-1 city tech worker context. Adjust them in the Parameters sheet.
- The skill explicitly does *not* model inflation as a separate variable; it surfaces it via the "lifestyle inflation line" instead.

## License

MIT — see [LICENSE](LICENSE).
