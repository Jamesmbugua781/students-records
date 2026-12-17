# University Portal

A PHP-based university portal for managing student records and user authentication.

> **Project status:** This repository currently contains the planned application structure and empty PHP, SQL, CSS, and JavaScript files. Implementation is pending.

## Features

The planned portal includes:

- User registration and login
- Session-based authentication and logout
- Student dashboard
- Student list and detail views
- Add, edit, and delete student records
- Shared page header and footer
- Database configuration in a dedicated PHP file

## Project Structure

```text
university-portal/
├── assets/
│   ├── css/
│   │   └── style.css
│   ├── images/
│   └── js/
│       └── script.js
├── config/
│   └── database.php
├── includes/
│   ├── auth.php
│   ├── footer.php
│   └── header.php
├── dashboard.php
├── database.sql
├── index.php
├── login.php
├── logout.php
├── register.php
├── student_add.php
├── student_delete.php
├── student_edit.php
├── student_view.php
└── students.php
```

## Requirements

- PHP 7.4 or newer
- A MySQL or MariaDB database
- A local PHP development server or Apache/Nginx

## Getting Started

1. Install PHP and MySQL/MariaDB.
2. Import `university-portal/database.sql` once it contains the database schema.
3. Configure the database connection in `university-portal/config/database.php`.
4. Start a local server from the project root:

   ```bash
   php -S localhost:8000
   ```

5. Open <http://localhost:8000/university-portal/> in your browser.

## Development Notes

- Keep database credentials out of source control.
- Add SQL migrations or schema changes to `database.sql`.
- Use `includes/header.php`, `includes/footer.php`, and `includes/auth.php` for shared page behavior.
- Place reusable styles in `assets/css/style.css` and browser scripts in `assets/js/script.js`.

## License

No license has been specified for this project.
