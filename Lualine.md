# Lualine Integration

MCPHub provides a status component for [lualine.nvim](https://github.com/nvim-lualine/lualine.nvim) that shows server status and activity.

## Setup

Add the MCPHub component to your lualine configuration:

```lua
require('lualine').setup {
    sections = {
        lualine_x = {
            {require('mcphub.extensions.lualine')},
        },
    },
}
```

## Status Indicators

The component shows different states:

1. **Connecting**
   - Shows warning state during server connection
   - Icon: ⚠️

2. **Connected**
   - Shows total number of active MCP servers
   - Example: "MCP(3)" for 3 connected servers

3. **Active**
   - Shows spinner during tool calls or resource access
   - Indicates ongoing MCP operations

## How It Works

For implementation details of the Lualine integration, see [mcphub/extensions/lualine.lua](https://github.com/ravitemer/mcphub.nvim/blob/main/lua/mcphub/extensions/lualine.lua)