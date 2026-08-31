# CineWave – Movie Ticket Booking System

A case-management application built on the Pega Platform that models an end-to-end movie ticket booking workflow — from ticket request to seat allocation and confirmation — using low-code case design, business rules, SLAs, and automated correspondence.

## Overview

CineWave Entertainment needed to move movie ticket bookings off manual email/offline handling and into a trackable, automated workflow. This app models that as a Pega case type with a five-stage lifecycle, validation, cost calculation, an approval gate, and automated notifications.

## Case Lifecycle

```
Initial Request → Availability → Approval → Booking Execution → Resolved
```

## Features

- **Booking request form** — captures Customer Name, Customer Email, Movie Name, Show Type, Show Date, Show Time, Number of Tickets, and Ticket Price in a single step.
- **Seat availability check** — Available Seats Count is captured, and Seat Availability Status is derived automatically (Available / Not Available) based on seats vs. tickets requested.
- **Automatic cost calculation** — Total Cost is a calculated (read-only) field driven by Ticket Price × Number of Tickets, so it can't be entered incorrectly or go stale.
- **Customer approval step** — Booking Status (Confirm / Cancel) branches the case: confirmed bookings continue to execution, cancelled ones resolve without further processing.
- **Booking execution** — generates a Ticket ID and Seat Numbers and sets Booking Confirmation Status on the case.
- **Automated email confirmation** — triggered on case resolution, with live case data (Case ID, Movie Name, Show Date/Time, Seat Numbers, Total Cost) inserted directly into the correspondence.
- **SLA** — Goal of 1 day / Deadline of 2 days from case creation; case urgency/priority increases automatically if either is missed.
- **Conditional routing** — bookings route automatically to `PremiumShowQueue` or `StandardShowQueue` based on Show Type, with no manual triage needed.

## Built With

Pega Platform — App Studio (case design, data model, calculated properties, SLAs, correspondence rules, business-logic routing). Initial scaffold generated via Pega Blueprint, then extended and corrected manually.

## Known Limitations

- Movie and Show are currently modeled as fields on the case rather than fully independent, reusable Data Type objects.
- No dedicated Customer persona/operator is separated from the default operator used for testing.

## Submission Document

Full write-up with screenshots, design rationale, and Q&A: [`MovieTicket_ShivaKumar_Kanneboina.docx`](./MovieTicket_ShivaKumar_Kanneboina.docx)
