# Using Request Context

MCP handlers receive rich context information through the request object. Understanding these contexts helps in creating more powerful and context-aware tools.

## Editor Context

The `req.editor_info` provides comprehensive editor state information:

```lua
---@class BufferInfo
---@field name string Buffer name
---@field filename string Full file path
---@field windows number[] Window IDs containing this buffer
---@field winnr number Current window number
---@field cursor_pos number[] Cursor position [row, col]
---@field filetype string Buffer filetype
---@field line_count number Total lines in buffer
---@field is_visible boolean Is buffer visible
---@field is_modified boolean Has unsaved changes
---@field is_loaded boolean Is buffer loaded
---@field lastused number Last used timestamp
---@field bufnr number Buffer number

---@class EditorInfo
---@field last_active BufferInfo Currently active buffer info
---@field buffers BufferInfo[] All buffer information

-- Example usage
handler = function(req, res)
    local info = req.editor_info
    local active = info.last_active
    
    -- Access current buffer info
    local content = string.format(
        "Current file: %s\n" ..
        "Type: %s\n" ..
        "Cursor: %d,%d",
        active.filename,
        active.filetype,
        active.cursor_pos[1],
        active.cursor_pos[2]
    )
    res:text(content):send()
end
```

## Caller Context

The `req.caller` identifies which extension made the request:

```lua
req.caller = {
    type = "avante" | "codecompanion" | "hubui",
    -- Additional context based on type
    avante = sidebar,           -- when type = "avante"
    codecompanion = chat,       -- when type = "codecompanion"
    hubui = instance            -- when type = "hubui"
}

-- Example usage
handler = function(req, res)
    if req.caller.type == "avante" then
        -- Access Avante sidebar
        local sidebar = req.caller.avante
        res:text("From Avante"):send()
    
    elseif req.caller.type == "codecompanion" then
        -- Access CodeCompanion chat
        local chat = req.caller.codecompanion
        res:text("From CodeCompanion"):send()
    
    elseif req.caller.type == "hubui" then
        -- Access Hub UI instance
        local ui = req.caller.hubui
        res:text("From Hub UI"):send()
    end
end
```

See [Server Types](Server-Types) for more type information and [Example Servers](Example-Servers) for real-world usage.