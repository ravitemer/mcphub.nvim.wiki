# Installation Guide

This guide will walk you through installing mcphub.nvim and setting up your configuration.

## Prerequisites

Make sure you've checked the [Requirements](Requirements) page and have all necessary dependencies installed.

## Installation Methods

### Using [lazy.nvim](https://github.com/folke/lazy.nvim)

Add the following to your Neovim configuration:

```lua
{
    "ravitemer/mcphub.nvim",
    dependencies = {
        "nvim-lua/plenary.nvim",  -- Required for Job and HTTP requests
    },
    -- cmd = "MCPHub", -- Optional: lazily start the hub when `MCPHub` is called
    build = "npm install -g mcp-hub@latest", -- Installs required mcp-hub npm module
    config = function()
        require("mcphub").setup({
            -- Required options
            port = 3000,  -- Port for MCP Hub server
            config = vim.fn.expand("~/mcpservers.json"),  -- Absolute path to config file

            -- Optional options
            on_ready = function(hub)
                -- Called when hub is ready
            end,
            on_error = function(err)
                -- Called on errors
            end,
            log = {
                level = vim.log.levels.WARN,
                to_file = false,
                file_path = nil,
                prefix = "MCPHub"
            },
        })
    end
}
```

## Configuration File Setup

1. Create a configuration file (e.g., `~/mcpservers.json`) with your MCP server settings:

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
    },
    "todoist": {
      "command": "npx",
      "args": ["-y", "@abhiz123/todoist-mcp-server"],
      "disabled": true,
      "env": {
        "TODOIST_API_TOKEN": "your-api-token-here"
      }
    }
  }
}
```

2. Make sure to set the correct path to this file in your mcphub.nvim setup configuration.

## Port Configuration

By default, mcphub.nvim uses port 3000. If you need to use a different port:

1. Check if the desired port is available:
   ```bash
   lsof -i :your_port
   ```
2. Update the port in your setup configuration
3. Ensure no other services are using the same port

## Verification

To verify your installation:

1. Restart Neovim
2. Run the command `:MCPHub`
3. The MCPHub interface should appear with your configured servers

## Troubleshooting Installation

If you encounter any issues during installation:

1. **Port Issues**
   ```bash
   lsof -i :3000  # Check if port is in use
   kill [pid]     # Kill process if needed
   ```

2. **Configuration File Issues**
   - Ensure the config path is absolute
   - Verify the file contains valid JSON
   - Check server-specific configuration requirements

3. **Server Validation**
   Use either:
   - [MCP Inspector](https://github.com/modelcontextprotocol/inspector) for GUI validation
   - [mcp-cli](https://github.com/wong2/mcp-cli) for command-line testing

For more detailed troubleshooting, visit our [Troubleshooting](Troubleshooting) page.

## Next Steps

Once installation is complete:
1. Check out the [Quick Start Guide](Quick-Start-Guide)
2. Learn about [Basic Configuration](Basic-Configuration)
3. Explore [MCP Servers Setup](MCP-Servers-Setup)

Need help? Start a [Discussion](https://github.com/ravitemer/mcphub.nvim/discussions) or check out our [Troubleshooting](Troubleshooting) guide.
