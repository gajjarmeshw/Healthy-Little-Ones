# Healthy Little Ones

A PHP and MySQL web portal for parents of young children. Parents can ask doctors questions, check symptoms and keep track of vaccines. Doctors answer questions and publish posts, and an admin panel manages users, doctors and content.

## Features

- **Parent accounts:** sign up, log in and reset password by email
- **Ask a doctor:** questions and answers between parents and registered doctors
- **Symptom checker** and **BMI calculator**
- **Vaccine tracker** with reminders
- **Blog posts** published by doctors
- **Admin panel:** activate doctors and manage users, posts and answers

## Tech stack

PHP · MySQL · PHPMailer · Bootstrap · HTML/CSS/JavaScript

## Run locally

1. Install a PHP + MySQL stack such as XAMPP and copy this folder into the web root (for example `htdocs/healthy-little-ones`).
2. Create a database named `hlo` and import `hlo.sql`.
3. Check the connection settings in `Connect.php` and `Server.php` (default: `localhost`, user `root`, no password).
4. To send email (sign-up and password reset), set `SMTP_PASSWORD` in the web server's environment to the Gmail app password of the sending account.
5. Open `http://localhost/healthy-little-ones/`.

> Built as a college project in 2023.
