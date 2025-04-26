# Frequently Asked Questions

This page provides answers to commonly asked questions about LiteDBAdmin.

## General Questions

### What is LiteDBAdmin?

LiteDBAdmin is a lightweight yet powerful SQL administration tool for database management. It provides a professional interface for database operations with a responsive design that works across all devices.

### Is LiteDBAdmin free to use?

Yes, LiteDBAdmin is open source and free to use under the MIT License.

### Which databases does LiteDBAdmin support?

Currently, LiteDBAdmin supports MySQL and MariaDB databases. Support for PostgreSQL, SQLite, and other database systems is planned for future releases.

### Can I use LiteDBAdmin on mobile devices?

Yes, LiteDBAdmin has a responsive design that works on desktops, tablets, and mobile devices. However, some advanced features may have limited functionality on smaller screens.

## Installation & Setup

### What are the system requirements?

- PHP 7.4 or higher
- MySQL/MariaDB database
- Web server (Apache, Nginx, etc.)
- Modern web browser (Chrome, Firefox, Safari, Edge)

### How do I install LiteDBAdmin?

See the [Installation Guide](Installation) for detailed installation instructions.

### Can I run LiteDBAdmin without a web server?

No, LiteDBAdmin is a web-based application that requires a web server to run. You need to have Apache, Nginx, or another web server installed.

### How do I change the default login password?

Edit the `src/LiteDBAdmin/config.php` file and change the `$dev_password` value:

```php
$dev_password = "your-secure-password"; // Change this from the default
```

### I forgot my password. How can I reset it?

Since LiteDBAdmin uses a simple password-based authentication stored in the configuration file, you can edit the `src/LiteDBAdmin/config.php` file directly to change the password.

## Features & Usage

### How do I connect to a different database?

You can connect to a different database by:
1. Modifying the database connection settings in `src/LiteDBAdmin/config.php`
2. Using the database selector dropdown in the interface to switch between databases

### Can I save my SQL queries for future use?

Yes, LiteDBAdmin has a "Saved Queries" feature that allows you to save frequently used queries with descriptions for easy access later.

### How do I use the Natural Language to SQL feature?

Type a plain English description of what you want in the query editor, select an AI provider from the dropdown, and click "Convert to SQL". The feature will generate an SQL query based on your description.

### Does the Natural Language to SQL feature require an API key?

Yes, for most AI providers (OpenAI, Claude, etc.), you'll need to configure your API key in the settings. However, LiteDBAdmin also supports some free AI services like DeepSeek's free tier.

### How can I export query results?

After executing a query, you'll see export options above the results table. You can export the data in SQL or CSV formats.

### Can I edit data directly in the query results?

Yes, you can click on cells in the results table to edit values directly. The changes will be saved to the database when you confirm the edit.

### How do I see the structure of a table?

Click the info icon (ℹ️) next to any table name in the sidebar to view its structure, including columns, data types, keys, and indexes.

### Does LiteDBAdmin support dark mode?

Yes, LiteDBAdmin has a dark mode option. You can toggle between light and dark themes using the theme switcher in the sidebar.

## Performance & Security

### Is LiteDBAdmin secure?

LiteDBAdmin includes basic security features for development environments. For production use, additional security measures are recommended. See the [Security Recommendations](Security) page for details.

### Can I use LiteDBAdmin in a production environment?

LiteDBAdmin is primarily designed for development environments. While it can be used in production with additional security measures, we recommend implementing the security enhancements described in the [Security Recommendations](Security) page.

### How does LiteDBAdmin handle large databases?

LiteDBAdmin is optimized for most database sizes, but very large databases (millions of rows) might experience performance limitations, especially with complex queries or schema visualizations.

### Does LiteDBAdmin limit query execution time?

Yes, query execution time is limited by the `$max_execution_time` setting in the configuration file (default: 30 seconds). You can increase this value for more complex queries.

## Troubleshooting

### I get a database connection error. What should I do?

Check the following:
1. Verify your database credentials in `src/LiteDBAdmin/config.php`
2. Ensure your database server is running
3. Check if the database user has appropriate permissions
4. Test the connection with another tool to confirm server availability

### The Natural Language to SQL feature is not working. How can I fix it?

Ensure that:
1. You have configured the API key for your chosen AI provider
2. Your server has internet access to reach the AI service
3. If using free tiers, check if you've exceeded usage limits
4. Try with a simpler natural language query

### Why am I seeing PHP errors?

PHP errors might appear if:
1. Your PHP version is lower than 7.4
2. Required PHP extensions are missing
3. Server permissions are incorrectly configured
4. Error reporting is enabled in a production environment

### The schema visualization is not showing all relationships. Why?

The schema visualization tries to detect relationships between tables based on:
1. Explicit foreign key constraints
2. Column naming patterns

If relationships are missing, they might not be defined as explicit constraints in your database, or the naming conventions might not match the patterns expected by the automatic detection algorithm.

## Contribution & Development

### How can I contribute to LiteDBAdmin?

See the [Contributing Guidelines](Contributing) for information on how to contribute to the project.

### Are there any coding standards I should follow when contributing?

Yes, when contributing code, please follow:
1. PSR-12 coding standards for PHP
2. Use clear, descriptive variable and function names
3. Include comments for complex logic
4. Write tests for new features when possible

### I found a bug. Where can I report it?

Bugs can be reported on the [GitHub Issues page](https://github.com/ayushx309/LiteDBAdmin/issues).

### I have a feature request. Where can I submit it?

Feature requests can be submitted on the [GitHub Issues page](https://github.com/ayushx309/LiteDBAdmin/issues) using the feature request template.

### How often is LiteDBAdmin updated?

LiteDBAdmin is an active project, but as an open-source tool, update frequency depends on community contributions and maintainer availability. Major features are typically documented in the [roadmap](https://github.com/ayushx309/LiteDBAdmin#-future-roadmap).

## Miscellaneous

### Can I use LiteDBAdmin alongside other database tools?

Yes, LiteDBAdmin can be used alongside other database management tools without conflicts.

### Does LiteDBAdmin modify my database schema?

LiteDBAdmin only executes the SQL queries you explicitly run. It does not modify your database schema automatically unless you execute schema-modifying queries (CREATE, ALTER, DROP, etc.).

### Where can I get help if my question isn't answered here?

If your question isn't covered in this FAQ:
1. Check the documentation on the [GitHub Wiki](https://github.com/ayushx309/LiteDBAdmin/wiki)
2. Open a question on the [GitHub Issues page](https://github.com/ayushx309/LiteDBAdmin/issues)
3. Contact the maintainer: Ayush [@ayushx309](https://github.com/ayushx309) 