# php-crud-template

A reusable PHP starter template that demonstrates the four fundamental
database operations — **Create, Read, Update and Delete (CRUD)**.
Designed as a learning reference and a clean foundation for new PHP
projects.

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Topics](#topics)
- [Project Status](#project-status)
- [License](#license)

---

## Overview

`php-crud-template` provides a minimal, well-structured starting point
for any PHP application that needs basic CRUD functionality. It is
intentionally kept simple so that it can be adapted quickly to different
databases, frameworks, or project requirements.

Key goals:

- Demonstrate clean separation between data access and presentation.
- Serve as a personal learning reference for PHP database interaction.
- Act as a reusable scaffold for future PHP projects.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | PHP 8+ |
| Database | MySQL / MariaDB (configurable) |
| Data access | PDO (recommended) or MySQLi |
| Front-end | HTML / CSS (plain, no framework) |

> **Note:** Confirm exact versions and dependencies by reviewing the
> source files before use.

---

## Getting Started

### Prerequisites

- PHP 8.0 or later
- A running MySQL or MariaDB instance
- A local web server such as Apache, Nginx, or the built-in PHP
  development server
- Composer (optional, if dependencies are added later)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/DiegR02/php-crud.git
cd php-crud

# 2. Copy and edit the database configuration
cp config/db.example.php config/db.php
# Open config/db.php and set your host, database name, user and password

# 3. Import the database schema
mysql -u <user> -p <database> < database/schema.sql

# 4. Start the built-in PHP server (development only)
php -S localhost:8000 -t public
```

Open `http://localhost:8000` in your browser.

> Adjust the steps above once the actual file layout has been confirmed.

---

## Usage

Once the server is running you can:

1. **Create** — submit the form to add a new record.
2. **Read** — browse the list of existing records on the index page.
3. **Update** — click *Edit* next to any record and save your changes.
4. **Delete** — click *Delete* to remove a record (confirmation prompt
   recommended).

Add concrete usage examples and screenshots here after validating the
project entry point.

---

## Project Structure

```
php-crud-template/
├── config/          # Database and environment configuration
├── database/        # SQL schema and seed files
├── public/          # Web root — index.php and assets
├── src/             # Core PHP classes and helpers
├── views/           # HTML templates / view files
└── README.md
```

> Update this tree to match the actual directory layout.

---

## Topics

`crud` · `crud-application` · `learning-project` · `php` · `template` · `starter-template` · `php-template`

---

## Project Status

| Field | Value |
|---|---|
| Category | Template / Starter |
| Priority | Low |
| Portfolio status | Reusable |
| Intended audience | Learners, personal projects |

This is a **learning and practice project**, not production software.
It is shared publicly as a portfolio reference and reusable scaffold.

---

## License

Distributed under the terms of the license found in the `LICENSE` file.
If no license file is present, all rights are reserved by the author.
