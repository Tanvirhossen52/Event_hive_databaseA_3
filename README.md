# EventHive — PostgreSQL Assignment (Batch 8 · Assignment 3)

Relational database design, SQL reporting queries, and viva notes for **EventHive**, an event management and ticket booking system modeled in **PostgreSQL**.

---

## Entity Relationship Diagram (ERD)
link https://drawsql.app/teams/tanvir-evan/diagrams/evenhive
![EventHive ERD](./erd.png)

### Tables, Keys & Rules
* **Users**
  * Columns: `id` (`SERIAL`, PK), `name` (`VARCHAR`, `NOT NULL`), `email` (`VARCHAR`, `UNIQUE`, `NOT NULL`), `password` (`TEXT`, `NOT NULL`), `role` (`ENUM`: `'attendee'` | `'organizer'`, default `'attendee'`), `created_at` (`TIMESTAMPTZ`, `NOT NULL`, default `NOW()`), `updated_at` (`TIMESTAMPTZ`, `NOT NULL`, default `NOW()`).
  * Rule: Both roles can book tickets, but an `organizer` can only book tickets for events organized by someone else.
* **Events**
  * Columns: `id` (`SERIAL`, PK), `organizer_id` (`INT`, FK -> `users.id`, `NOT NULL`), `title` (`VARCHAR`, `NOT NULL`), `description` (`TEXT`, `NOT NULL`), `date` (`TIMESTAMPTZ`, `NOT NULL`), `category` (`VARCHAR`, `NOT NULL`), `location` (`VARCHAR`, `NOT NULL`), `total_seats` (`INT`, `NOT NULL`, `CHECK (total_seats > 0)`), `available_seats` (`INT`, `NOT NULL`, `CHECK (available_seats >= 0 AND available_seats <= total_seats)`), `price` (`DECIMAL(10,2)`, `NOT NULL`, `CHECK (price >= 0)`), `created_at` (`TIMESTAMPTZ`, `NOT NULL`, default `NOW()`), `updated_at` (`TIMESTAMPTZ`, `NOT NULL`, default `NOW()`).
  * Rule: Multiple events can share the same `title`; all seats start available (`available_seats = total_seats`).
* **Bookings**
  * Columns: `id` (`SERIAL`, PK), `event_id` (`INT`, FK -> `events.id`, `NOT NULL`), `attendee_id` (`INT`, FK -> `users.id`, `NOT NULL`), `tickets_booked` (`INT`, `NOT NULL`, `CHECK (tickets_booked > 0)`), `total_price` (`DECIMAL(10,2)`, `NOT NULL`, `CHECK (total_price >= 0)`), `status` (`ENUM`: `'confirmed'` | `'cancelled'`, default `'confirmed'`), `created_at` (`TIMESTAMPTZ`, `NOT NULL`, default `NOW()`), `updated_at` (`TIMESTAMPTZ`, `NOT NULL`, default `NOW()`).
  * Rule: A user can book the same event more than once. Confirmed bookings reduce `available_seats` (rejected if seats are insufficient); cancelling a booking restores `available_seats`, preserves booking history, and excludes the booking from ticket sales and revenue. `total_price` locks in `tickets_booked * price` at booking time.
* **Timestamps**
  * All three tables have primary key `id` and automatically populated `created_at` and `updated_at` timestamps, with `updated_at` refreshed whenever a row changes.

### Relationships & Cardinality
* **User organizes events (`1:N` / `N:1`):** An organizer can run zero or more events (`users.id` to `events.organizer_id`); each event belongs to one organizer.
* **User makes bookings (`1:N` / `N:1`):** A user can make zero or more bookings (`users.id` to `bookings.attendee_id`); each booking belongs to one user.
* **Event receives bookings (`1:N` / `N:1`):** An event can receive zero or more bookings (`events.id` to `bookings.event_id`); each booking is for one event.
* **Attendance (`M:N` via `bookings`):** Users attend many events and events have many attendees through `bookings`, separate from the organizer relationship.
### vivo vedio link
1.https://drive.google.com/file/d/1VAG-Si-LhREMsSLj36FJPJvbHHRJFfxe/view?usp=drivesdk
2.https://drive.google.com/file/d/1zeuc3DS2FAg7AYgnUP3R3gMqrcRVDOIe/view?usp=drivesdk
3.https://drive.google.com/file/d/1SKu8twLzJrV0wKjZKRiYIJoZQj_hUC5P/view?usp=drivesdk
4.https://drive.google.com/file/d/1MoJ0eNFULUj9D-VJfvoSLAP3W0tZVCS3/view?usp=drivesdk

---

## SQL Queries (`queries.sql`)

### Query 1 · Booking History
```sql
SELECT
  b.id AS booking_id,
  u.name AS attendee_name,
  e.id AS event_id,
  e.title AS event_title,
  b.tickets_booked,
  b.total_price,
  b.status
FROM
  bookings AS b
  INNER JOIN users AS u ON b.attendee_id = u.id
  INNER JOIN events AS e ON b.event_id = e.id
ORDER BY
  b.id ASC;

 Query 2 · Events with No Booking History
  SELECT
  e.id AS event_id,
  e.title,
  e.category
FROM
  events e
WHERE
  NOT EXISTS (
    SELECT
      1
    FROM
      bookings b
    WHERE
      b.event_id = e.id
  )
ORDER BY
  e.id ASC;

 
 Query 3 · Available Tech Events SELECT

  e.id AS event_id,
  e.title,
  e.available_seats,
  e.price
FROM
  events e
WHERE
  e.category = 'tech'
  AND available_seats > 0
  AND date >= '2027-02-01 09:00:00+06'
ORDER BY
  e.date ASC,
  e.id ASC;
  Query 4 · Ticket Sales and Revenue
  SELECT
  e.id AS event_id,
  e.title,
  count(b.id) AS confirmed_bookings,
  sum(b.tickets_booked) AS tickets_sold,
  sum(b.total_price) AS revenue
FROM
  events e
  INNER JOIN bookings b ON e.id = b.event_id
WHERE
  b.status = 'confirmed'
GROUP BY
  e.id,
  e.title
HAVING
  count(b.id) > 2
ORDER BY
  revenue DESC,
  e.id ASC;
