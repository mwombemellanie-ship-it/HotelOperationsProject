# Hotel Operations Project
A database project designed to manage core hotel operations.

Database Overview
* **Customers** — Guest records (`customer_id`, `first_name`, `last_name`, `email`, `phone_number`, `billing_address`).
* **Rooms** — Room inventory (`room_number`, `floor_number`, `room_type`, `room_description`).
* **Bookings** — Reservation records linking guests to rooms (`booking_id`, `check_in_date`, `check_out_date`, `customer_id`, `room_number`).
* **Paymets** — Payment tracking tied to bookings (`payment_id`, `payment_method`, `total_amount`, `payment_status`, `booking_id`).
* **Food** — Guest food orders (`order_id`, `time_of_order`, `order_status`, `order_type`, `customer_id`).
* **Cleaning** — Housekeeping tasks tied to rooms (`task_id`, `room_number`, `cleaning_type`, `task_type`, `cleaning_status`, `staff_name`).

## SQL Logic & Queries

### Triggers
* `trg_bookings_before_insert` (`BEFORE INSERT` on `Bookings`) — Validates that `check_out_date` is later than `check_in_date` and prevents overlapping reservations on the same `room_number` by raising `SIGNAL SQLSTATE '45000'`.
* `trg_bookings_after_insert` (`AFTER INSERT` on `Bookings`) — Automatically inserts a `'pending'` `'pre-arrival'` / `'room preparation'` row into `Cleaning` for the newly booked room.

### Stored Procedures
* `sp_create_booking(p_customer_id, p_room_number, p_check_in_date, p_check_out_date)` — Inserts a new booking into `Bookings` and returns `LAST_INSERT_ID() AS new_booking_id`.
* `sp_record_payment(p_booking_id, p_payment_method, p_total_amount, p_payment_status)` — Checks for an existing payment for `p_booking_id` (`LIMIT 1`) and either updates that record or inserts a new row into `Payments`.
* `sp_get_customer_summary(p_customer_id)` — Joins `Customers`, `Bookings`, `Rooms`, and `Payments` and includes a subquery counting `Food` orders for the guest.

### Queries & Data Modifications
* **Projections & Formatting:** Customer name aliases (`"First Name"`, `"Last Name"`), full guest names via `CONCAT()`, and uppercase emails via `UPPER()`.
* **Joins:** Bookings joined with customers, rooms, and `LEFT JOIN` to payments; food orders joined with customers (ordered by `time_of_order`); cleaning tasks joined with rooms (ordered by `task_id`).
* **Aggregations & Conditions:** Cleaning counts (`total_tasks`, `completed_tasks`, `open_tasks`) grouped by `room_type` and `cleaning_type`; food order counts grouped by guest and `order_type`; `IF(p.total_amount > 600, 'High', 'Low')` payment tier classification; and `WHERE` filtering for undelivered `'Room Service'` orders.
* **Updates, Deletes & Verification:** Updates cleaning status (`task_id = 2`) and payment status (`booking_id = 13`), deletes food order `order_id = 4`, and runs `SELECT` checks to verify changes.
