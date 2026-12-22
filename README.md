# E-commerce Marketplace — CodeIgniter 4

A PHP web application for browsing marketplace products and managing product catalog records through an administrator area.

## Technology

- **PHP 8.1+**
- **CodeIgniter 4**
- **MySQL-compatible database driver** (configure in the CodeIgniter database settings)
- **Composer** for PHP dependencies
- **Firebase PHP-JWT** and **Google API Client** packages are included for authentication integrations

## Implemented application areas

Based on the current routes, controllers, and models:

- Marketplace landing and product browsing pages.
- Category-based product listings.
- Product detail pages with related image and category data.
- Login and authentication callback routes.
- Administrator dashboard.
- Product administration routes for listing, creating, editing, updating, and deleting products.
- Product image upload handling in the admin workflow.
- Checkout page route (payment-provider integration is not documented in the current source).

## Application routes

| Route | Purpose |
| --- | --- |
| `/` | Marketplace home |
| `/MarketPlaces` | Marketplace listing |
| `/CategoryProduct/{id}` | Products by category |
| `/ProductDetail/{id}` | Product detail |
| `/Checkout` | Checkout page |
| `/Login` | Login page |
| `/auth/login` | Authentication login |
| `/auth/callback` | Authentication callback |
| `/admin/dashboard` | Admin dashboard |
| `/admin/Product` | Admin product list |
| `/admin/product/create` | Create product |
| `/admin/product/edit/{id}` | Edit product |

## Getting started

### Requirements

- PHP 8.1 or later
- Composer
- MySQL or another database supported by the configured CodeIgniter driver
- PHP extensions required by CodeIgniter 4

### Install dependencies

```bash
composer install
```

### Configure the environment

Copy the template environment file:

**Windows PowerShell**
```powershell
Copy-Item env .env
```

**macOS / Linux**
```bash
cp env .env
```

Update `.env` with the local application URL, environment mode, database connection, and any authentication credentials required by your local setup. Keep real credentials out of Git.

### Run the application

```bash
php spark serve
```

Open [http://localhost:8080](http://localhost:8080).

## Project structure

```text
app/
├── Config/       # Routes and application configuration
├── Controllers/  # Marketplace, authentication, and admin controllers
├── Database/    # Migrations and seeders
├── Models/       # Product, category, detail, photo, and user models
└── Views/        # Marketplace and admin templates
public/           # Public entry point and static assets
tests/            # PHPUnit tests
```

## Important notes

- This repository began from the CodeIgniter 4 app starter; the README now documents the marketplace-specific code present in the repository.
- The checkout route exists, but a payment gateway integration should not be assumed from the route alone.
- Configure and verify authentication, authorization, upload validation, and database migrations before deploying to production.
- Never commit populated `.env` files, database dumps, or uploaded customer data.

---

Maintained by [SiroSanjaya](https://github.com/SiroSanjaya).
