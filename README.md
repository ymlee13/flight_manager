# Flight Reservation System

A Python command-line application for managing airline flight reservations, built with Oracle Database. It supports viewing flights, searching multi-leg connections with discounts, booking, and cancellation, with automatic seat management via database triggers.

## Features

- View all available flights
- View details of a specific flight
- Add and delete flights
- Search for direct and connecting flights (1–3 legs) within a maximum travel time
- Book flights for a customer (with automatic connection validation and fare discounts)
- Cancel bookings (automatically restores seat availability)
- Automatic seat limit enforcement via Oracle triggers

## Database Schema

### Tables

- **CUSTOMER**  
  Stores customer information (`Customer_ID`, `Name`, `Nationality`, `Passport_no`).

- **FLIGHT**  
  Stores flight details (`Flight_No`, `Depart`, `Arrive`, `Fare`, `Seat_Limit`, `Source`, `Dest`).  
  Constraints ensure arrival is after departure, source ≠ destination, and non-negative seats.

- **BOOKING**  
  Stores booking records (`Booking_id`, `Num_flight`, `Total_fare`, `Customer_ID`).  
  Number of flights must be between 1 and 3.

- **BOOKING_CONNECT_FLIGHT**  
  Links bookings to flights with connection order (`Booking_id`, `Flight_No`, `Connect_order`).

### Triggers

- `trg_check_seats_before_insert` — Prevents booking a full flight.
- `trg_booking_decrease_seats` — Decreases seat count after a successful booking.
- `trg_cancel_increase_seats` — Restores seat count when a booking is cancelled.

## Prerequisites

- Python 3.8+
- Oracle Database access (via direct connection or SSH tunnel)
- Oracle Instant Client (if required by `oracledb`)

## Installation

1. Clone or download this repository.
2. Install the required Python packages:

```bash
pip install -r requirements.txt
```

`requirements.txt` contains:

```
oracledb
sshtunnel
colorama
pwinput
```

## Database Setup

1. Run the drop script to clean any existing objects (optional):

```sql
@dbdrop.sql
```

2. Run the insert/setup script to create tables, insert sample data, and create triggers:

```sql
@dbinsert.sql
```

Sample data includes 3 customers and 7 flights.

## Configuration

The application connects to the database using either:

- Direct connection, or
- SSH tunnel (recommended when the database is behind a gateway)

You will be prompted for credentials at runtime.  
Alternatively, you can set environment variables:

- `COMP_SSH_USER` / `COMP_SSH_PASS` — SSH tunnel credentials
- `ORACLE_USER` / `ORACLE_PASS` — Oracle database credentials

Default connection targets (defined in `flight_manager.py`):

- SSH Gateway: `faith.comp.hkbu.edu.hk:22`
- Oracle Host: `orasrv1.comp.hkbu.edu.hk:1521`
- Service Name: `pdborcl`

## Usage

Run the application:

```bash
python flight_manager.py
```

### Main Menu

1. **Show all flights** — Display all flights with seats remaining.
2. **Show flight details by number** — Look up a specific flight.
3. **Add a new flight** — Insert a new flight (comma-separated input).
4. **Delete a flight** — Remove a flight by flight number.
5. **Search connections** — Find direct or multi-leg routes between cities.
6. **Book flights** — Book 1–3 connecting flights for a customer.
7. **Cancel booking** — Cancel an existing booking by customer and booking ID.
8. **Quit**

### Booking Discounts

- 1 flight: Full fare
- 2 flights: 10% discount
- 3 flights: 25% discount

### Example Booking Input

```
C01, CX105, CX104
```

## Sample Data

**Customers**

| Customer_ID | Name  | Nationality | Passport_no |
|-------------|-------|-------------|-------------|
| C01         | Alice | CHN         | P1234567    |
| C02         | Bob   | UK          | P1111111    |
| C03         | Cole  | US          | P7654321    |

**Flights** (partial)

| Flight_No | Source    | Dest   | Fare | Seats |
|-----------|-----------|--------|------|-------|
| CX100     | HK        | Tokyo  | 2000 | 3     |
| CX102     | HK        | Beijing| 2000 | 1     |
| CX105     | HK        | New York| 1000| 2     |
| ...       | ...       | ...    | ...  | ...   |

## Notes

- Seat availability is managed automatically by triggers.
- Connection validation ensures destination of one flight matches the source of the next and that departure times are sequential.
- All changes are committed only after successful operations; failures trigger a rollback.
- The program cleans up the SSH tunnel and database connections on exit.

## License

This project is for educational purposes.
