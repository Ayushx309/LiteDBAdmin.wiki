# Features

LiteDBAdmin provides a comprehensive set of features for database management. This page outlines all available features, including both stable and beta functionality.

## Core Features

### Professional SQL Editor

LiteDBAdmin uses the Monaco editor (the same engine that powers VS Code) for SQL editing:
- Syntax highlighting for SQL
- Autocompletion for SQL keywords
- Bracket matching and auto-indentation
- Error highlighting
- Line numbering

### Multi-Database Support

Work with multiple databases from a single interface:
- Switch between databases using the dropdown selector
- Connect to different MySQL/MariaDB databases
- View schema information for each database

### Table Explorer

Browse and manage database tables efficiently:
- See all tables in the current database
- Generate SELECT queries with a single click
- View detailed table structure information
- Sort and filter table lists

### Performance Metrics

Monitor and optimize query performance:
- Track query execution time
- View affected row counts
- Analyze query impact for optimization

### Responsive Design

Use LiteDBAdmin on any device:
- Desktop-optimized layout for power users
- Tablet-friendly interface
- Mobile-responsive design
- Adaptive layout based on screen size

## Advanced Query Features

### Natural Language to SQL

Convert English descriptions to SQL queries using AI:
- Describe what you want in plain English
- Get a properly formatted SQL query
- Support for complex query generation
- Learning capability for database-specific terminology

### Multiple API Providers

Choose from various AI providers for natural language processing:
- OpenAI integration
- Claude integration
- Gemini integration
- Mistral integration
- DeepSeek integration (free tier available)
- Extensible architecture for additional providers

### Query Suggestions

Get intelligent suggestions while typing:
- SQL keyword suggestions
- Table name completion
- Column name suggestions
- Function completions
- Context-aware suggestions based on schema

### Execution History

Keep track of your SQL queries:
- Automatically saved query history
- Timestamp for each execution
- Execution status (success/failure)
- Easy reuse of previous queries

### Saved Queries Library

Store and organize frequently used queries:
- Save queries with descriptions
- Categorize queries for better organization
- Quick access to common operations
- Share queries between team members

## Data Visualization

### Schema Visualization

View your database structure visually:
- Interactive diagram showing tables and relationships
- Zoom and pan capabilities
- Color-coded relationships
- Visual indicators for primary and foreign keys

### Automatic Relationship Detection

Identify table relationships automatically:
- Detect foreign key constraints
- Infer relationships from naming conventions
- Visualize potential relationships
- Detect one-to-many and many-to-many relationships

### Table Structure Viewer

Explore detailed information about tables:
- Column names and data types
- Primary and foreign keys
- Indexes and constraints
- Default values and nullable status

### Export Options

Export data in various formats:
- SQL format for database transfers
- CSV format for spreadsheet analysis
- Export query results or full tables
- Customizable export options

## UI/UX Features

### Dark/Light Mode

Choose your preferred visual theme:
- Dark mode for reduced eye strain
- Light mode for high visibility
- Automatic theme detection from system settings
- Persistent preference between sessions

### Quick Insert Forms

Generate insert forms for any table:
- Automatically created based on table structure
- Field validation based on column types
- Support for default values
- Auto-increment field handling

### SQL Formatting

Beautify your SQL queries:
- Proper indentation
- Keyword capitalization
- Consistent spacing
- Clause alignment

### Keyboard Shortcuts

Increase productivity with keyboard shortcuts:
- Execute queries with Ctrl+Enter
- Save queries with Ctrl+S
- Navigate between panels
- Format SQL with a shortcut

### Interactive Cell Editing

Edit data directly in result tables:
- Click on cells to edit values
- Inline validation based on column type
- Save changes with a click
- Cancel edits easily

### Row Operations

Perform row-level operations:
- Edit entire rows
- Duplicate rows for similar entries
- Delete rows with confirmation
- Navigate between pages of results

## Security Features

### Developer Authentication

Secure access to the database tools:
- Password-protected login
- Session management
- Brute force protection
- Session timeout for security

### Brute Force Protection

Prevent unauthorized access attempts:
- Login attempt limiting
- Temporary lockout after failed attempts
- IP-based tracking
- Security event logging

### Input Sanitization

Prevent SQL injection and other attacks:
- Proper escaping of user input
- Prepared statements for database operations
- Validation of input parameters
- Filtering of dangerous operations

### Error Handling

Manage errors without exposing sensitive information:
- User-friendly error messages
- Detailed logging for administrators
- Prevention of information disclosure
- Graceful failure handling

## Beta Features

The following features are currently in beta testing:

### Natural Language to SQL Conversion

While functional, the accuracy varies based on:
- Query complexity
- Database schema
- Natural language phrasing
- AI provider capabilities

### DeepSeek Free Integration

This free AI service has some limitations:
- Usage quota restrictions
- Occasional service unavailability
- Varying accuracy for complex queries
- Limited to certain query types

### Schema Relationship Inference

Automatic relationship detection without explicit foreign keys:
- Based on naming conventions
- Pattern recognition in data
- May require manual verification
- Works best with consistent naming

### Row-Level Operations

Direct editing, duplication, and deletion:
- Complex tables may have limitations
- Referential integrity checks
- Transaction support
- May require fine-tuning for some schemas

### Mobile Interface

Some advanced features on smaller screens:
- Optimized for essential operations
- Simplified layout for small devices
- Some advanced features may be limited
- Touch-friendly interface

### Data Visualization

The schema diagram visualization:
- Rendering optimizations for complex schemas
- Performance improvements in progress
- Layout algorithm refinements
- Support for very large databases

### Interactive Schema Exploration

Zooming, panning, and interactive elements:
- Zoom levels being refined
- Pan sensitivity adjustments
- Interactive element sizing
- Touch gesture support

## Coming Soon

Features currently in development:

- Enhanced Authentication: Multi-user support with permissions
- Database Operations: Backup and restore functionality 
- Export Formats: JSON and Excel export options
- Custom Themes: Additional visual customization
- Multiple DBMS Support: PostgreSQL and SQLite integration 