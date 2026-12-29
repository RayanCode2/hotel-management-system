# e-Hotels: Hotel Management System

A web application to search, book and manage hotel rooms across several chains. Guests look for a room and reserve it, front-desk staff handle check-ins, and administrators manage the catalogue.

Built with **Java (JSP)**, **JDBC**, **PostgreSQL** and **Apache Tomcat** for a university database course.

> The interface is in French.

## Features

**Guests**
- Search by city, chain, dates, number of guests, star rating, maximum price and minimum room size
- See only rooms that are free for the chosen dates
- Book a room, with a second availability check before the reservation is saved

**Employees**
- Sign in to a specific hotel and see its reservations
- Check a guest in against a reservation, recording the employee responsible
- Register walk-in guests, with date-conflict detection
- Cancel a reservation, keeping a copy in the archive

**Administrators**
- Add and delete chains, hotels and rooms
- Foreign keys block the deletion of records that are still in use

## Architecture

```mermaid
flowchart LR
    B[Browser<br/>HTML, CSS, JavaScript] -->|HTTP| T[Apache Tomcat<br/>JSP pages]
    T -->|JDBC| P[(PostgreSQL)]
```

| File | Role |
|---|---|
| `index.html` | Search form with date validation |
| `recherche.jsp` | Search results |
| `reservation.jsp` | Booking form and confirmation |
| `employe.jsp` | Front desk: reservations, check-in, walk-ins, cancellations |
| `admin.jsp` | Management of chains, hotels and rooms |
| `db.jspf` | Database connection, configured by environment variables |
| `database.sql` | Full dump: schema, functions, views, indexes and sample data |

The JSP pages and `index.html` are in `Projet_eHotels/`.

## Database design

```mermaid
erDiagram
    hotel_chain ||--o{ hotel : owns
    hotel ||--o{ hotel_room : contains
    hotel ||--o{ employee : employs
    employee |o--o{ hotel : manages
    user ||--o{ employee : "is"
    customer ||--o{ reservation : makes
    employee |o--o{ reservation : "checks in"
```

There are eight tables: the seven above and `reservation_archive`, which stores past reservations independently so that history survives deletions.

**Integrity**
- Primary and foreign keys link the core tables.
- Deleting a customer deletes their reservations (`ON DELETE CASCADE`).
- Deleting an employee keeps the reservations they handled and clears the reference (`ON DELETE SET NULL`).
- `CHECK (end_date > start_date)` rejects invalid stays.

**Indexes** (B-tree)

| Index | Purpose |
|---|---|
| `idx_hotel_city` | Filter hotels by city |
| `idx_hotel_room_price` | Filter rooms by budget |
| `idx_reservation_dates` | Detect date conflicts |
| `idx_employee_role` | List managers and receptionists |

**Views**

| View | Result |
|---|---|
| `vue_capacite_totale_hotel` | Total guest capacity of each hotel |
| `vue_chambres_dispo_par_zone` | Number of unoccupied rooms per city |

**Sample data:** 5 chains, 8 hotels, 80 rooms and 56 employees in six Canadian cities.

## Getting started

**Requirements:** PostgreSQL (the dump was made with version 18), Apache Tomcat 9 or later, and a JDK supported by your Tomcat version.

1. **Clone the repository**

   ```bash
   git clone https://github.com/RayanCode2/hotel-management-system.git
   cd hotel-management-system
   ```

2. **Load the database.** The application connects to the default `postgres` database on port 5432.

   ```bash
   psql -U postgres -d postgres -f database.sql
   ```

   Use `psql` rather than the pgAdmin Query Tool, which cannot run the `COPY ... FROM stdin` blocks in the dump. On PostgreSQL 16 or earlier, the `transaction_timeout` error can be ignored.

3. **Provide the database password** through an environment variable, in the terminal that will start Tomcat.

   ```bash
   export EHOTELS_DB_PASSWORD="your-password"
   ```

   `EHOTELS_DB_URL` and `EHOTELS_DB_USER` are optional. They default to `jdbc:postgresql://localhost:5432/postgres` and `postgres`.

4. **Deploy to Tomcat**

   ```bash
   cp -r Projet_eHotels "$CATALINA_HOME/webapps/"
   cp Projet_eHotels/WEB_INF/lib/postgresql-42.7.10.jar "$CATALINA_HOME/lib/"
   ```

5. **Start Tomcat** with `"$CATALINA_HOME/bin/startup.sh"` and open <http://localhost:8080/Projet_eHotels/index.html>.

## Known limitations

This is a course project meant to run locally, not a production system.

- The staff and admin passwords are hard-coded in the JSP files.
- Some queries are built by concatenating request parameters, which allows SQL injection. They should all use prepared statements.
- Cancellations and deletions run through GET links and have no CSRF protection.
- The search excludes booked rooms by room number only, so a booking in one hotel can hide the same room number in another.
- The functions `check_reservation_dates()` and `archive_deleted_reservation()` are defined, but the dump attaches no trigger to them. The `CHECK` constraint validates dates and the JSP pages do the archiving.

**Next steps:** store hashed passwords in the database, separate the SQL from the pages with servlets and a data-access layer, and add automated tests.

## Author

Rayan Adan Ali
