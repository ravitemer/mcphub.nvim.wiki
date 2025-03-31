# Installation

## Requirements

- Neovim >= 0.8.0
- Node.js >= 18.0.0 (Required for mcp-hub server)
- [plenary.nvim](https://github.com/nvim-lua/plenary.nvim) (Required for HTTP and Job APIs)

## Understanding mcp-hub

MCPHub.nvim uses [mcp-hub](https://github.com/ravitemer/mcp-hub) as its underlying server. This Node.js package:
- Manages MCP servers through a REST API
- Starts an Express server for handling server operations
- Maintains server lifecycles and configurations

You can make mcp-hub available in three ways:
1. [Global Installation](#basic-installation) (Recommended, manual updates via npm)
2. [Bundled Binary](#using-bundled-binary) (Auto-updates with plugin)
3. [Custom Location](#custom-server-command) (Manual updates required)

## Basic Installation

Using [lazy.nvim](https://github.com/folke/lazy.nvim) with global mcp-hub:

```lua
{
    "ravitemer/mcphub.nvim",
    dependencies = {
        "nvim-lua/plenary.nvim",
    },
    cmd = "MCPHub",  -- lazy load by default
    build = "npm install -g mcp-hub@latest",  -- Installs globally
    config = function()
        require("mcphub").setup({
            -- Server configuration
            port = 37373,                    -- Port for MCP Hub Express API
            config = vim.fn.expand("~/.config/mcphub/servers.json"), -- Config file path
            
            native_servers = {}, -- add your native servers here
            -- Extension configurations
            extensions = {
                avante = {
                    auto_approve_mcp_tool_calls = false, -- Auto approve tool calls
                },
                codecompanion = {
                    show_result_in_chat = true,  -- Show tool results in chat
                    make_vars = true,            -- Create chat variables from resources
                },
            },
            
            -- UI configuration
            ui = {
                window = {
                    width = 0.8,      -- Window width (0-1 ratio)
                    height = 0.8,     -- Window height (0-1 ratio)
                    border = "rounded", -- Window border style
                    relative = "editor", -- Window positioning
                    zindex = 50,      -- Window stack order
                },
            },
            
            -- Event callbacks
            on_ready = function(hub) end,  -- Called when hub is ready
            on_error = function(err) end,  -- Called on errors
            
            -- Logging configuration
            log = {
                level = vim.log.levels.WARN,  -- Minimum log level
                to_file = false,              -- Enable file logging
                file_path = nil,              -- Custom log file path
                prefix = "MCPHub"             -- Log message prefix
            }
        })
    end,
}
```

## Using Bundled Binary

For environments where global npm installation isn't possible:

```lua
{
    "ravitemer/mcphub.nvim",
    dependencies = {
        "nvim-lua/plenary.nvim",
    },
    cmd = "MCPHub",
    build = "bundled_build.lua",  -- Bundles mcp-hub locally
    config = function()
        require("mcphub").setup({
            use_bundled_binary = true,  -- Use local binary
            -- ... rest of config as shown above
        })
    end,
}
```

The bundled approach keeps mcp-hub up-to-date automatically whenever the plugin is updated.

## Custom Server Command

For custom mcp-hub location or development (requires manual updates):

```lua
require("mcphub").setup({
    cmd = "node",
    cmdArgs = {"/path/to/node_modules/mcp-hub/dist/cli.js"},
    -- ... rest of config as shown above
})
```

## Configuration Options in Detail

### Server Options

- **port** (default: 37373)
  - Port where mcp-hub starts its Express server
  - MCPHub.nvim uses this port to:
    - Get available servers and their status
    - Make tool calls and fetch resources
    - Manage server lifecycle
  - If occupied, see [Troubleshooting](Troubleshooting#port-issues)

- **config** (default: "~/.config/mcphub/servers.json")
  - Path to server configuration file
  - Created automatically if not present
  - See [Configuration File](Configuration-File) for format

### Extension Options

- **extensions.avante**
  - `auto_approve_mcp_tool_calls`: Auto-approve tool requests
  - See [Avante Setup](Avante) for details

- **extensions.codecompanion**
  - `show_result_in_chat`: Show tool outputs in chat
  - `make_vars`: Create variables from resources
  - See [CodeCompanion Setup](CodeCompanion) for details

### UI Options

- **ui.window**
  - Control MCPHub window appearance
  - `width/height`: Numbers (0-1 for ratio, raw numbers, or percentages)
  - `border`: Window border style
  - `relative`: Window positioning
  - `zindex`: Stack order

### Log Options

- **log**
  - `level`: Minimum log level (ERROR, WARN, INFO, DEBUG)
  - `to_file`: Enable file logging
  - `file_path`: Custom log file location
  - `prefix`: Log message prefix

## Verifying Installation

1. Open Neovim
2. Run `:MCPHub`
3. Check server status in UI
4. Check logs view (press `L`) for any startup issues

For issues, see [Troubleshooting](Troubleshooting).