# Usage Guide

This guide will help you get started with LiteDBAdmin and explain how to use its various features.

## Logging In

1. Access the LiteDBAdmin URL in your browser
2. Enter your developer password on the login page
3. Click the "Login" button to access the dashboard

> Note: The default password is set in `src/LiteDBAdmin/config.php` (`$dev_password`). You should change this immediately after installation.

## Dashboard Overview

The dashboard is divided into several sections:

![Dashboard](src/screenshots/dashboard.png)

1. **Sidebar**: Lists all tables in the current database with information icons
2. **Database Selector**: Dropdown to switch between databases
3. **SQL Editor**: Monaco-based code editor for writing SQL queries
4. **Results Area**: Displays query results in a formatted table
5. **Execution Information**: Shows query execution time and status

## Working with Tables

### Browsing Tables

1. Tables are listed in the sidebar on the left
2. Click on any table name to generate a basic SELECT query
3. Click the info icon (ℹ️) next to a table name to view its structure

### Table Structure Viewer

The structure viewer shows detailed information about each column:
- Column name
- Data type
- Constraints (Primary Key, Not Null, etc.)
- Indexes
- Default values

## Writing and Executing SQL Queries

### Basic Query Execution

1. Type your SQL query in the editor
2. Click the "Execute" button or press `Ctrl+Enter`
3. View results in the table below the editor
4. Check execution time for performance analysis

### Using Keyboard Shortcuts

- `Ctrl+Enter`: Execute the current query
- `Ctrl+Space`: Show SQL suggestions
- `Ctrl+S`: Save the current query
- `Ctrl+F`: Find in editor
- `Ctrl+H`: Replace in editor

### Query History

LiteDBAdmin automatically saves your executed queries:

1. Click the "History" tab to view recent queries
2. Click on any query to load it into the editor
3. Optionally delete queries from history

## Natural Language to SQL

Convert English descriptions to SQL queries:

1. Type a description like "Show me all users who registered in the last month"
2. Select an AI provider from the dropdown
3. Click "Convert to SQL"
4. Review and execute the generated query

> Note: This feature requires API configuration for AI providers.

## Schema Visualization

View your database structure visually:

1. Click the "Schema" tab in the sidebar
2. View tables and their relationships in an interactive diagram
3. Hover over connections to see relationship details
4. Zoom and pan to explore complex schemas

## Data Export

Export query results:

1. Execute a query to retrieve data
2. Click the "Export" button above the results table
3. Choose a format (SQL or CSV)
4. Save the exported file to your computer

## Row Operations

Perform operations on individual data rows:

1. Click the "Edit" icon in a result row to modify values
2. Click the "Duplicate" icon to create a copy of the row
3. Click the "Delete" icon to remove the row (requires confirmation)

## User Interface Options

### Dark/Light Mode

Toggle between dark and light themes:

1. Click the "Dark Mode" toggle in the bottom of the sidebar
2. Your preference is saved for future sessions

### Quick Insert Forms

Generate insert forms for any table:

1. Right-click on a table name in the sidebar
2. Select "Quick Insert"
3. Fill in the form fields
4. Click "Insert" to add the data

## Advanced Features

### SQL Formatting

Beautify your SQL queries for better readability:

1. Write or paste an SQL query in the editor
2. Click the "Format SQL" button
3. The query will be formatted with proper indentation and spacing

### Saved Queries Library

Store frequently used queries:

1. Write a query in the editor
2. Click the "Save Query" button
3. Enter a name and description
4. Access saved queries from the "Saved Queries" tab

## Tips and Best Practices

1. **Use the Table Explorer**: Click table names to generate basic queries
2. **Check Query Performance**: Monitor execution time for optimization
3. **Save Important Queries**: Use the saved queries feature for frequent operations
4. **Use Natural Language**: For complex queries, try describing them in English
5. **Export Results**: Export important data to CSV for reporting

## Troubleshooting

### Common Issues

1. **Query Execution Error**
   - Check SQL syntax
   - Verify table and column names
   - Ensure database user has necessary permissions

2. **Slow Query Performance**
   - Check for missing indexes
   - Optimize JOIN operations
   - Consider limiting result sets

3. **Session Timeout**
   - Adjust session timeout in configuration
   - Re-login if session expires

## Next Steps

- Explore the [Features](Features) page for more details
- Review [Security Recommendations](Security) for production use
- Check the [FAQ](FAQ) for common questions 