# EventHive — Database Design & SQL Queries (Assignment 3)

## Overview
**EventHive** is an event management and ticket booking platform built with a relational PostgreSQL database. It allows users (organizers and attendees) to manage events, browse available tech/workshop/community events, and book or cancel tickets while tracking seat availability and booking history.

## Database Schema & Table Relationships
The database consists of three core tables: `users`, `events`, and `bookings`.

* **`users`**
  * Stores user account details (`id`, `name`, `email`, `role`, etc.).
  * **Primary Key:** `id`
* **`events`**
  * Stores event details (`id`, `title`, `category`, `date`, `price`, `available_seats`, `organizer_id`, etc.).
  * **Primary Key:** `id`
  * **Relationship (`users` → `events`):** One organizer (`users.id`) can organize many events (`events.organizer_id`) — **1 : Many**.
* **`bookings`**
  * Stores ticket booking records (`id`, `attendee_id`, `event_id`, `tickets_booked`, `total_price`, `status`, etc.).
  * **Primary Key:** `id`
  * **Foreign Keys:**
    * `attendee_id` references `users(id)` — One attendee can make many bookings (**1 : Many**).
    * `event_id` references `events(id)` — One event can have many bookings (**1 : Many**).
  * Together, `bookings` acts as a junction table linking `users` and `events` to represent the **Many : Many** relationship between attendees and events, while preserving booking history (including `cancelled` bookings).

## Files in This Repository
* `README.md` — Project overview and table relationship summary.
* `queries.sql` — Four PostgreSQL queries answering Part 2 of the assignment:
  * **Query 1:** Booking history across all three tables using `INNER JOIN`.
  * **Query 2:** Events with no booking history using `NOT EXISTS`.
  * **Query 3:** Available `tech` events on or after `2027-02-01 09:00:00+06` using `WHERE`, `AND`, and `ORDER BY`.
  * **Query 4:** Ticket sales and revenue for events with more than two confirmed bookings using `WHERE`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`.

## How to Run
1. Load the EventHive schema and sample data into PostgreSQL.
2. Execute the queries in `queries.sql` (tested using PostgreSQL / Beekeeper Studio).