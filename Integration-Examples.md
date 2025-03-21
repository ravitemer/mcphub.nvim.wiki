# Integration Examples

This page provides detailed examples of integrating mcphub.nvim with other plugins and tools.

## Chat Plugin Integrations

### CodeCompanion Integration

CodeCompanion is a Neovim chat plugin that provides conversational AI capabilities. Here's how to integrate mcphub.nvim:

```lua
{
  "olimorris/codecompanion.nvim",
  dependencies = {
    "nvim-lua/plenary.nvim",
    "nvim-treesitter/nvim-treesitter",
    "ravitemer/mcphub.nvim"
  },
  config = function()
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
  end
}
```

### Avante Integration

Avante is another powerful chat plugin. Here's how to integrate mcphub.nvim:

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

⚠️ **Note**: You may need to [disable any built-in Avante tools](https://github.com/yetone/avante.nvim#disable-tools) that might conflict with enabled MCP servers.

## Custom Integrations

### Creating a Custom Command

```lua
-- In your init.lua or plugin
local hub = require("mcphub").get_hub_instance()

vim.api.nvim_create_user_command("FetchData", function(opts)
    hub:call_tool("fetch", "get-data", {
        url = opts.args
    }, {
        callback = function(response, err)
            if err then
                vim.notify("Error: " .. err, vim.log.levels.ERROR)
                return
            end
            -- Handle response
            vim.notify("Data fetched successfully!", vim.log.levels.INFO)
        end
    })
end, {
    nargs = 1,
    desc = "Fetch data from URL"
})
```

Usage:
```vim
:FetchData https://api.example.com
```

### Creating a Custom Keybinding

```lua
vim.keymap.set("n", "<leader>fd", function()
    local hub = require("mcphub").get_hub_instance()
    
    -- Get URL under cursor
    local url = vim.fn.expand("<cfile>")
    
    hub:call_tool("fetch", "get-data", {
        url = url
    }, {
        callback = function(response, err)
            if err then
                vim.notify("Error: " .. err, vim.log.levels.ERROR)
                return
            end
            -- Create new buffer with response
            vim.cmd("new")
            local buf = vim.api.nvim_get_current_buf()
            vim.api.nvim_buf_set_lines(buf, 0, -1, false, vim.split(response, "\n"))
        end
    })
end, {
    desc = "Fetch data from URL under cursor"
})
```

### Auto Commands Integration

```lua
-- Automatically fetch repository info when opening a GitHub URL
vim.api.nvim_create_autocmd("BufReadPre", {
    pattern = "*.md",
    callback = function()
        local hub = require("mcphub").get_hub_instance()
        local file = vim.fn.expand("<afile>")
        
        -- Check file content for GitHub URLs
        local content = vim.fn.readfile(file)
        for _, line in ipairs(content) do
            local url = line:match("https://github.com/([^%)%s]+)")
            if url then
                hub:call_tool("github", "get-repo", {
                    repo = url
                }, {
                    callback = function(response, err)
                        if not err then
                            vim.notify("Repository info fetched!", vim.log.levels.INFO)
                        end
                    end
                })
            end
        end
    end
})
```

## Status Line Integration

### Using lualine

```lua
require("lualine").setup({
    sections = {
        lualine_c = {
            {
                function()
                    local hub = require("mcphub").get_hub_instance()
                    local state = hub:get_state()
                    local active_servers = #(state.server_state.servers or {})
                    return "MCP: " .. active_servers .. " active"
                end,
                icon = "🔌",
                color = { fg = "#98c379" }
            }
        }
    }
})
```

## Next Steps

- Check out the [API Reference](API-Reference) for more details
- Learn about [Server Configuration](MCP-Servers-Setup)
- See [Architecture](Architecture) for internal details

Need help? Visit our [Troubleshooting](Troubleshooting) guide or start a [Discussion](https://github.com/ravitemer/mcphub.nvim/discussions).
