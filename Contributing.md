# Contributing to LiteDBAdmin

Thank you for considering contributing to LiteDBAdmin! This guide explains how to contribute to the project.

## Code of Conduct

By participating in this project, you agree to abide by our code of conduct:

- Be respectful and inclusive
- Use welcoming and inclusive language
- Be collaborative and supportive
- Accept constructive criticism gracefully
- Focus on what is best for the community

## Ways to Contribute

There are many ways to contribute to LiteDBAdmin:

1. **Report bugs**: Submit issues for any bugs you encounter
2. **Suggest features**: Propose new features or improvements
3. **Improve documentation**: Help us make the documentation clearer
4. **Write code**: Submit pull requests to fix bugs or add features
5. **Review pull requests**: Help review and test other contributions
6. **Share feedback**: Tell us about your experience using LiteDBAdmin

## Getting Started

### Prerequisites

Before you begin, ensure you have:

- PHP 7.4 or higher
- MySQL/MariaDB database
- Git for version control
- A GitHub account

### Setting Up Development Environment

1. Fork the repository on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/LiteDBAdmin.git
   ```
3. Add the original repository as upstream:
   ```bash
   git remote add upstream https://github.com/ayushx309/LiteDBAdmin.git
   ```
4. Create a branch for your changes:
   ```bash
   git checkout -b feature/your-feature-name
   ```

### Development Workflow

1. Make your changes to the codebase
2. Test your changes thoroughly
3. Commit your changes with clear, descriptive messages:
   ```bash
   git commit -m "Add feature: description of the feature"
   ```
4. Push to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```
5. Create a pull request from your fork to the main repository

## Pull Request Guidelines

When submitting a pull request:

1. Create a clear, descriptive title
2. Include a detailed description of the changes
3. Reference any related issues using #issue-number
4. Ensure your code follows the project's coding standards
5. Include tests if applicable
6. Update documentation to reflect your changes

## Coding Standards

Please follow these coding standards when contributing:

### PHP Code

- Follow PSR-12 coding standards
- Use meaningful variable and function names
- Add comments for complex logic
- Avoid hardcoded values; use constants or configuration
- Validate all user inputs

### JavaScript

- Use modern ES6+ syntax where appropriate
- Add comments for complex logic
- Follow consistent indentation (2 spaces)
- Use meaningful variable and function names

### CSS/HTML

- Follow consistent indentation (2 spaces)
- Use semantic HTML elements
- Keep CSS organized and modular
- Ensure responsive design principles are followed

## Testing

Before submitting a pull request:

1. Test your changes in multiple browsers (Chrome, Firefox, Safari, Edge)
2. Test responsiveness on different screen sizes
3. Verify that existing functionality still works correctly
4. Check for any PHP or JavaScript errors in the console

## Issue Reporting

When reporting issues:

1. Use the issue template if available
2. Include detailed steps to reproduce the issue
3. Provide information about your environment (PHP version, database type/version, browser)
4. Include screenshots or error messages if applicable
5. Describe expected behavior vs. actual behavior

### Issue Categories

- **Bug Report**: Something isn't working correctly
- **Feature Request**: Suggest a new feature or enhancement
- **Documentation**: Improvements or corrections to documentation
- **Question**: Questions about using LiteDBAdmin

## Feature Requests

When suggesting new features:

1. Check if the feature has already been suggested
2. Describe the feature in detail
3. Explain why it would be valuable to the project
4. Provide examples of how it might work
5. Indicate if you're willing to implement it yourself

## Development Areas

We especially welcome contributions in these areas:

### Security Enhancements

- Improve authentication and authorization
- Enhance input validation and sanitization
- Add security best practices
- Implement additional protection mechanisms

### UI/UX Improvements

- Enhance user interface design
- Improve user experience
- Add accessibility features
- Optimize for mobile devices

### New Features

- Additional database support (PostgreSQL, SQLite, etc.)
- Enhanced export options
- Query optimization suggestions
- Advanced schema visualization

### Documentation

- Improve or translate documentation
- Create tutorials or guides
- Add code comments
- Create video tutorials

### Testing

- Add automated tests
- Improve test coverage
- Create testing scenarios
- Report and fix bugs

## Communication

- **GitHub Issues**: For bug reports, feature requests, and general questions
- **Pull Requests**: For code contributions and reviews
- **GitHub Discussions**: For general discussions and ideas

## Core Team Workflow

For core team members and frequent contributors:

1. **Assign Issues**: Take ownership of issues you're working on
2. **Review Pull Requests**: Review at least two other PRs for every PR you submit
3. **Update Issues**: Keep issues updated with progress
4. **Follow Branching Strategy**:
   - `main`: Stable release branch
   - `develop`: Development branch for next release
   - `feature/*`: For new features
   - `bugfix/*`: For bug fixes
   - `hotfix/*`: For critical fixes to production

## Release Process

Our release process follows these steps:

1. Feature freeze period before release
2. Testing and bug fixing phase
3. Release candidate creation
4. Final testing and approval
5. Version tagging and release
6. Announcement and documentation updates

## License

By contributing to LiteDBAdmin, you agree that your contributions will be licensed under the MIT License. 