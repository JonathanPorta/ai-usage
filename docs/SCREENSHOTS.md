# AI Usage for macOS

[Overview](#menu-bar-overview) · [Tokens](#daily-tokens) · [Resets](#quota-resets) · [All tools](#all-tools) · [Daily breakdown](#daily-breakdown) · [Try it](#try-it-with-sample-data)

These screenshots show the native app with [sample data](design/app/references/).
The two Claude accounts use different [colors](THEMES.md) so you can tell
them apart at a glance.

## Menu bar overview

**Can I start another Codex run?** The five-hour meter still shows 22% left,
but the weekly limit is already at zero. It resets in three days. The next
two cards show how much Grok Build and Claude Code have used.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="design/app/references/popover-overview-success-at-limit-dark.png">
  <img width="420" src="design/app/references/popover-overview-success-at-limit-light.png" alt="Codex has reached its weekly limit. Grok Build has used 18% of its credits and Claude Code has used 65% of its weekly allowance.">
</picture>

## Daily tokens

**Was today unusually busy?** Select **Claude Code → Tokens** in AI Usage
to see input and output by day. The dotted bar is today so far. Switch from
7 to 30 days for a longer comparison.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="design/app/references/theme-detail-provider-tokens-dark.png">
  <img width="420" src="design/app/references/theme-detail-provider-tokens-light.png" alt="Claude Code shows 20% of the five-hour limit used, 65% of the weekly limit used, and seven days of input and output tokens.">
</picture>

## Quota resets

**How quickly am I using my allowance?** Switch to **Quota** to follow a
single limit between resets. Each dashed line marks a reset. The work
account has used 10% of its five-hour limit and 12% of its weekly limit.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="design/app/references/theme-detail-provider-dark.png">
  <img width="420" src="design/app/references/theme-detail-provider-light.png" alt="The Claude work account has used 12% of its weekly limit. The quota chart shows five resets in 24 hours.">
</picture>

## All tools

**Which tools am I actually using?** Open **History → All tools** to compare
daily activity. Today’s 158K Claude tokens include 143K from one account and
15K from work. The chart stacks them, and the table keeps them separate.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="design/app/references/theme-history-all-tools-dark.png">
  <img width="920" src="design/app/references/theme-history-all-tools-light.png" alt="Daily token charts for Codex, Claude Code, Antigravity and Grok Build. Two Claude accounts contribute 143K and 15K tokens today.">
</picture>

## Daily breakdown

**What went into that total?** Select an account in History to see input,
output, and cache reads by day. Here, 123K input tokens plus 20K output
tokens make up today’s 143K. The 1.2M cache reads are counted separately.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="design/app/references/theme-history-provider-dark.png">
  <img width="920" src="design/app/references/theme-history-provider-light.png" alt="Claude Code History shows a 30-day total of 10.9 million tokens, with input, output and cache reads listed by day.">
</picture>

## Try it with sample data

On macOS 14 or later with Python 3.9+ and the Swift build tools installed,
run the following commands to open the app without installing the collector.

```bash
git clone https://github.com/JonathanPorta/ai-usage.git
cd ai-usage
make app-run-sandbox
```

This closes any running copy of AI Usage and rebuilds `.sandbox` in this
checkout. It leaves any installed collector and its data alone.

[Install the collector](../README.md#install) · [Run the menu bar app](../README.md#macos-menu-bar-app)
