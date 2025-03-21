# System Requirements

Before installing mcphub.nvim, ensure your system meets the following requirements:

## Core Requirements

- Neovim >= 0.8.0
- Node.js >= 18.0.0
- [plenary.nvim](https://github.com/nvim-lua/plenary.nvim)
- [mcp-hub](https://github.com/ravitemer/mcp-hub) (automatically installed via build command)

## MCP Server Requirements

Most MCP servers require these tools to be installed and accessible from your system PATH:

```bash
# Node.js Package Manager
npx --version    # Should be installed with Node.js

# Python Package Manager (for Python-based servers)
python --version  # Should be installed
pip --version    # Should be installed

# Universal Package Runner (for some servers)
uvx --version    # Should be installed
```

## Verifying Requirements

You can verify your system meets the requirements by running:

```bash
# Check Node.js version
node --version

# Check Python version (if needed)
python --version

# Check uvx installation (if needed)
uvx --version
```

### Common Issues

1. **Node.js Version Too Old**
   - Update Node.js using your system's package manager or [nvm](https://github.com/nvm-sh/nvm)
   - Follow the [Node.js download page](https://nodejs.org/) for official installation methods

2. **Missing Python**
   - Install Python from your system's package manager
   - Or download from the [official Python website](https://www.python.org/downloads/)

3. **Missing uvx**
   - Install uvx using the official installer:
     ```bash
     curl -LsSf https://astral.sh/uv/install.sh | sh
     ```

## Next Steps

Once you've confirmed your system meets these requirements:

1. Follow the [Installation](Installation) guide
2. Check out the [Quick Start Guide](Quick-Start-Guide)

If you encounter any issues, visit our [Troubleshooting](Troubleshooting) page.
