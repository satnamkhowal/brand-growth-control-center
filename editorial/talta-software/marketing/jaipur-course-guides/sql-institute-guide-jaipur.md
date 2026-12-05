---
title: "Compare SQL Courses in Jaipur With a Payment Reconciliation"
description: "Reconcile three paid orders with four payment events. Check duplicate imports and partial payments, then use the results to compare SQL project feedback."
slug: sql-institute-guide-jaipur
---

# Compare SQL Courses in Jaipur With a Payment Reconciliation

A customer pays ₹600 across two instalments. Another pays ₹600 in one transfer. If a report drops one of those payments because the amounts happen to match, the finance team has to rebuild the numbers by hand. Bring a small version of that problem to a SQL demo in Jaipur.

## Give each payment its own identity

Create orders A, B and C with amounts due of ₹600, ₹600 and ₹300. Enter payment references P1 for A at ₹200, P2 for A at ₹400, P3 for B at ₹600 and P4 for C at ₹100. The orders total ₹1,500. Four payments total ₹1,300, leaving ₹200 on order C. Write the expected balance beside each order before starting the query.

## Change the import without changing the business

Append an exact copy of P2. Your raw file now totals ₹1,700, but the customer still made four payments. Keep the raw rows available. Group by payment reference to identify repeated imports, verify that the order and amount agree, then build one accepted row per reference. If P2 appears against a different order, set it aside for review. Choosing the first value silently would hide a disagreement in the source.

Sum accepted payments by order before joining them to the order table. Ask the trainer to show the intermediate three-row result. Summing the amount due after joining individual payments would count A twice. Using distinct order amounts would create the opposite error by treating A and B as the same ₹600 obligation.

## Compare what a reviewer can reproduce

Add order D for ₹250 without a payment. A complete report now shows ₹450 outstanding. Ask another learner to run your original inputs and the changed case from a blank database. During a Jaipur institute visit, ask whether this kind of second submission receives feedback and whether you can keep the query and its test data in your portfolio.

[Browse the Talta Software course guide collection](README.md)
