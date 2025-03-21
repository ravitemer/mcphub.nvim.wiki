# Quick Start Guide

This guide will help you get started with mcphub.nvim after installation. We'll cover basic usage and common operations.

## Opening MCPHub

After [installation](Installation), you can access MCPHub with a single command:

```vim
:MCPHub
```

This opens the MCPHub interface where you can manage your MCP servers and tools.

## Basic Operations

### Managing Servers

In the MCPHub interface, you can:

1. **View Server Status**
   - Green status indicator: Server is running
   - Red status indicator: Server is stopped
   - Yellow status indicator: Server is starting/stopping

2. **Start/Stop Servers**
   - Use `<CR>` (Enter) on a server to toggle its state
   - Server state persists across Neovim restarts

3. **Enable/Disable Tools**
   - Toggle specific tools with `<CR>` in the tools view
   - Disabled tools won't consume tokens/resources

### Common Commands

Here are some basic operations you can perform:

```lua
-- Get the hub instance
local hub = require("mcphub").get_hub_instance()

-- Call a tool synchronously
local response, err = hub:call_tool("server-name", "tool-name", {
    param1 = "value1"
}, {
    return_text = true
})

-- Call a tool asynchronously
hub:call_tool("server-name", "tool-name", {
    param1 = "value1"
}, {
    return_text = true,
    callback = function(response, err)
        -- Handle response
    end
})

-- Access a resource
local response, err = hub:access_resource("server-name", "resource://uri", {
    return_text = true
})
```

## Integration Examples

### 1. With CodeCompanion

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

### 2. With Avante

```lua
require("avante").setup({
    system_prompt = function()
        local hub = require("mcphub").get_hub_instance()
        return hub:get_active_servers_prompt()
    end,
    custom_tools = function()
        return {
            require("mcphub.extensions.avante").mcp_tool(),
        }
    end,
})
```

## Using the Marketplace

1. Open MCPHub (`:MCPHub`)
2. Navigate to the Marketplace tab
3. Browse available servers
4. Filter by category or search
5. Click on a server for details
6. Use one-click installation with Avante/CodeCompanion

## Next Steps

To dive deeper:

1. Explore [Configuration](Configuration) options
2. Check out [Integration Examples](Integration-Examples)
3. Learn about [MCP Servers Setup](MCP-Servers-Setup)

## Common Issues

If you encounter issues:

1. Check server status in MCPHub UI
2. Verify port availability
3. Check logs in the Logs view
4. Consult the [Troubleshooting](Troubleshooting) guide

For more detailed information about any feature, check the corresponding section in our wiki navigation.
