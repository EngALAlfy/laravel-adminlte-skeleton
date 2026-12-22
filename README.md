# Laravel AdminLTE Skeleton

> [!NOTE]
> This is an older personal project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

A starting point for Laravel admin panels built on the AdminLTE theme. It provides authentication, users and roles, settings, backups and an installation wizard, so a new project can start from a working panel.

## Tech stack
- PHP, Laravel 8
- MySQL
- Livewire 2
- AdminLTE and Bootstrap
- mcamara/laravel-localization (Arabic and English, with RTL support)
- spatie/laravel-backup for database backups
- beyondcode/laravel-websockets
- Laravel Sanctum

## Features
- Login, logout and profile page with password update
- User management with roles (roles and role_user tables)
- Panel settings stored in the database (dark mode, theme, font, navbar and sidebar options)
- Web installation wizard that creates the database, runs migrations and seeds data
- License check screens and middleware
- Database backup list, download and restore screens
- Cache clear page
- Leftover models from a clinic app (patients, appointments, drugs, diseases); they have no migrations in this repo

## Getting started
1. `composer install`
2. Create a `.env` file with your database settings
3. `php artisan key:generate`
4. `php artisan migrate --seed`
5. `php artisan serve`
