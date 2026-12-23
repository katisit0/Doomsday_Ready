# Doomsday Ready: backend

Laravel 12 JSON API. Setup, data model, endpoints and design notes are in the [main README](../README.md).

```bash
composer install
cp .env.example .env && php artisan key:generate
touch database/database.sqlite
php artisan migrate --seed
php artisan serve    # http://127.0.0.1:8000/api/movies
php artisan test
```
