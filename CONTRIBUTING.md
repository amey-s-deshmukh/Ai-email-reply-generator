# Contributing to Email Writer

Thank you for your interest in contributing to the Email Writer project! This document provides guidelines for contributing to this project.

## 🤝 How to Contribute

### Reporting Bugs

1. Check if the bug has already been reported in the issues section
2. Create a new issue with a clear and descriptive title
3. Include steps to reproduce the bug
4. Provide your operating system and browser information
5. Include any error messages or screenshots

### Suggesting Enhancements

1. Check if the enhancement has already been suggested
2. Create a new issue with a clear description of the feature
3. Explain why this enhancement would be useful
4. Provide examples of how it would work

### Code Contributions

1. Fork the repository
2. Create a new branch for your feature/fix
3. Make your changes
4. Add tests if applicable
5. Ensure all tests pass
6. Commit your changes with clear commit messages
7. Push to your fork
8. Create a pull request

## 📋 Development Setup

### Prerequisites

- Java 21 or higher
- Node.js 18 or higher
- Maven 3.6 or higher
- Chrome browser (for extension testing)

### Backend Development

```bash
cd email-writer-sb
./mvnw clean compile
./mvnw spring-boot:run
```

### Frontend Development

```bash
cd email-writer-react
npm install
npm run dev
```

### Extension Development

1. Load the extension in Chrome
2. Make changes to `email-writer-ext/content.js`
3. Reload the extension
4. Test in Gmail

## 🧪 Testing

### Backend Testing

```bash
cd email-writer-sb
./mvnw test
```

### Frontend Testing

```bash
cd email-writer-react
npm run lint
npm test
```

## 📝 Code Style

### Java (Backend)

- Follow Java naming conventions
- Use meaningful variable and method names
- Add comments for complex logic
- Use Lombok annotations where appropriate
- Follow Spring Boot best practices

### JavaScript/React (Frontend)

- Use ES6+ features
- Follow React hooks best practices
- Use meaningful component and variable names
- Add PropTypes for component props
- Use Material-UI components consistently

### Extension (Chrome Extension)

- Follow Chrome Extension Manifest V3 guidelines
- Use meaningful function names
- Add error handling for API calls
- Test thoroughly in Gmail

## 🔒 Security

- Never commit API keys or sensitive data
- Use environment variables for configuration
- Validate all user inputs
- Follow security best practices for web applications

## 📄 Commit Messages

Use clear and descriptive commit messages:

```
feat: add new tone option for email generation
fix: resolve CORS issue in API endpoint
docs: update README with new installation steps
test: add unit tests for email service
refactor: improve error handling in frontend
```

## 🚀 Pull Request Process

1. Ensure your code follows the project's style guidelines
2. Add tests for new functionality
3. Update documentation if needed
4. Ensure all tests pass
5. Provide a clear description of your changes
6. Reference any related issues

## 📞 Getting Help

If you need help with contributing:

1. Check the existing issues and pull requests
2. Read the project documentation
3. Create an issue with your question
4. Join our community discussions

## 🎯 Areas for Contribution

- UI/UX improvements
- Additional tone options
- Performance optimizations
- Browser compatibility
- Documentation improvements
- Test coverage
- Security enhancements
- New features

Thank you for contributing to Email Writer! 🚀 