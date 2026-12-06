---
title: "Choosing a Backend Course in Jaipur with a Parcel Booking Retry"
description: "Evaluate backend training in Jaipur with a parcel API exercise. Test a lost response, a duplicate booking and two requests arriving together."
slug: backend-development-institute-guide-jaipur
---

# Choosing a Backend Course in Jaipur with a Parcel Booking Retry

A shop assistant books a parcel, waits for a confirmation and sees the screen time out. Should they press Book again? Use that question in a backend development course demo. Give the fictional parcel Jaipur origin PIN 302001, which India Post lists for Jaipur G.P.O. on MI Road. The example simulates a booking locally and requires no customer information or carrier account. [India Post office listing](https://www.indiapost.gov.in/post-office-details-name?officename=Jaipur+G.P.O.)

## Lose the confirmation after saving the booking

Start with an empty bookings table. Have the client generate a request identifier when the assistant first presses Book. Save a booking successfully, then deliberately discard the response in the test client. Before retrying, inspect the table. It should already contain one parcel. Send the same payload with the original identifier and check the booking number in the reply. The number should match the saved row and the row count should remain one.

Change only the parcel weight while keeping the identifier. Agree on a clear conflict response for this case. Returning the previous booking silently would tell the assistant that a heavier parcel had been accepted under the original weight. A genuine second parcel, even one with identical contents, needs a fresh identifier.

## Make the simultaneous case visible

A lookup followed by a separate insert can appear reliable when requests arrive one at a time. In a test, pause two requests after their lookups and then release them together. Both may have seen an empty table. Ask the mentor to demonstrate a database uniqueness constraint scoped to the customer and request identifier, and to handle the losing insert by reading the committed booking. Store the request details needed to detect changed payloads along with that booking.

Count confirmation messages as well as rows. A system can create one parcel and still send two confirmations if every retry starts the notification step. Record the confirmed booking number, database count and notification count for each test. In Talta Software’s comparison exercise, the strongest portfolio submission is a short trace that another learner can rerun and explain, including precisely when the first response went missing.

[Read the companion frontend course exercise](frontend-development-institute-guide-jaipur.md).
