# Inventory & Stock Control System

**Student:** ISHIMWE CLAUTILDE  
**Registration number:** 224016298

## Description

The system tracks products, suppliers, stock movements, stock levels, and low-stock alerts.

## Technology

- HTML5 and CSS3
- JavaScript DOM, events, Fetch/AJAX
- PHP sessions, MVC structure, server-side validation
- MySQL/MariaDB with 3NF tables and PDO prepared statements
- CSRF protection and password hashing

## Requirements and XAMPP Setup

Requirements:

- XAMPP with PHP 8.1 or later and the PDO MySQL extension enabled
- Apache and MySQL/MariaDB
- A modern web browser

Setup:

1. Place the project folder inside XAMPP's `htdocs` directory.
2. Start Apache and MySQL from the XAMPP Control Panel.
3. In phpMyAdmin, import `database/schema.sql`, followed by `database/seed.sql`. The schema creates the `inventory_stock_control` database.
4. Verify database credentials in `config/config.php`.
5. Open `http://localhost/mini_I%26SCS/` (adjust the folder name in the URL if you renamed the project directory).

Default database credentials use:

- Host: `127.0.0.1`
- Port: `3306`
- Database: `inventory_stock_control`
- User: `root`
- Password: empty

## Demo Accounts

| Role | Email | Password |
|---|---|---|
| Admin | `admin@inventory.local` | `Admin123!` |
| Staff | `staff@inventory.local` | `Staff123!` |

## Main Routes

- Home: `public/index.php?page=home`
- About: `public/index.php?page=about`
- Contact: `public/index.php?page=contact`
- Login: `public/index.php?page=login`
- Register: `public/index.php?page=register` (creates staff accounts only)
- Dashboard: `public/index.php?page=dashboard`
- My account: `public/index.php?page=account` (requires sign-in)
- Reports: `public/index.php?page=reports` (requires sign-in)
- Products: `public/index.php?page=products`
- Suppliers: `public/index.php?page=suppliers`
- Stock movements: `public/index.php?page=movements` (record, edit, or delete stock-in and stock-out movements)
- Live search API: `public/index.php?page=api-products&q=USB`

The public Home, About, and Contact pages introduce the project and link to sign in or register. Public registration creates staff accounts only; administrator access is not available through self-registration. After signing in, the dashboard shows live inventory totals, low-stock alerts, recent stock movements, and a user guide.

## Project Structure

The implementation follows the requested MVC layout. Existing nested view folders and controller/model folders remain the main working code; flat view wrappers and public asset aliases are compatibility entry points.


HAPPY PATH AND FAILURE PATH 
Failure path of db :<img width="886" height="479" alt="FAILURE PATH (2)" src="https://github.com/user-attachments/assets/0ad4481e-306a-41cb-902d-8a4d7778357e" />

Failure path css: <img width="866" height="502" alt="FAILURE PATH (3)" src="https://github.com/user-attachments/assets/6c974159-5a26-4700-9d0f-4c84cf58ee78" />

Failure path css:<img width="854" height="494" alt="FAILURE PATH (4)" src="https://github.com/user-attachments/assets/f0657090-5556-4e13-bf66-46ecc84356c6" />

failure path af sign in :<img width="887" height="506" alt="FAILURE PATH" src="https://github.com/user-attachments/assets/ce7dfd6d-a0f1-4e70-80c3-2b05978ffdec" />

happy path of register:<img width="893" height="505" alt="HAPPY PATH (2)" src="https://github.com/user-attachments/assets/180f8250-1646-4d90-aea8-a72854bfb3b2" />


happy path of stock in movement:<img width="880" height="484" alt="HAPPY PATH (3)" src="https://github.com/user-attachments/assets/5120eab2-992f-4f9d-bcf9-df00fb9a6a02" />


happy path of stock out movement:<img width="873" height="496" alt="HAPPY PATH (4)" src="https://github.com/user-attachments/assets/31a05960-b464-4968-a1fc-6b34b675e7c9" />

happy path of stock movement update:<img width="882" height="488" alt="HAPPY PATH (5)" src="https://github.com/user-attachments/assets/e9fb7470-c0de-4359-a3f0-e683a2162056" />

happy path of sign in:<img width="905" height="463" alt="HAPPY PATH" src="https://github.com/user-attachments/assets/5ea5c4ba-63be-4a42-b6d9-8c8508b87592" />














