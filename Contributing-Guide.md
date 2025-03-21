# Contributing Guide

Thank you for your interest in contributing to mcphub.nvim! This guide will help you get started with development and understand our contribution process.

## Getting Started

### Prerequisites

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/your-username/mcphub.nvim.git
   cd mcphub.nvim
   ```

2. Install development dependencies:
   - Neovim >= 0.8.0
   - Node.js >= 18.0.0
   - [plenary.nvim](https://github.com/nvim-lua/plenary.nvim)

3. Set up your development environment:
   ```bash
   # Install npm dependencies
   npm install
   
   # Install test dependencies
   npm install -g mcp-hub@latest
   ```

## Development Workflow

### Project Structure

```
mcphub.nvim/
├── lua/                    # Main plugin code
│   └── mcphub/
│       ├── init.lua       # Plugin entry point
│       ├── hub.lua        # Hub implementation
│       ├── ui/            # UI components
│       ├── utils/         # Utility functions
│       └── extensions/    # Plugin extensions
├── doc/                   # Documentation
├── tests/                # Test files
└── wiki/                 # Wiki documentation
```

### Coding Standards

1. **Lua Style Guide**
   - Use StyleLua for formatting
   - Follow the project's existing style
   - Use meaningful variable names
   - Add comments for complex logic

2. **Commit Messages**
   - Use present tense ("Add feature" not "Added feature")
   - Keep first line under 50 characters
   - Reference issues/PRs where appropriate

3. **Documentation**
   - Update relevant documentation
   - Include code examples
   - Document new features

### Development Process

1. **Create a Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes**
   - Write code
   - Add tests
   - Update documentation

3. **Run Tests**
   ```bash
   make test
   ```

4. **Format Code**
   ```bash
   stylua .
   ```

## Pull Request Process

1. **Prepare Your Changes**
   - Ensure all tests pass
   - Format code with StyleLua
   - Update documentation
   - Add tests for new features

2. **Create Pull Request**
   - Use the PR template
   - Describe your changes
   - Link related issues
   - Include test results

3. **Review Process**
   - Address review comments
   - Keep PR focused and small
   - Update based on feedback

## Types of Contributions

### 1. Bug Fixes
- Identify root cause
- Add regression test
- Document fix
- Update changelog

### 2. Features
- Discuss in issues first
- Plan implementation
- Add documentation
- Include tests

### 3. Documentation
- Fix typos/errors
- Add examples
- Improve clarity
- Update wiki

### 4. Tests
- Add missing tests
- Improve coverage
- Fix flaky tests
- Add edge cases

## Testing Guidelines

### Writing Tests

```lua
-- Example test
describe("hub", function()
    it("should initialize correctly", function()
        local hub = require("mcphub").get_hub_instance()
        assert.is_not_nil(hub)
    end)
end)
```

### Test Categories

1. **Unit Tests**
   - Test individual functions
   - Mock dependencies
   - Focus on edge cases

2. **Integration Tests**
   - Test component interactions
   - Use real dependencies
   - Test workflows

3. **UI Tests**
   - Test user interactions
   - Verify visual elements
   - Check state changes

### Running Tests

```bash
# Run all tests
make test

# Run specific test file
make test TEST_FILE=tests/mcphub/api_spec.lua

# Run with coverage
make coverage
```

## Documentation

### Types of Documentation

1. **Code Documentation**
   - Function documentation
   - Module overview
   - Usage examples

2. **Wiki Pages**
   - User guides
   - API reference
   - Examples

3. **Inline Comments**
   - Complex logic explanation
   - Important notes
   - TODOs

### Writing Documentation

- Use clear language
- Include examples
- Link related docs
- Keep updated

## Best Practices

1. **Code Quality**
   - Write clear, maintainable code
   - Follow project patterns
   - Use meaningful names
   - Add comments where needed

2. **Testing**
   - Write tests first
   - Cover edge cases
   - Keep tests focused
   - Mock external services

3. **Documentation**
   - Document as you code
   - Include examples
   - Keep docs current
   - Use standard formats

## Getting Help

- Join [Discussions](https://github.com/ravitemer/mcphub.nvim/discussions)
- Check [Issues](https://github.com/ravitemer/mcphub.nvim/issues)
- Ask questions in PR reviews

## Code of Conduct

We follow a standard code of conduct. Please:
- Be respectful and inclusive
- Focus on the issue, not the person
- Help others learn and grow
- Work collaboratively

For more details, see our [Code of Conduct](CODE_OF_CONDUCT.md).

## License

By contributing, you agree that your contributions will be licensed under the MIT License. See [LICENSE.md](LICENSE.md) for details.
