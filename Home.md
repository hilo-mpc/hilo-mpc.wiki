# Contributing to HILO-MPC

Welcome to the HILO-MPC project! We appreciate your interest in contributing to our machine learning-supported optimal control and estimation toolbox. This guide will help you get started with contributing effectively.

## 🏗️ Repository Structure

We use a **simplified GitHub Flow** for streamlined development:

### Branch Structure
- **`master`**: Main branch with stable code (protected)
- **`feature/*`**: New features, enhancements, and documentation updates
- **`fix/*`**: Bug fixes, typos, and small improvements

### Workflow
1. **All development**: Create feature branches from `master`
2. **Pull Requests**: Always target `master` branch
3. **Direct releases**: Tag releases directly from `master`

```bash
# Simple workflow example
git checkout master
git pull origin master
git checkout -b feature/your-feature-name
# ... make changes ...
git push origin feature/your-feature-name
# Create PR to master
```

## 🚀 Getting Started

### Prerequisites
- **Python >=3.10** (we dropped Python 3.9 support in v2.0.0)
- **Poetry** for dependency management
- **Git** with proper configuration

### Development Setup
```bash
# Clone the repository
git clone https://github.com/hilo-mpc/hilo-mpc.git
cd hilo-mpc

# Install Poetry dependencies
poetry install

# Install with all extras for full development
poetry install -E ml -E viz -E tensorflow -E pytorch

# Activate the environment
poetry shell

# Run tests to verify setup
poetry run pytest
```

## 🛠️ Development Guidelines

### Code Standards
- **PEP 8**: Follow Python style guidelines
- **Type Hints**: Use type annotations where appropriate
- **Docstrings**: Document all public functions and classes
- **Testing**: Write tests for new functionality

### Dependencies
- **Core Dependencies**: Keep minimal (CasADi, NumPy, SciPy)
- **Optional Dependencies**: Use extras system (`ml`, `viz`, `tensorflow`, `pytorch`)
- **Version Constraints**: Be specific about compatibility requirements

### Testing
```bash
# Run all tests
poetry run pytest

# Run with coverage
poetry run pytest --cov=hilo_mpc

# Run specific test categories
poetry run pytest tests/test_NMPC.py
```

## 📝 Contributing Process

### 1. Issues First
- **Check existing issues** before creating new ones
- **Use issue templates** for bug reports and feature requests  
- **Discuss major changes** in issues before implementing

### 2. Branch Creation
```bash
# For new features (including documentation)
git checkout master
git pull origin master
git checkout -b feature/descriptive-name

# For bug fixes and small improvements
git checkout master
git pull origin master
git checkout -b fix/issue-description
```

### 3. Development
- **Make focused commits** with clear messages
- **Follow conventional commits** format when possible:
  ```
  feat: add new MPC controller variant
  fix: resolve numerical stability in estimation
  docs: update installation instructions
  test: add integration tests for hybrid models
  ```

### 4. Pull Requests
- **Target `master` branch** always
- **Fill out PR template** completely
- **Link related issues** using `Fixes #123` or `Closes #456`
- **Ensure CI passes** (all tests, linting)
- **Request review** from maintainers

### PR Checklist
- [ ] Code follows style guidelines
- [ ] Tests added/updated for changes
- [ ] Documentation updated if needed
- [ ] No breaking changes (or clearly documented)
- [ ] Version bumped if necessary

## 🔒 Security

### Reporting Vulnerabilities
- **Private disclosure**: Email maintainers for security issues
- **Dependency updates**: Use Dependabot alerts as guidance
- **Security fixes**: Use `fix/security-*` or `fix/dependabot-*` branches

### Recent Security Updates
- **Keras >=3.11.3**: Required to fix safe_mode bypass vulnerability
- **Python >=3.10**: Minimum version for security dependencies

## 📚 Documentation

### Building Documentation
```bash
# Navigate to docs directory
cd docs

# Build HTML documentation
poetry run make html

# View locally
open build/html/index.html  # macOS
start build/html/index.html # Windows
```

### Documentation Standards
- **Sphinx format**: Use reStructuredText
- **API docs**: Auto-generated from docstrings
- **Examples**: Include Jupyter notebooks in `docs/examples/`
- **Installation**: Keep instructions current with Poetry setup

## 🏷️ Releases

### Versioning
We follow [Semantic Versioning](https://semver.org/):
- **MAJOR** (v2.0.0): Breaking changes (e.g., dropped Python 3.9)
- **MINOR** (v2.1.0): New features, backward compatible
- **PATCH** (v2.0.1): Bug fixes, backward compatible

### Release Process
1. **Ensure master is ready**: All features merged and tested
2. **Update version**: In `pyproject.toml`
3. **Update CHANGELOG**: Document all changes
4. **Create and push tag**: 
   ```bash
   git tag v2.1.0
   git push origin v2.1.0
   ```
5. **Automated deployment**: Documentation and PyPI publishing triggered

### Automated Processes
- **Documentation**: Deploys automatically on version tags
- **PyPI publishing**: Automated via GitHub Actions on releases
- **Dependency updates**: Monitored via Dependabot

## 🤝 Community Guidelines

### Communication
- **Be respectful** and inclusive
- **Ask questions** in issues or discussions
- **Help others** when you can
- **English language** for all communications

### Code of Conduct
- **Professional behavior** expected
- **Constructive feedback** encouraged
- **Zero tolerance** for harassment or discrimination

## 📞 Getting Help

### Resources
- **Documentation**: https://hilo-mpc.github.io/hilo-mpc/
- **Issues**: For bugs and feature requests
- **Discussions**: For questions and general help
- **Email**: Maintainers for private/security issues

### Maintainers
- Bruno Morabito  
- Johannes Pohlodek
---

Thank you for contributing to HILO-MPC! 🎉