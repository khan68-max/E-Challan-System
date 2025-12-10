# E-Challan System

A web-based traffic challan management system with admin and warden modules.

## Quick Start

### 1. Setup Database
Import the database schema:
```sql
mysql -u root -p < database/schema.sql
```

### 2. Configure Database
Edit `config/database.php` with your database credentials:
```php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');
define('DB_NAME', 'echallan_db');
```

### 3. Run Setup
Visit in your browser:
```
http://localhost:8080/setup.php
```

This will:
- Delete all existing users
- Create admin user: **adil** / **1234**

### 4. Login
- **Admin:** Username: `adil`, Password: `1234`
- **Wardens:** Created by admin through Admin → Wardens

## Running the Server

### Option 1: PHP Built-in Server (Port 8080)
```bash
php -S localhost:8080 router.php
```

Or use the batch file:
```bash
start_server_8080.bat
```

### Option 2: XAMPP/WAMP
Place the project in `htdocs` or `www` folder and access via:
```
http://localhost/E-challan/public/
```

## Features

### Admin Features
- View system statistics
- Manage wardens (add, block, delete)
- View warden performance (challans issued, paid, unpaid)
- Manage violation types
- View all challans and reports

### Warden Features
- Issue new challans
- View personal statistics (total, paid, unpaid challans)
- View challan history
- Upload evidence images

### Public Features
- Search challans by number
- View challan details
- Pay challans online
- Download payment receipts

## Project Structure

```
E-challan/
├── admin/              # Admin module
├── warden/             # Warden module
├── public/             # Public pages
├── config/             # Configuration files
├── includes/           # Header and footer
├── assets/             # CSS, JS, images
├── database/           # SQL files
├── uploads/            # Uploaded evidence files
└── setup.php           # Setup script
```

## Security Notes

- Delete `setup.php` after initial setup
- Change default admin password
- Keep database credentials secure
- Use HTTPS in production

## Requirements

- PHP 7.4 or higher
- MySQL 5.7 or higher
- Apache/Nginx (or PHP built-in server for development)
