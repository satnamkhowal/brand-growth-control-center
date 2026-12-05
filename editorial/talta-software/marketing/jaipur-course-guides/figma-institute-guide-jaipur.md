---
title: "Choosing a Figma Course in Jaipur With a Date Selector Test"
description: "Review a date selector across available, selected and unavailable states. Test long labels and trace a design change from the component to the handoff."
slug: figma-institute-guide-jaipur
---

# Choosing a Figma Course in Jaipur With a Date Selector Test

A customer sees a date highlighted in a prototype and assumes a booking is confirmed. The design team meant only that the date was selected. Bring this problem to a Figma course demo and ask to build the smallest interaction that makes the difference visible.

## Build a selector with a separate confirmation step

Start with three dates. Make the first available, the second selected and the third unavailable. Keep the booking action below them. Selecting the first date should clear the previous selection. Confirmation belongs on the next screen after the booking action. Ask a classmate to point to the booked date before they press that action. If they believe a booking already exists, revise the copy or visual hierarchy.

## Trace a change through the component

Create a date-cell component with variants for the three states. Use an instance for each date and override its label. Change the shared corner radius and check each variant and each instance. A cell that keeps the old radius gives you a specific design file to inspect: is that variant styled separately, is there an override, or was the instance detached? Record which cause you actually found.

Replace a short label with “Wednesday, 30 September” and narrow the frame. Decide whether the component wraps or grows, then check that the booking action remains visible. Add a second cue for the selected state, such as a checkmark and descriptive text, so a reader can distinguish it without relying on colour alone.

## Hand over a decision a developer can implement

Give a reviewer the starting frame, the unavailable-date rule and the expected confirmation screen. Ask them to describe what should happen if the selected slot becomes unavailable before confirmation. Capture their answer as a new state and test the revised flow with a fresh participant. When comparing Jaipur courses, ask to see how a mentor comments on the component and whether learners get to submit a second version.

[Browse the Talta Software course guide collection](README.md)
