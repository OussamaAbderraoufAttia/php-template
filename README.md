# PHP Template

A lightweight, pure PHP template for simple local PHP projects. This template provides a clean, organized structure for building small-scale web applications without relying on heavy frameworks.

## Features

- **Pure PHP** - No external dependencies or frameworks
- **MVC Architecture** - Clean separation of concerns with Models, Views, and Controllers
- **Autoloader** - PSR-4 compatible class autoloading
- **Modular Structure** - Organized folder structure for easy navigation and maintenance
- **Simple Configuration** - Centralized configuration file for easy customization
- **Reusable Components** - Base controllers and database models for quick development

## Project Structure

```
php-template/
├── app/
│   ├── Controllers/
│   │   ├── BaseController.php      # Base controller class for all controllers
│   │   └── HomeController.php      # Example home page controller
│   ├── Models/
│   │   ├── Database.php            # Database connection and helper methods
│   │   └── TeamModel.php           # Example model
│   └── Views/
│       ├── Home/
│       │   └── index.php           # Home page view
│       └── Layout/
│           ├── header.php          # Header template
│           └── footer.php          # Footer template
├── config/
│   └── config.php                  # Configuration settings
├── core/
│   └── Autoloader.php              # PSR-4 autoloader
├── public/
│   └── index.php                   # Application entry point
└── README.md                        # This file
```

## Getting Started

### Requirements

- PHP 7.0 or higher
- A local web server (XAMPP, WAMP, LAMP, etc.)
- MySQL (optional, for database operations)

### Installation

1. Clone or download this template into your web server directory:
   ```bash
   git clone <repository-url> php-template
   cd php-template
   ```

2. Configure your database settings in `config/config.php`:
   ```php
   define('DB_HOST', 'localhost');
   define('DB_USER', 'root');
   define('DB_PASS', '');
   define('DB_NAME', 'your_database');
   ```

3. Access the application in your browser:
   ```
   http://localhost/php-template/public/
   ```

## Usage

### Creating a Controller

Extend `BaseController` in your new controller:

```php
<?php

namespace App\Controllers;

class YourController extends BaseController
{
    public function index()
    {
        // Your logic here
        return $this->view('your-view', ['data' => $data]);
    }
}
```

### Creating a Model

Extend the database class to create your models:

```php
<?php

namespace App\Models;

use App\Models\Database;

class YourModel extends Database
{
    protected $table = 'your_table';

    public function getAll()
    {
        // Your query logic
    }
}
```

### Creating Views

Place your view files in the `app/Views/` directory and render them from controllers:

```php
$this->view('Home/index', ['title' => 'Home']);
```

## Configuration

Edit `config/config.php` to customize your application:

- Database credentials
- Application name
- Base URL
- Other application-specific settings

## Autoloading

The autoloader automatically loads classes from the `app/` directory based on the PSR-4 standard. No need to manually require files for controllers and models.

## Notes

- This is a lightweight template ideal for learning PHP or building small projects
- Not recommended for large-scale applications (consider Laravel, Symfony, etc.)
- Perfect for local development and prototyping

## License

Feel free to use this template for your personal projects.

## Support

For issues or questions, please refer to the code comments or modify the template structure as needed for your specific project requirements.
