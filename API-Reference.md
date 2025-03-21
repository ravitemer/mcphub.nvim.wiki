# API Reference

This page documents the Lua API available in mcphub.nvim for programmatic interaction with MCP servers.

## Hub Instance

### Getting the Hub Instance

```lua
local hub = require("mcphub").get_hub_instance()
```

### Hub Methods

#### call_tool

Call an MCP server tool.

```lua
-- Synchronous usage
local response, err = hub:call_tool(
    server_name,  -- string: Name of the MCP server
    tool_name,    -- string: Name of the tool to call
    arguments,    -- table: Tool arguments
    options       -- table: Call options (optional)
)

-- Asynchronous usage
hub:call_tool(
    server_name,  -- string: Name of the MCP server
    tool_name,    -- string: Name of the tool to call
    arguments,    -- table: Tool arguments
    {
        callback = function(response, err)
            -- Handle response
        end,
        return_text = true  -- Parse response to LLM-suitable text
    }
)
```

#### access_resource

Access an MCP server resource.

```lua
local response, err = hub:access_resource(
    server_name,  -- string: Name of the MCP server
    uri,         -- string: Resource URI
    options      -- table: Access options (optional)
)
```

#### get_prompts

Get helper texts for system prompts.

```lua
local prompts = hub:get_prompts()
-- Returns:
-- prompts.active_servers: Lists currently active servers
-- prompts.use_mcp_tool: Instructions for tool usage with example
-- prompts.access_mcp_resource: Instructions for resource access with example
```

#### get_active_servers_prompt

Get a formatted prompt listing active servers.

```lua
local prompt = hub:get_active_servers_prompt()
```

## Examples

### Basic Tool Usage

```lua
-- Get the hub instance
local hub = require("mcphub").get_hub_instance()

-- Call a tool synchronously
local response, err = hub:call_tool("server-name", "tool-name", {
    param1 = "value1",
    param2 = "value2"
}, {
    return_text = true
})

if err then
    print("Error:", err)
else
    print("Response:", response)
end
```

### Asynchronous Tool Usage

```lua
local hub = require("mcphub").get_hub_instance()

hub:call_tool("server-name", "tool-name", {
    param1 = "value1"
}, {
    return_text = true,
    callback = function(response, err)
        if err then
            print("Error:", err)
        else
            print("Response:", response)
        end
    end
})
```

### Resource Access

```lua
local hub = require("mcphub").get_hub_instance()

local response, err = hub:access_resource(
    "server-name",
    "resource://uri",
    { return_text = true }
)

if err then
    print("Error:", err)
else
    print("Resource:", response)
end
```

## Integration Examples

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

## Plugin Development

When developing plugins that use mcphub.nvim:

1. Add dependency:
```lua
{
    "your-plugin",
    dependencies = {
        "ravitemer/mcphub.nvim",
    }
}
```

2. Get hub instance:
```lua
local hub = require("mcphub").get_hub_instance()
```

3. Use the API methods as needed

## Error Handling

The API methods return errors in a Lua-friendly way:

```lua
local response, err = hub:call_tool(...)
if err then
    -- Handle error
end
```

Common error types:
- Server not ready
- Invalid parameters
- Connection issues
- Tool execution failures

## Best Practices

1. **Error Handling**
   - Always check for errors
   - Provide meaningful error messages
   - Handle failures gracefully

2. **Asynchronous Operations**
   - Use callbacks for long-running operations
   - Don't block the UI thread
   - Handle timeout cases

3. **Resource Management**
   - Clean up resources properly
   - Handle disconnections
   - Verify server state

4. **Testing**
   - Test both success and failure cases
   - Mock server responses when testing
   - Validate parameters

## See Also

- [Architecture](Architecture) for internal details
- [Contributing Guide](Contributing-Guide) for development setup
- [MCP Servers Setup](MCP-Servers-Setup) for server configuration
