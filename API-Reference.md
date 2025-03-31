# API Reference

MCPHub provides a comprehensive API for interacting with MCP servers and managing their state.

## Hub Instance

Get the hub instance to interact with servers:
```lua
local hub = require("mcphub").get_hub_instance()
```

## Active Servers

Get list of active servers with their enabled capabilities:
```lua
local servers = hub:get_servers()
-- Returns only active servers with their currently enabled tools and resources
```

## Tool Operations

### Call Tool (Sync)
```lua
local response, err = hub:call_tool(
    "server-name",    -- Server name
    "tool-name",      -- Tool name
    {                 -- Tool arguments
        param1 = "value1"
    },
    {                 -- Options
        parse_response = true, -- Parse MCP protocol response types
        caller = {           -- Optional caller info
            type = "avante"
        }
    }
)
-- When parse_response = true:
-- response.text: Text content
-- response.images: Array of image data
-- response.blobs: Array of binary data
```

### Call Tool (Async)
```lua
hub:call_tool(
    "server-name",
    "tool-name",
    {
        param1 = "value1"
    },
    {
        parse_response = true,
        callback = function(response, err)
            -- Handle response.text, response.images, response.blobs
        end
    }
)
```

## Resource Operations

### Access Resource (Sync)
```lua
local response, err = hub:access_resource(
    "server-name",         -- Server name
    "resource://uri",      -- Resource URI
    {                      -- Options
        parse_response = true -- Parse MCP protocol response types
    }
)
-- When parse_response = true:
-- response.text: Text content
-- response.images: Array of image data
-- response.blobs: Array of binary data
```

### Access Resource (Async)
```lua
hub:access_resource(
    "server-name",
    "resource://uri",
    {
        parse_response = true,
        callback = function(response, err)
            -- Handle response.text, response.images, response.blobs
        end
    }
)
```

## State Access

Access MCPHub's internal state:
```lua
local State = require("mcphub.state")

-- Access any part of MCPHub's state
State.config          -- Current configuration
State.servers         -- All server information
State.ui             -- UI state
State.extensions     -- Extension states
```

## Prompt Helpers

Get system prompt components:
```lua
local prompts = hub:get_prompts()
-- prompts.active_servers: Lists active servers
-- prompts.use_mcp_tool: Tool usage instructions
-- prompts.access_mcp_resource: Resource access instructions
```

## Native Server Management

### Add Tool
```lua
require("mcphub").add_tool(
    "server-name",
    {
        name = "tool-name",
        description = "Tool description",
        inputSchema = {
            type = "object",
            properties = {
                param = {
                    type = "string",
                    description = "Parameter description"
                }
            }
        },
        handler = function(req, res)
            res:text("Result"):send()
        end
    }
)
```

### Add Resource
```lua
require("mcphub").add_resource(
    "server-name",
    {
        name = "resource-name",
        uri = "resource://uri",
        description = "Resource description",
        handler = function(req, res)
            res:text("Data"):send()
        end
    }
)
```

### Add Resource Template
```lua
require("mcphub").add_resource_template(
    "server-name",
    {
        name = "template-name",
        uriTemplate = "resource://{param}",
        description = "Template description",
        handler = function(req, res)
            res:text("Data for " .. req.params.param):send()
        end
    }
)
```

## Response Types

Handlers can return:
```lua
-- Text response
res:text("Simple text"):send()

-- Error response
res:error("Error message")

-- MCP protocol response types are automatically parsed when parse_response = true
```

## Events

### Setup Events
```lua
require("mcphub").setup({
    on_ready = function(hub)
        -- Called when hub is ready
    end,
    on_error = function(err)
        -- Called on errors
    end
})