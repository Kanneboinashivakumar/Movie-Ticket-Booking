# CineWave – Movie Ticket Booking System

A case-management application built on the Pega Platform that automates movie ticket booking end-to-end — replacing manual, email-based booking with a trackable digital workflow covering request intake, seat availability, pricing, customer approval, ticket issuance, and confirmation.

## Problem

CineWave Entertainment manages ticket bookings across multiple theatres and locations. That process was handled manually through emails and offline systems, causing delays, poor visibility into booking status, and inconsistent customer communication.

This application solves that by giving CineWave a structured digital case for every booking — one that:

- Lets customers submit ticket requests directly
- Checks seat availability automatically before a booking proceeds
- Calculates total cost without manual pricing work
- Captures a clear customer confirmation before finalizing a booking
- Tracks every booking's status from request to resolution
- Notifies customers automatically once a booking is confirmed

## Case Flow

```mermaid
flowchart TD
    A[Customer submits request<br/>Movie, Show Date/Time, Tickets] --> B{Availability Stage}
    B --> C[Check Seat Availability]
    C --> D[Calculate Total Cost<br/>Ticket Price × Number of Tickets]
    D --> E{Approval Stage}
    E -->|Confirmed| F[Booking Execution Stage]
    E -->|Cancelled| G[Resolved – Cancelled]
    F --> H[Allocate Seat Numbers<br/>Generate Ticket ID]
    H --> I{Show Type?}
    I -->|Premium| J[Route to PremiumShowQueue]
    I -->|Standard| K[Route to StandardShowQueue]
    J --> L[Resolved – Confirmed]
    K --> L
    L --> M[Automated Email Confirmation<br/>Case ID, Movie, Seats, Total Cost]
```

## Features

| Area | What it does |
|---|---|
| **Request intake** | Single-screen form capturing Customer Name, Customer Email, Movie Name, Show Type, Show Date, Show Time, and Number of Tickets. |
| **Seat availability** | Available Seats Count is captured, and Seat Availability Status (Available / Not Available) is derived automatically against the requested ticket count. |
| **Cost calculation** | Total Cost is a live calculated field — Ticket Price × Number of Tickets — recalculating automatically with no manual entry. |
| **Customer approval** | A dedicated approval step captures Booking Status (Confirm / Cancel) and branches the case accordingly. |
| **Booking execution** | Generates a unique Ticket ID and Seat Numbers, and sets Booking Confirmation Status on the case. |
| **Automated notification** | An email correspondence rule fires on case resolution, pulling in live case data — Case ID, Movie Name, Show Date/Time, Seat Numbers, Total Cost. |
| **SLA** | Goal of 1 day / Deadline of 2 days from case creation, with automatic priority escalation if either is missed. |
| **Smart routing** | Bookings route automatically to `PremiumShowQueue` or `StandardShowQueue` based on Show Type — no manual triage. |

## Case Lifecycle

```
Initial Request → Availability → Approval → Booking Execution → Resolved
```

## Data Model

- **Movie Ticket Request** (case type) — the primary case driving the booking lifecycle
- **Movie** — Movie Name, Genre
- **Show** — Show Date, Show Time, Show Type, Seat Capacity

## Built With

**Pega Platform** — App Studio (case design, calculated properties, SLAs, correspondence rules, business-logic routing), scaffolded initially via Pega Blueprint and extended manually.

## Screenshots

*(Add screenshots of the app studio flow, live case, and confirmation email here)*

## Full Write-Up

Detailed submission with screenshots and design notes: [`MovieTicket_ShivaKumar_Kanneboina.docx`](./MovieTicket_ShivaKumar_Kanneboina.docx)
