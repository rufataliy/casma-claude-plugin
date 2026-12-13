---
name: order-desk-summary
description: Summarize the order desk for a period (today, this week). Use when the user asks for a summary, report or overview of their purchase orders.
---

# Order desk summary

1. Call `get_order_summary` with the period the user asked for in days (default 7).
2. It counts POs by outcome: drafted automatically, reviewed, waiting for answers, skipped (and why), failed.
3. Report in a few short lines, then a small table of the POs that still need the user
   (waiting for answers, failed).
4. Call `get_customer_mappings` and say how many part numbers and wordings Casma has learned,
   and from which buyers.
5. Offer to go through the open questions (the `review-flagged-lines` skill).
