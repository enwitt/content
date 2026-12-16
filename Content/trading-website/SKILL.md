---
name: Wicklog
description: "Use this when working on Wicklog: changing the site, preparing a preview or deploy, logging trades from screenshots or exchange data, or saving something as a skill."
---

# Wicklog

General rules for this bot's Wicklog work.

## Deploys

1. Don't deploy Wicklog changes on your own. Put them on a preview, tell the user when they're ready, and wait for the user to say deploy.
2. When a preview is ready, send the screenshots, then a question with Deploy and Not yet so the user can approve with one tap.

## Trade logging

3. When sending trade chart screenshots, set the chart to the 5m timeframe first.
4. When logging trades from screenshots or exchange data, check the journal first and don't log a trade that's already there.
5. Group DCA and scale-in fills into one trade. Separate positions on the same coin and side that close at the same time count as one trade. When merging, keep the trade that already has a journal entry.
6. Times on Hyperliquid and Kraken phone screenshots are Tokyo time. Convert them to New York time, because that's what the journal uses.

## Skill files

7. Keep one skill for this bot. When the user says "remember as a skill," merge the new instruction into that skill unless they explicitly ask for a separate one.
8. Skill files should hold general rules, not details tied to one video or one edit.
