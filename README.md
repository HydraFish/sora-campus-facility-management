<p align="center">
  <img src="public/images/brand/sora-icon.png" alt="SORA logo" width="96">
</p>

<h1 align="center">SORA</h1>
<p align="center"><strong>Campus Facility Reservation and Maintenance Reporting System</strong></p>

SORA is a web application for reserving campus facilities and reporting maintenance issues in one place. Visitors can browse facilities and available time slots. Registered users can request reservations and submit reports, while staff and administrators manage approvals, facility conditions, and follow-up work.

The system covers classrooms, halls, laboratories, sports fields, and equipment.

> Developed as a midterm web project for the **Specialized Platform Development (PPK)** course, 2026.

## What it does

- **Facility discovery:** Browse and filter facilities by type, location, and capacity; check availability in 30-minute slots.
- **Reservations:** Request consecutive time slots, view request status and history, and cancel eligible bookings. Staff approve or reject requests and can make emergency cancellations with a reason.
- **Maintenance reports:** Submit a category, description, and photo; follow the report through its status changes. Staff record resolutions and mark facilities under repair.
- **Administration:** Verify accounts, manage users and facilities, and view occupancy, equipment usage, and maintenance summaries with CSV export.
- **Role-based access:** Separate experiences for visitors, registered users, staff, and administrators.

## User roles

| Role | Main access |
| --- | --- |
| Visitor | Browse facilities and public availability without signing in. |
| User | Request and cancel their own reservations, report issues, and track their requests. |
| Staff | Process reservations and reports, handle emergency cancellations, and update facility conditions. |
| Administrator | Manage accounts, faculties, buildings, and facilities; review and export reports. |

Self-registered user accounts require administrator approval before they can sign in. Staff accounts are created by an administrator.

## Reservation rules

- Operating hours are **07:00–20:00 WIB**, in **30-minute slots**. Start and end times must align with those slots on the same date.
- Maximum booking duration depends on the facility type. Consecutive bookings by the same user count as one sequence.
- Pending requests do not block a slot. Schedule conflicts are checked in a database transaction when staff approve a request.
- Users may cancel their own reservation up to **two hours** before its start. Staff can cancel in an emergency with a reason.
- Facilities under repair or marked inactive cannot receive new requests or approvals.

## Technology

| Area | Stack |
| --- | --- |
| Backend | PHP 8.2+, Laravel, MVC, Eloquent ORM |
| Views | Blade, HTML, CSS, vanilla JavaScript, Bootstrap 5 via CDN |
| Database | MySQL or MariaDB; Laravel migrations and seeders |
| Authentication | Laravel sessions and bcrypt password hashes |
| Interactions | `fetch`-based AJAX |
| Tests | PHPUnit and Node test runner |

The application does not require npm or a frontend build step.

## Project structure

```text
app/                 Controllers, middleware, requests, models, services
bootstrap/           Application bootstrap
config/              Application and database configuration
database/            Migrations and seeders
lang/id/             Indonesian validation messages
public/              CSS, JavaScript, and brand assets
resources/views/     Blade templates
routes/web.php       Web routes
tests/               PHP and JavaScript tests
```

Routes and middleware direct requests and enforce role access. Form Requests validate server-side input; services contain business rules for availability, approvals, and reporting. Eloquent models access the database, and Blade renders the views.

## Run locally

### Requirements

- PHP 8.2 or newer
- Composer
- MySQL or MariaDB (for example, through XAMPP or Laragon)

### Setup

1. Start MySQL or MariaDB and install PHP dependencies:

   ```bash
   composer install
   ```

2. Create a local environment file and application key:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

   On Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp` if needed.

3. Create a database named `ppk_reservasi` and set its connection in `.env`:

   ```dotenv
   DB_CONNECTION=mysql
   DB_DATABASE=ppk_reservasi
   DB_USERNAME=root
   DB_PASSWORD=
   ```

   Adjust the username and password for your local database.

4. Create the tables, load seed data, link uploaded files, and start the server:

   ```bash
   php artisan migrate --seed
   php artisan storage:link
   php artisan serve
   ```

5. Open [http://localhost:8000](http://localhost:8000).

### Local demo accounts

The seeded accounts below are intended **only for local development**.

| Role | Email | Password |
| --- | --- | --- |
| Administrator | `admin@kampus.test` | `Password123!` |
| Staff | `petugas@kampus.test` | `Password123!` |
| User | `pengguna@kampus.test` | `Password123!` |
| User awaiting approval | `pending@kampus.test` | `Password123!` |

The pending account cannot sign in until an administrator approves it. Change or remove seeded credentials before deploying the application.

## Contributors

| Name | Student ID | GitHub |
| --- | --- | --- |
| Haydar Rafi' Sultansyah | 24060124120023 | [HydraFish](https://github.com/HydraFish) |
| Syair Adharian | 24060124140172 | [szqiel](https://github.com/szqiel) |
| Marco Falias Pangkado | 24060124130112 | [Moco1206](https://github.com/Moco1206) |
| Banyuputra | 24060124140193 | [ImVinnn](https://github.com/ImVinnn) |
