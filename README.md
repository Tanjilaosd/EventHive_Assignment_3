# EventHive — Database Design & SQL Queries

PostgreSQL database project for the **EventHive** event-booking platform (Batch 8, Assignment 3). This is a student submission built on the EventHive topic, following the assigned demo submission layout.

## Project Overview

EventHive lets users discover events, reserve one or more tickets in a single booking, and cancel a booking later if they can no longer attend. Each event is run by an organizer, and an organizer gets two reports about their events: which events have never been booked, and how much revenue the most popular events have earned.

The project shows relational design (primary keys, foreign keys, constraints) together with the four core SQL query types: joins, existence checks, filtering and grouping.

## Design Considerations

- The database has three tables: `users`, `events` and `bookings`.
- One user can organize many events, and one user can make many bookings. One event can receive many bookings.
- Attendance is many-to-many between users and events, resolved through the `bookings` table. The organizer relationship is separate from attendance.
- An organizer may book tickets only for events run by another user.
- Roles and booking statuses use CHECK constraints instead of ENUM types, so the allowed values are easy to change later.
- A booking keeps its `total_price` as it was at booking time. A later change to an event's price does not change old bookings.
- A confirmed booking reduces the event's `available_seats` by `tickets_booked`, and cancelling it restores those seats. Free seats always stay between zero and `total_seats`.
- Cancelled bookings stay in the history but are left out of ticket sales and revenue.
- Passwords are stored as hashes, never as plain text.
- Every table has `created_at` and `updated_at` timestamps that fill in automatically.
- SQL keywords are written in UPPERCASE and every table has a short alias to keep the queries readable.

## Database Tables

### Users Table

Stores every account that can use the platform.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `BIGINT GENERATED ALWAYS AS IDENTITY` | Primary key |
| `name` | `VARCHAR(100)` | Required |
| `email` | `VARCHAR(254)` | Required, unique |
| `password` | `TEXT` | Required, stores a hashed password |
| `role` | `VARCHAR(10)` | Required, default `'attendee'`, allowed values: `attendee`, `organizer` |
| `created_at` | `TIMESTAMPTZ` | Required, set automatically |
| `updated_at` | `TIMESTAMPTZ` | Required, set automatically and refreshed on every update |

Both roles can book tickets. An organizer may only book tickets for events run by another user.

### Events Table

Stores the events that users can book.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `BIGINT GENERATED ALWAYS AS IDENTITY` | Primary key |
| `title` | `VARCHAR(150)` | Required; titles may repeat |
| `description` | `TEXT` | Required |
| `category` | `VARCHAR(50)` | Required (for example `tech`, `music`, `workshop`) |
| `date` | `TIMESTAMPTZ` | Required; event date and time |
| `location` | `VARCHAR(150)` | Required |
| `total_seats` | `INTEGER` | Required, must be greater than 0 |
| `available_seats` | `INTEGER` | Required, must be between 0 and `total_seats`, starts equal to `total_seats` |
| `price` | `NUMERIC(10,2)` | Required, default `0.00`, must be 0 or greater |
| `organizer_id` | `BIGINT` | Required, foreign key to `users.id` |
| `created_at` | `TIMESTAMPTZ` | Required, set automatically |
| `updated_at` | `TIMESTAMPTZ` | Required, set automatically and refreshed on every update |

### Bookings Table

Stores each reservation of one or more tickets by one user for one event. It links users and events.

| Column | Type | Notes |
| --- | --- | --- |
| `id` | `BIGINT GENERATED ALWAYS AS IDENTITY` | Primary key |
| `event_id` | `BIGINT` | Required, foreign key to `events.id` |
| `attendee_id` | `BIGINT` | Required, foreign key to `users.id` |
| `tickets_booked` | `INTEGER` | Required, must be 1 or greater |
| `total_price` | `NUMERIC(10,2)` | Required, must be 0 or greater; equals ticket count × price at booking time |
| `status` | `VARCHAR(10)` | Required, default `'confirmed'`, allowed values: `confirmed`, `cancelled` |
| `created_at` | `TIMESTAMPTZ` | Required, set automatically |
| `updated_at` | `TIMESTAMPTZ` | Required, set automatically and refreshed on every update |

