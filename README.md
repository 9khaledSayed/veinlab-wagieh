# VeinLab

A laboratory and clinic management system. It covers patient records, the analyses catalogue, lab results against normal ranges, invoicing, insurance companies, home visits, marketers, and loyalty points with promo codes.

**Stack:** PHP 8.0+, Laravel 8, MySQL, Laravel Sanctum, DomPDF, Snappy PDF, Maatwebsite Excel, Hijri date support, Laravel Mix

## Features

- **Patients and visits:** patient registration, waiting lists for lab work, and home-visit requests.
- **Analyses:** a catalogue of main analyses and sub-analyses, with normal ranges used when results are entered.
- **Results:** entering and reviewing results, and printing them as PDF.
- **Billing:** invoices with PDF output and Excel export, plus allowance and deduction types for staff pay.
- **Insurance and packages:** insurance companies and categories, and service packages.
- **Loyalty:** points for patients, and promo codes with configurable settings.
- **Organisation:** hospitals, branches, laboratories, doctors, marketers, employees, roles and permissions.
- **Dates:** Hijri calendar date support alongside Gregorian dates.

## Project structure

```
app/
├── Exports/                 # Excel exports (e.g. invoices)
├── Enums/                   # Blood type, gender, employee type, allowance and deduction types, etc.
├── Http/
│   ├── Controllers/         # Public controllers and Dashboard/ controllers for staff
│   └── Services/Dashboard/  # Service classes for patients, results, invoices
├── Models/                  # Eloquent models for the domain
routes/
├── web.php                  # Public web routes
├── dashboard.php            # Staff dashboard routes
├── shared.php               # Routes shared between web and dashboard
└── api.php                  # API routes
database/
├── migrations/              # Schema
└── seeders/                 # Reference data (branches, allowance types, admin user)
```

## Getting started

Requirements: PHP 8.0 or 8.1, Composer, Node.js and npm, and MySQL.

```bash
git clone https://github.com/9khaledSayed/veinlab-wagieh.git
cd veinlab-wagieh
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan db:seed      # optional: creates an admin account, roles, reference data and sample patients
npm install && npm run dev
php artisan serve
```

## Configuration

Set the database and mail values in `.env`. Use placeholder values locally and never commit real credentials.

```dotenv
APP_NAME=VeinLab
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=veinlab
DB_USERNAME=your_database_user
DB_PASSWORD=your_database_password
```

## Notes

- Patient and result data is personal health data. The seeders create sample records for local use only; do not load real patient records into a development or demo database.
- This project runs on Laravel 8. Upgrading to a newer Laravel release would need a planned migration.

## License

Not specified.
