# E-commerce Database Management System

A MySQL-only database project for an online store. It models customers, product categories, inventory, shopping carts, orders, payments, refunds, and shipments.

## Current progress

- Created the `ecommerce_db` database in MySQL Workbench.
- Created the project tables.
- Sample data, practice queries, reports, and the ER diagram are future steps.

## Tables

1. `users` - customer information
2. `addresses` - customer addresses
3. `categories` - product categories
4. `products` - product details
5. `inventory` - available stock
6. `carts` - customer carts
7. `cart_items` - products in carts
8. `orders` - order information
9. `order_items` - products in each order
10. `payments` - payment details
11. `refunds` - refund information
12. `shipments` - delivery information
13. `stock_transactions` - stock movement history

## Relationships

- A user can have multiple addresses, carts, and orders.
- Products belong to categories and have inventory records.
- `cart_items` connects carts to products.
- `order_items` connects orders to products and stores each item's purchase price.
- Payments belong to orders; refunds belong to payments.
- Shipments and stock transactions can reference orders.

## Run the SQL scripts

Use MySQL Server 8.0 or later and MySQL Workbench. Connect to your local server, then run these files in order:

1. `sql/01_create_database.sql`
2. `sql/02_create_tables.sql`

The scripts use `IF NOT EXISTS` so rerunning them does not fail just because the database or tables already exist. If you change an existing table design later, use an `ALTER TABLE` statement and document the change.

## Project log

See [`docs/operation-log.md`](docs/operation-log.md) for the work completed so far. Update it as you add data and queries.

## Security

This project does not need database passwords in its SQL files. Do not commit passwords, private connection settings, or real customer data.
