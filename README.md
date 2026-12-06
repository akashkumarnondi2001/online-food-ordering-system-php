# 🍔 Online Food Ordering System (PHP & MySQL)

A full-stack **Online Food Ordering & Restaurant Management** web application built with **PHP**, **MySQL**, **HTML5**, **CSS3**, and **Bootstrap**. The platform provides an end-to-end ordering experience for customers alongside an administrative dashboard for managing restaurants, menus, users, and order statuses.

---

### ✨ Key Features

* **Customer Portal:**
  * User registration, login authentication, and session management.
  * Browse partner restaurants, explore categorized dishes, add items to cart, and place orders.
  * View real-time order history and delivery status updates.
* **Admin Dashboard (`/admin`):**
  * Manage restaurant listings, categories, and menu items (CRUD operations).
  * Monitor incoming customer orders and update order statuses (*In Process*, *Delivered*, *Cancelled*).
  * View registered user accounts and system summary statistics.

---

### 🛠️ Tech Stack

* **Backend:** PHP
* **Database:** MySQL (`onlinefoodphp.sql` schema included in `DATABASE FILE/`)
* **Frontend:** HTML5, CSS3, Bootstrap, JavaScript
* **Local Server Environment:** Apache & MySQL (XAMPP)

---

### 🚀 How to Run Locally

1. Install **XAMPP** (or WAMP/Laragon) and start **Apache** and **MySQL**.
2. Clone this repository into your `htdocs` directory:
   ```bash
   cd C:\xampp\htdocs
   git clone https://github.com
   ```
3. Open **phpMyAdmin** (`http://localhost/phpmyadmin`), create a new database named **`onlinefoodphp`**, and import the `.sql` file located inside the `DATABASE FILE/` folder.
4. Verify database credentials in `connection/connect.php` (default XAMPP user: `root`, password: `""`).
5. Open the application in your browser:
   * **User Frontend:** `http://localhost/online-food-ordering-system-php/`
   * **Admin Panel:** `http://localhost/online-food-ordering-system-php/admin/`
