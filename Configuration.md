# Configuration Guide

This guide covers detailed configuration options for mcphub.nvim and MCP servers.

## Navigation
- [Basic Configuration](Basic-Configuration)
- [MCP Servers Setup](MCP-Servers-Setup)
- [Advanced Settings](Advanced-Settings)

## Basic Configuration

The plugin requires minimal configuration through the `setup` function:

```lua
require("mcphub").setup({
    -- Required options
    port = 3000,         -- Port for MCP Hub server
    config = vim.fn.expand("~/mcpservers.json"),  -- Absolute path to config file
})
```

That's all you need to get started! Additional options like `on_ready`, `on_error`, and logging are available for advanced usage.

## MCP Server Configuration

The configuration file (default: `~/mcpservers.json`) defines your MCP servers:

```json
{
  "mcpServers": {
    "server-name": {
      "command": "command-to-run",
      "args": ["array", "of", "arguments"],
      "disabled": false,
      "env": {
        "ENV_VAR": "value"
      },
      "customInstructions": {
        "disabled": false,
        "text": "Custom instructions for this server"
      }
    }
  }
}
```

### Configuration Options

Each server entry supports:

- `command` (required): Command to start the server
- `args` (required): Arguments for the command
- `disabled` (optional): Whether the server is disabled by default
- `env` (optional): Environment variables for the server
  - Setting a value to `null` will fallback to `process.env.ENV_VAR`
- `customInstructions` (optional): Object containing:
  - `disabled`: Boolean to enable/disable custom instructions
  - `text`: The custom instructions text for the server

## Example Configurations

### Basic Server

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
    }
  }
}
```

### Server with Environment Variables

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["@user/github-mcp-server"],
      "env": {
        "GITHUB_TOKEN": null,  // Will use process.env.GITHUB_TOKEN
        "CUSTOM_VAR": "custom-value"  // Uses this specific value
      }
    }
  }
}
```

### Server with Custom Instructions

```json
{
  "mcpServers": {
    "todoist": {
      "command": "npx",
      "args": ["-y", "@abhiz123/todoist-mcp-server"],
      "disabled": true,
      "env": {
        "TODOIST_API_TOKEN": null  // Will use process.env.TODOIST_API_TOKEN
      },
      "customInstructions": {
        "disabled": false,
        "text": "When creating tasks, always include a due date"
      }
    }
  }
}
```

## Plugin Extension Configuration

### CodeCompanion Integration

```lua
require("codecompanion").setup({
    strategies = {
        chat = {
            tools = {
                ["mcp"] = {
                    callback = function() 
                        return require("mcphub.extensions.codecompanion") 
                    end,
                    description = "Call tools and resources from MCP Servers",
                    opts = {
                        requires_approval = true,
                    }
                }
            }
        }
    }
})
```

### Avante Integration

```lua
require("avante").setup({
    -- Dynamic system prompt with active servers
    system_prompt = function()
        local hub = require("mcphub").get_hub_instance()
        return hub:get_active_servers_prompt()
    end,
    -- Load MCP tool dynamically
    custom_tools = function()
        return {
            require("mcphub.extensions.avante").mcp_tool(),
        }
    end,
})
```

## Advanced Configuration

### Logging

Configure detailed logging for troubleshooting:

```lua
require("mcphub").setup({
    port = 3000,
    config = vim.fn.expand("~/mcpservers.json"),
    log = {
        level = vim.log.levels.DEBUG,  -- More verbose logging
        to_file = true,               -- Enable file logging
        file_path = "~/mcphub.log",   -- Custom log path
        prefix = "MCPHub"             -- Log prefix
    },
})
```

### Custom Event Handlers

```lua
require("mcphub").setup({
    port = 3000,
    config = vim.fn.expand("~/mcpservers.json"),
    on_ready = function(hub)
        -- Initialize extensions
        -- Set up custom commands
        -- Configure automated tasks
    end,
    on_error = function(err)
        -- Custom error handling
        vim.notify("MCPHub Error: " .. err, vim.log.levels.ERROR)
    end,
})
```

## Next Steps

- Learn about [MCP Servers Setup](MCP-Servers-Setup)
- Explore [Advanced Settings](Advanced-Settings)
- Check [Integration Examples](Integration-Examples)

Need help? Visit our [Troubleshooting](Troubleshooting) guide or start a [Discussion](https://github.com/ravitemer/mcphub.nvim/discussions).
