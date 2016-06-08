* ### 1 download Laravel 
`composer global require "laravel/installer"`

### 2 Permission Laravel Storage
`chmod -R 777 storage`

### 3 Finalize 
`php artisan cache:clear`
`a2enmode rewrite`
`service apache2 restart`