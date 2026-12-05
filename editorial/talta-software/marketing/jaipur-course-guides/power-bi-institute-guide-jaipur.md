---
title: "Evaluating a Power BI Course in Jaipur With a Delivery Report"
description: "Build a small Power BI delivery report to compare Jaipur training. Calculate a weighted on-time rate and check totals, cancellations and empty selections."
slug: power-bi-institute-guide-jaipur
---

# Evaluating a Power BI Course in Jaipur With a Delivery Report

A fictional Jaipur delivery desk wants one number for its weekly review. Route A completed two deliveries and both arrived on time. Route B completed eight and four arrived on time. A dashboard shows 75 percent. Before choosing a Power BI course, ask a trainer to let you investigate that number in a demo file.

## Decide what one row represents

Create ten rows, each representing one completed delivery. Give each a delivery ID, route, promised date and actual date. Mark a delivery on time when its actual date is on or before its promised date. Add an eleventh row for a cancelled order with no actual date. Agree that cancellations are outside the completed-delivery denominator. Keeping that definition beside the report helps the next person reproduce it.

## Check a matrix by hand

Put route on the rows. Count completed deliveries and on-time completed deliveries as separate measures. Divide the second measure by the first with DAX DIVIDE. Route A should show 2/2 and route B 4/8. The total should show 6/10, or 60 percent. Averaging the two displayed percentages gives 75 percent because it gives a two-delivery route the same weight as an eight-delivery route.

Select route B in a slicer. The total should now read 50 percent. Select only cancelled orders and inspect the denominator. If it is zero, show a blank rate and a clear count of zero completed deliveries. A displayed zero percent would suggest a set of completed deliveries that all arrived late.

## Put one change through the report

Move one late delivery on route B to its promised date. After refreshing, the B rate should become 5/8 and the combined rate 7/10. Ask a classmate to repeat the change using only your metric definition. In a Jaipur course discussion, request feedback on the model relationships if either result stays fixed under a slicer. A screenshot can show the final numbers, while a small test file lets a reviewer explain how each number changed.

[More Talta course comparison guides](README.md)
