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

#### Usage Examples

1. **Basic Tool Usage**
   ```
   /tool mcp fetch get-data --url="https://api.example.com"
   ```

2. **Resource Access**
   ```
   /tool mcp github list-repos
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
                    local active_servers = 0
                    -- Count would come from hub instance in real implementation
                    return "MCP: " .. active_servers .. " active"
                end,
                icon = "🔌",
                color = { fg = "#98c379" }
            }
        }
    }
})
```

### Using galaxyline

```lua
local gl = require("galaxyline")
local condition = require("galaxyline.condition")
local section = gl.section

section.left[1] = {
    MCPStatus = {
        provider = function()
            local hub = require("mcphub").get_hub_instance()
            -- Status would come from hub instance
            return "MCP: Active"
        end,
        icon = "🔌",
        condition = condition.buffer_not_empty,
        highlight = { colors.green, colors.bg }
    }
}
```

## Telescope Integration

Create a custom Telescope picker for MCP servers:

```lua
local pickers = require("telescope.pickers")
local finders = require("telescope.finders")
local conf = require("telescope.config").values

local mcp_servers = function(opts)
    opts = opts or {}
    local hub = require("mcphub").get_hub_instance()
    
    pickers.new(opts, {
        prompt_title = "MCP Servers",
        finder = finders.new_table({
            results = {
                -- Server list would come from hub instance
                { name = "fetch", status = "active" },
                { name = "github", status = "stopped" }
            },
            entry_maker = function(entry)
                return {
                    value = entry,
                    display = entry.name .. " (" .. entry.status .. ")",
                    ordinal = entry.name
                }
            end
        }),
        sorter = conf.generic_sorter(opts),
        attach_mappings = function(prompt_bufnr, map)
            -- Add custom actions
            return true
        end
    }):find()
end

-- Register command
vim.api.nvim_create_user_command("TelescopeMCP", mcp_servers, {})
```

## Next Steps

- Check out the [API Reference](API-Reference) for more details
- Learn about [Server Configuration](MCP-Servers-Setup)
- See [Architecture](Architecture) for internal details

Need help? Visit our [Troubleshooting](Troubleshooting) guide or start a [Discussion](https://github.com/ravitemer/mcphub.nvim/discussions).
