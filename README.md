# EventHive — Database Design & SQL Queries

This repository contains the database design and the four PostgreSQL reports for the **EventHive** event-booking platform (Batch 8, Assignment 3).

## About EventHive

EventHive lets users discover events, reserve one or more tickets in a single booking, and cancel a booking later if they can no longer attend. Each event is run by an organizer, and an organizer gets two reports about their events: which events have never been booked, and how much revenue the most popular events have earned. Cancelled bookings keep their place in the history but are left out of ticket sales and revenue, and every cancelled booking returns its seats to the event.

## Tables and relationships

### `users`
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

### `events`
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

### `bookings`
Stores each reservation of one or more tickets by one user for one event.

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

### Relationships

| Relationship | Cardinality | Meaning |
| --- | --- | --- |
| `users` organizes `events` | 1:N / N:1 | One organizer (user) can run zero or more events; each event has exactly one organizer. |
| `users` makes `bookings` | 1:N / N:1 | One user can make zero or more bookings; each booking belongs to exactly one user. |
| `events` receives `bookings` | 1:N / N:1 | One event can have zero or more bookings; each booking is for exactly one event. |

Attendance is **many-to-many** between users and events. It is resolved through the `bookings` table using the "user makes bookings" and "event receives bookings" relationships. The "user organizes events" relationship is separate from attendance.

## Files

- `queries.sql` — the four PostgreSQL reports: booking history, events with no booking history, available tech events, and ticket sales and revenue.
