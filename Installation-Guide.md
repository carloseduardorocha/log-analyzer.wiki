[Video Tutorial](https://www.loom.com/share/7109214b320646688352f8b9b2308332?sid=fa9ab1f4-2910-4c0d-aec4-55332f1bc2b4)

To install the project on your development machine, follow these steps:

## 📌 Pre-requisites

Make sure you have <a href="https://docs.docker.com/get-docker/" target="_blank">Docker</a> and <a href="https://docs.docker.com/compose/install/#install-compose" target="_blank">Docker Compose</a> installed on your machine.

## 📌 Project Setup and Dependencies

### 1 - Clone the project repository

Run the following command in your terminal to clone the project:

```bash
# Clone the repository via SSH
git clone git@github.com:carloseduardorocha/log-analyzer.git
```

### 2 - Set up the environment

Navigate to the project directory by running the following command:

```bash
cd log-analyzer/
```

Duplicate the `.env.example` file and rename the copy to `.env`:

```bash
cp .env.example .env
```

### 3 - Install the composer:
```ssh
sudo composer install
```

### 4 - Start the Docker development container

Start the container by running the following command:

```bash
./vendor/bin/sail up -d
```

### 5 - Create symbolic link, run migrations and generate the application key

Inside the project folder, run the following steps:

#### 5.1 - Create the symbolic link for storage

```bash
./vendor/bin/sail artisan storage:link
```

#### 5.2 - Run migrations and seed the database

```bash
./vendor/bin/sail artisan migrate:fresh --seed
```

#### 5.3 - Generate the application key

```bash
./vendor/bin/sail artisan key:generate
```

### 6 - Set up the local environment

#### 6.1 - Add a local domain for the application

Add the following line to your system’s `hosts` file to point the domain to your local machine:

```bash
sudo nano /etc/hosts
```

Then add this line at the file:

```bash
# log-analyzer
127.0.0.1 log-analyzer.local
```

## ⚡ Ready!

Your application should now be running under the following domain:

<a href="http://log-analyzer.local:91" target="_blank">http://log-analyzer.local:91</a>


***

## 💡 Tips

### 1 - Database Information

If you want to configure access to an DBMS (Database Management System) - like MySQL Worckbench - for the project, the default values are as follows:

```bash
DB_HOST=127.0.0.1
DB_PORT=3325
DB_DATABASE=log_analyzer
DB_USERNAME=sail
DB_PASSWORD=password
```

### 2 - Running PHPStan (Static Code Analysis)

To run PHPStan and perform a static code analysis, use the following command:

```bash
./vendor/bin/phpstan analyse -c phpstan.neon --memory-limit 512M
```


***

## Got any questions? Watch the tutorial video!
* If you have any doubts during the installation process, check out our tutorial video for a detailed step-by-step guide. [Watch the tutorial video here](https://www.loom.com/share/7109214b320646688352f8b9b2308332?sid=fa9ab1f4-2910-4c0d-aec4-55332f1bc2b4)