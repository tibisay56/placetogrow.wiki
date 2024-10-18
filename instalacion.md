# Installation Guide

Follow these steps to install and set up the project locally:

## Prerequisites

Before you begin, make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- [Composer](https://getcomposer.org/)
- [MySQL](https://www.mysql.com/)
- PHP 8.x or higher

## Steps to Install

1. **Clone the repository:**

   Open your terminal and run the following commands:

   ```bash
   git clone https://github.com/<your-username>/placetogrow.git
   cd placetogrow

2. **Install Dependencies:**

   * Install PHP dependencies:

   ```bash
   composer install
  
   * Install JavaScript dependencies:
   
   ```bash
   npm install

3. Copy the .env.example configuration file and create a new one named .env. Then, update the environment variables according to your configuration:

```
        cp .env.example .env
        php artisan key:generate
```
4. Edit the .env file to configure the database connection for MySQL.
```
        DB_CONNECTION=mysql
        DB_HOST=127.0.0.1
        DB_PORT=3306
        DB_DATABASE=microsites
        DB_USERNAME=root
        DB_PASSWORD=your_password
```

5. Add PlaceToPay credentials to the .env file.
```
        PLACETOPAY_LOGIN=your_placetopay_login
        PLACETOPAY_SECRET_KEY=your_placetopay_secret_key
        PLACETOPAY_URL=your_placetopay_url
```

6. Run migrations to create the database tables:

```
        php artisan migrate
```

7. Seed the database with initial data:

```
        php artisan db:seed
```

8. Create a symbolic link for storage:

```
        php artisan storage:link
```

9. Compile and watch frontend assets:

```
        npm run dev
```

10. Start the development server:

```
        php artisan serve
```

11. User credentials:

```
        Admin user:
        Email: admin@admin.com
        Password: password
        
        Customer user:
        Email: customer@example.com
        Password: password
        
```


## Contributing

Contributions are welcome. If you find any issues or have a suggestion, please open an issue or send a pull request.


## License

Microsites is licensed under the [MIT license](https://opensource.org/licenses/MIT).
