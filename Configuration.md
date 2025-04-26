# Configuration Options

LiteDBAdmin offers various configuration options to customize the application according to your needs. All configuration settings are stored in `src/LiteDBAdmin/config.php`.

## Database Connection

Configure your database connection parameters:

```php
// Database connection settings
$host = "localhost";      // Database host
$username = "root";       // Database username
$password = "";           // Database password
$database = "mysql";      // Default database
```

You can modify these settings to connect to your specific database server.

## Security Settings

Enhance the security of your LiteDBAdmin installation:

```php
// Security settings
$dev_password = "@ayushx309@";  // Developer access password - CHANGE THIS!
$max_login_attempts = 5;        // Maximum login attempts before lockout
$lockout_time = 30 * 60;        // Lockout duration in seconds (30 minutes)
```

### Important Security Recommendations:

1. **Change the default password** immediately after installation
2. Adjust login attempt limits based on your security requirements
3. Consider implementing additional security layers for production environments

## Session Configuration

Control session behavior and timeout settings:

```php
// Session configuration
$session_timeout = 3600;        // Session timeout in seconds (1 hour)
```

You can adjust the session timeout to match your security requirements. Shorter timeouts provide better security but may require more frequent logins.

## Performance Settings

Optimize performance based on your server capabilities:

```php
// Performance settings
$max_execution_time = 30;       // Maximum query execution time (in seconds)
```

For complex databases or queries, you might want to increase the maximum execution time.

## Error Reporting

Error reporting is automatically managed based on the environment:

- **Development** (localhost or domains starting with 'dev.'): Error reporting enabled
- **Production**: Error reporting disabled

You can modify this behavior by editing the error reporting section in the configuration file.

## Advanced Configuration

### Custom Styling

You can customize the appearance of LiteDBAdmin by modifying the CSS files in the project.

### Environment-Specific Configuration

For managing different environments (development, staging, production), you can create separate configuration files:

1. Create environment-specific config files (e.g., `config.dev.php`, `config.prod.php`)
2. Update `index.php` to load the appropriate configuration based on the environment

### API Integration Settings

If you're using the Natural Language to SQL feature, configure your API providers:

```php
// API integration settings
$ai_api_key = "your-api-key";  // Your API key for OpenAI/Claude/etc.
$default_ai_provider = "openai"; // Default AI provider
```

## Next Steps

After configuring LiteDBAdmin:

1. Learn how to use the application with our [Usage Guide](Usage-Guide)
2. Explore all available [Features](Features)
3. Review [Security Recommendations](Security) for production deployments 