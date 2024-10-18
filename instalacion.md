Installation Guide
Follow these steps to install and set up the project locally:

Prerequisites
Before you begin, make sure you have the following installed:

[Node.js](https://nodejs.org/)
[Composer](https://getcomposer.org/)
[MySQL](https://www.mysql.com/)
PHP 8.x or higher
Steps to install

Clone the repository:

bash
Copiar código
git clone https://github.com/<your-username>/placetogrow.git
cd placetogrow
Install dependencies:

Install PHP dependencies:

bash
Copiar código
composer install
Install JavaScript dependencies:

bash
Copiar código
npm install
Configure environment variables:

Copy the .env.example file to .env:

bash
Copiar código
cp .env.example .env
Then configure your database and other settings inside the .env file.

Generate the application key:

bash
Copiar código
php artisan key:generate
Run migrations and seed the database:

bash
Copiar código
php artisan migrate --seed
Build the frontend assets:

bash
Copiar código
npm run build
Start the local development server:

bash
Copiar código
php artisan serve
Access the application:

Open your browser and go to http://localhost:8000.