A confirmed booking reduces the event's `available_seats` by `tickets_booked`, and cancelling it restores those seats. A user can book the same event more than once. `total_price` is fixed when the booking is created, so a later change to the event's price does not change earlier totals.

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
| --- | --- | --- | --- |
| Users → Events | 1:N | N:1 | One organizer (user) can run zero or more events. Each event has exactly one organizer. |
| Users → Bookings | 1:N | N:1 | One user can make zero or more bookings. Each booking belongs to exactly one user. |
| Events → Bookings | 1:N | N:1 | One event can have zero or more bookings. Each booking is for exactly one event. |
| Users ↔ Events | M:N | M:N | A user can book many events and an event can be booked by many users. The `bookings` table sits in the middle and holds the extra data such as ticket count, total price and status. |

Attendance is **many-to-many** between users and events. It is resolved through the `bookings` table using the "users make bookings" and "events receive bookings" relationships. The "users organize events" relationship is separate from attendance.

## ERD

[Open the EventHive ERD diagram (draw.io, Google Drive)](https://drive.google.com/file/d/1qkW0XbxSAe14fp5ic7lptWZ7K6cwSg5t/view?usp=sharing)

The diagram shows the three tables with PostgreSQL data types, primary keys (PK), foreign keys (FK), required (`NOT NULL`), `UNIQUE`, `DEFAULT` and `CHECK` rules, and every relationship labelled with its cardinality (`1` / `N`) at both ends. Connectors are labelled **organizes** (users 1 → N events), **makes** (users 1 → N bookings) and **receives** (events 1 → N bookings). Attendance is many-to-many between users and events, resolved through the `bookings` table.

## queries.sql Explanation

All four queries are written in the `queries.sql` file, in order, and each one is labelled with a comment.

### Query 1: INNER JOIN

**Requirement:**
Show every booking with the attendee's name and the event's title, oldest booking first.

**Explanation:**
The `bookings` table is joined to `users` through `attendee_id` and to `events` through `event_id`, both with INNER JOIN.
Every booking has a valid user and a valid event because of the foreign keys, so no booking is lost.
Confirmed and cancelled bookings both appear, and `ORDER BY b.id` gives the required order.

### Query 2: NOT EXISTS

**Requirement:**
Find events that have never been booked.

**Explanation:**
For each event, the inner SELECT looks for any row in `bookings` that points to it.
NOT EXISTS keeps the event only when that search finds nothing.
An event whose only booking was cancelled still has booking history, so it is not listed.

### Query 3: WHERE

**Requirement:**
List tech events from 1 February 2027 onward that still have a free seat.

**Explanation:**
Three conditions are joined with AND: the category is `tech`, the event date is on or after `2027-02-01 09:00:00+06`, and `available_seats` is above zero.
A tech event with no free seat is filtered out.
The result is sorted by event date, then by event ID.

### Query 4: GROUP BY and HAVING

**Requirement:**
Find events with more than two confirmed bookings and show how many confirmed bookings, tickets sold and revenue each has earned.

**Explanation:**
WHERE removes cancelled bookings before the grouping happens, because WHERE filters rows.
GROUP BY event ID and title makes one group per event, which keeps two events with the same title separate.
HAVING then removes groups with two or fewer confirmed bookings, because HAVING filters groups after COUNT and SUM are calculated.
The result is sorted by revenue (highest first), then by event ID.

## Key Features

- Clean three-table design with proper keys and constraints
- Booking price snapshot stored at booking time
- Cancelled bookings kept in history but excluded from sales and revenue
- PostgreSQL-compatible queries using INNER JOIN, NOT EXISTS, WHERE, GROUP BY, HAVING, COUNT and SUM

## Viva Video

Video submission link: [assignment 3 — Viva Video (Google Drive)](https://drive.google.com/drive/folders/1L1wcF9gY8n2aCKhbzs0hArvGXoMq6Un-?usp=sharing)

## Files

- `README.md` — project overview, database design, table relationships, query explanations, and links to the ERD and viva video.
- `queries.sql` — the four PostgreSQL reports: booking history, events with no booking history, available tech events, and ticket sales and revenue.
- ERD diagram — [EventHive ERD (draw.io, Google Drive)](https://drive.google.com/file/d/1qkW0XbxSAe14fp5ic7lptWZ7K6cwSg5t/view?usp=sharing). The diagram is hosted on Google Drive and is not stored in the repository.

## Conclusion

EventHive shows how a simple event-booking platform can be modelled with three related tables and queried with joins, existence checks, filters and grouped reports.
