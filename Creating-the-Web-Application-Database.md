# Creating the Food Festive Database

This page documents how to create the MySQL database required by the Food Festive PHP application.

## Database configuration

The application connects to MySQL using the settings in `src/db/db.php`:

```php
$servername = "mysql_db";
$username = "root";
$password = "root";
$db = "db_food_festive";

$conn = new mysqli($servername, $username, $password, $db);
```

The database name and the `users` table must exist before registration or login can work.

## Prerequisites

1. Install Docker Desktop.
2. Start the project services using the instructions in [`Readme.md`](Readme.md).
3. Confirm that the PHP/Apache, MySQL, and phpMyAdmin services are running.

The Docker configuration uses these credentials:

| Setting | Value |
| --- | --- |
| MySQL host from PHP | `mysql_db` |
| MySQL username | `root` |
| MySQL password | `root` |
| Database name | `db_food_festive` |
| phpMyAdmin URL | `http://localhost:9001` |

## Option 1: Create the database through phpMyAdmin

1. Open phpMyAdmin at `http://localhost:9001`.
2. Log in with username `root` and password `root`.
3. Select **New** from the left sidebar.
4. Create a database named `db_food_festive`.
5. Select `db_food_festive` from the left sidebar.
6. Open the **SQL** tab.
7. Run the following SQL statement:

```sql
CREATE TABLE users (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    created_at DATETIME NOT NULL
);
```

8. Confirm that the `users` table appears under the `db_food_festive` database.

## Option 2: Create the database with SQL

Run the complete script below in the MySQL console or phpMyAdmin's **SQL** tab:

```sql
CREATE DATABASE IF NOT EXISTS db_food_festive;

USE db_food_festive;

CREATE TABLE IF NOT EXISTS users (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    created_at DATETIME NOT NULL
);
```

## Users table columns

| Column | Type | Purpose |
| --- | --- | --- |
| `id` | `INT UNSIGNED` | Unique user ID generated automatically. |
| `name` | `VARCHAR(255)` | User's display name. |
| `email` | `VARCHAR(255)` | User's login email; must be unique. |
| `password` | `VARCHAR(255)` | Stored password value used during login. |
| `created_at` | `DATETIME` | Date and time when the account was created. |

## Database connection code

The application creates the MySQL connection as follows:

```php
<?php
    $servername = "mysql_db";
    $username = "root";
    $password = "root";
    $db = "db_food_festive";

    $conn = new mysqli($servername, $username, $password, $db);

    if ($conn->connect_error) {
        die("Connection failed: " . $conn->connect_error);
    }
?>
```

The registration and login models load this connection before running database queries:

```php
require "db/db.php";
```

## Verify the database

After creating the database, verify that:

- The database is named `db_food_festive`.
- The `users` table exists.
- The table contains the five required columns.
- The email column has a unique constraint.
- The PHP application can connect without displaying `Connection failed`.

## Security note

The current development Docker configuration uses the MySQL root account with the password `root`. Use a separate database user and a strong password for production. The current application also uses MD5-based password storage; production deployments should use PHP's `password_hash()` and `password_verify()` functions instead.
