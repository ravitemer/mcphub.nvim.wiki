# Example Servers

MCPHub includes two built-in native servers that demonstrate best practices and provide essential functionality.

## Neovim Server

The Neovim server provides access to Neovim's API through MCP tools and resources.

### Tools
```lua
-- Example: File write tool
{
    name = "write_file",
    description = "Write content to a file",
    inputSchema = {
        type = "object",
        properties = {
            path = {
                type = "string",
                description = "Path to write to"
            },
            content = {
                type = "string",
                description = "Content to write"
            }
        }
    },
    handler = function(req, res)
        -- Implementation in lua/mcphub/native/neovim/files/write.lua
    end
}

-- Example: LSP tool
{
    name = "get_diagnostics",
    description = "Get LSP diagnostics for current buffer",
    inputSchema = {},
    handler = function(req, res)
        -- Implementation in lua/mcphub/native/neovim/lsp.lua
    end
}
```

### Resources
```lua
-- Example: Buffer content resource
{
    name = "buffer_content",
    uri = "buffer://current/content",
    description = "Get current buffer content",
    handler = function(req, res)
        -- Implementation in lua/mcphub/native/neovim/files/buffer.lua
    end
}

-- Example: LSP diagnostics resource
{
    name = "diagnostics",
    uri = "lsp://diagnostics/current",
    description = "Get LSP diagnostics for current file",
    handler = function(req, res)
        -- Implementation in lua/mcphub/native/neovim/lsp.lua
    end
}
```

### Resource Templates
```lua
-- Example: Buffer line template
{
    name = "buffer_line",
    uriTemplate = "buffer://{bufnr}/line/{line}",
    description = "Get specific line from buffer",
    handler = function(req, res)
        -- Implementation in lua/mcphub/native/neovim/files/buffer.lua
    end
}
```

## MCPHub Server

The MCPHub server provides documentation and implementation details through resources.

### Resources
```lua
-- Example: Guide resource
{
    name = "guide",
    uri = "mcphub://guide/native-servers",
    description = "Guide for creating native MCP servers",
    handler = function(req, res)
        -- Implementation in lua/mcphub/native/mcphub/guide.lua
    end
}
```

## Best Practices

1. **Organization**
   - Group related tools/resources in modules
   - Use consistent naming patterns
   - Keep handlers focused and simple

2. **Error Handling**
```lua
handler = function(req, res)
    local ok, result = pcall(risky_operation)
    if not ok then
        return res:error(result)
    end
    return res:text(result):send()
end
```

3. **Resource URIs**
   - Use descriptive paths: `domain://category/item`
   - Template parameters in curly braces: `{param}`
   - Document parameter requirements

4. **Response Types**
```lua
-- Text response
res:text("Operation successful"):send()

-- Multiple content types
res:text("Operation result")
   :image(image_data, "image/png")
   :send()

-- Error with details
res:error("Operation failed", {
    code = "FILE_NOT_FOUND",
    path = file_path
})
```

5. **Context Usage**
```lua
handler = function(req, res)
    -- Access editor info
    local bufnr = req.editor_info.bufnr
    local cursor = req.editor_info.cursor

    -- Access caller info
    local caller_type = req.caller.type

    -- Access server state
    local server_name = req.server.name
end
```

6. **Documentation**
   - Detailed descriptions for tools/resources
   - Example values in schemas
   - Clear error messages

See the [source code](https://github.com/ravitemer/mcphub.nvim/tree/main/lua/mcphub/native) for complete implementations.