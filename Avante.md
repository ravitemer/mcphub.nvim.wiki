# Avante Integration

MCPHub integrates with [Avante.nvim](https://github.com/yetone/avante.nvim) to provide MCP capabilities to your chat interface.

## Setup

Add MCP capabilities to Avante by configuring both plugins:

1. **MCPHub Configuration**:
```lua
require("mcphub").setup({
    -- This sets vim.g.mcphub_auto_approve to false by default (can also be toggled from the HUB UI with `ga`)
    auto_approve = false, 
})
```

2. **Avante Configuration**:
```lua
require("avante").setup({
    -- system_prompt as function ensures LLM always has latest MCP server state
    -- This is evaluated for every message, even in existing chats
    system_prompt = function()
        local hub = require("mcphub").get_hub_instance()
        return hub:get_active_servers_prompt()
    end,
    -- Using function prevents requiring mcphub before it's loaded
    custom_tools = function()
        return {
            require("mcphub.extensions.avante").mcp_tool(),
        }
    end,
})
```

## Tool Conflicts

MCPHub's built-in Neovim server provides most basic development tools by default. If you prefer using these built-in tools, you should disable the corresponding Avante tools to prevent duplication:

```lua
require("avante").setup({
    disabled_tools = {
        "list_files",    -- Built-in file operations
        "search_files",
        "read_file",
        "create_file",
        "rename_file",
        "delete_file",
        "create_dir",
        "rename_dir",
        "delete_dir",
        "bash",         -- Built-in terminal access
    },
})
```

Feel free to use whichever tools suit your workflow best.

## Auto-Approval


By default, whenever avante calls a `mcp` tool, it shows a confirm dialog with toolname, servername and arguments. To auto approve you can set `vim.g.mcphub_auto_approve` to true. You can set `config.auto_approve` to true to change the variable to true on setup. 

You can also toggle auto approval behavior from the HUB UI using `ga`.

```lua
require("mcphub").setup({
    -- This sets vim.g.mcphub_auto_approve to false by default (can also be toggled from the HUB UI with `ga`)
    auto_approve = false, 
})
```



## Usage

1. Start a chat in Avante
2. Tools from enabled MCP servers are available automatically
3. Resources can be accessed through their URIs


## MCP Hub + Avante + Figma

https://github.com/user-attachments/assets/e33fb5c3-7dbd-40b2-bec5-471a465c7f4d


## How It Works

The Avante integration works through a registered MCP tool that handles both tool calls and resource access. For implementation details, see [mcphub/extensions/avante.lua](https://github.com/ravitemer/mcphub.nvim/blob/main/lua/mcphub/extensions/avante.lua).