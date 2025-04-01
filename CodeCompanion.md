# CodeCompanion Integration

MCPHub integrates with [CodeCompanion.nvim](https://github.com/olimorris/codecompanion.nvim) to provide MCP capabilities and resource variables in your chat interface.

## Setup

1. **MCPHub Configuration**:
```lua
require("mcphub").setup({
    extensions = {
        codecompanion = {
            -- Show the mcp tool result in the chat buffer
            show_result_in_chat = true,
            -- Make chat #variables from MCP server resources
            make_vars = true,
        }
    }
})
```

2. **CodeCompanion Configuration**:
```lua
require("codecompanion").setup({
    strategies = {
        chat = {
            tools = {
                ["mcp"] = {
                    -- Prevent mcphub from loading before needed
                    callback = function() 
                        return require("mcphub.extensions.codecompanion") 
                    end,
                    description = "Call tools and resources from the MCP Servers",
                    opts = {
                        requires_approval = true,
                    }
                }
            }
        }
    }
})
```

## Features

### Resource Variables
When `make_vars = true`:
- MCP resources appear as #variables in chat
- Variables update in real-time through chat.variables table

![image](https://github.com/user-attachments/assets/fb04393c-a9da-4704-884b-2810ff69f59a)

* E.g LSP current file diagnostics

![image](https://github.com/user-attachments/assets/8aeaa5f6-f48a-46fd-b761-4f4e34aeb262)

### Tool Execution
- Use `vim.g.codecompanion_auto_tool_mode = true` or `gta` in chat for auto-approval
- Tools from all enabled MCP servers are available
- Resources can be accessed via their URIs

## Usage

1. To access server resources:
   - Use #variables directly in your chat
   - Variables are updated in real-time
   - Example: `#current_file_diagnostics` for LSP info

2. To use MCP server tools:
   - Provide @mcp tool in your first chat message
   - Only servers enabled at the time of @mcp usage will be available in that chat's system prompt

> **Note**: CodeCompanion doesn't reevaluate tools already added to a chat. So, any servers disabled or enabled doesn't reflect in the system prompt unless you create a new chat. However, `#variables` are always kept up-to-date by updating config.strategies.chat.variables which is used by `cmp`.

## MCP Hub + Codecompanion + Todoist

https://github.com/user-attachments/assets/cefce4bb-d07f-4423-8873-cf7d56656cd3


## How It Works

For implementation details of the CodeCompanion integration, see [mcphub/extensions/codecompanion.lua](https://github.com/ravitemer/mcphub.nvim/blob/main/lua/mcphub/extensions/codecompanion.lua)