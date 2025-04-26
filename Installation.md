# Installation Guide

This guide will walk you through the steps to install LiteDBAdmin on your server.

## Prerequisites

Before installing LiteDBAdmin, ensure you have:

- PHP 7.4 or higher
- MySQL/MariaDB database
- Apache/Nginx web server
- Modern web browser (Chrome, Firefox, Safari, Edge)

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/ayushx309/LiteDBAdmin.git
```

### 2. Configure Database Connection

Edit the configuration file located at `src/LiteDBAdmin/config.php`:

```php
$host = "localhost";      // Your database host
$username = "root";       // Your database username
$password = "";           // Your database password
$database = "mysql";      // Default database
```

> **Important**: Change the default developer password immediately:
>
> ```php
> $dev_password = "@ayushx309@";  // Change this to your secure password
> ```

### 3. Configure Web Server

#### For Apache:

Ensure the project directory is accessible through your web server.

If using `.htaccess` for URL rewriting, make sure `mod_rewrite` is enabled:

```bash
sudo a2enmod rewrite
sudo service apache2 restart
```

#### For Nginx:

Add a server block to your Nginx configuration:

```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /path/to/LiteDBAdmin;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php7.4-fpm.sock;
    }
}
```

### 4. Access the Application

After configuration, access LiteDBAdmin through your web browser:

```
http://localhost/path-to-LiteDBAdmin/src/
```

Or if installed on a domain:

```
http://your-domain.com/path-to-LiteDBAdmin/src/
```

## Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Verify your database credentials in `config.php`
   - Ensure the database server is running
   - Check if the user has proper permissions

2. **Blank Page or PHP Errors**
   - Check PHP error logs
   - Verify PHP version is 7.4 or higher
   - Ensure all required PHP extensions are installed

3. **Permission Issues**
   - Make sure web server has read/write permissions to the project directory

## Next Steps

After successful installation:

1. [Configure your settings](Configuration) for optimal performance
2. Read the [Usage Guide](Usage-Guide) to learn how to use LiteDBAdmin
3. Review [Security Recommendations](Security) to secure your installation 