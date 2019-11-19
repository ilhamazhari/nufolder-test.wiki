Welcome to the nufolder-test wiki!

Installation for 
1. Install composer https://getcomposer.org/download/
2. Open command prompt / terminal then type composer update in nufolder-test directory
3. Create .env file then put this code inside .env file

> APP_NAME=Laravel

> APP_ENV=local

> APP_KEY=

> APP_DEBUG=true

> APP_URL=http://localhost


> LOG_CHANNEL=stack


> DB_CONNECTION=mysql

> DB_HOST=127.0.0.1

> DB_PORT=3306

> DB_DATABASE=laravel

> DB_USERNAME=root

> DB_PASSWORD=


4. Run php artisan key:generate
5. Run php artisan migrate
6. Run php artisan db:seed
7. Run php artisan serve or run apache/nginx
8. If you using docker you can run docker-compose up
