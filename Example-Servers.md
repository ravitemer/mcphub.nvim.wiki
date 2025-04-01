# Example Servers

This section provides practical examples of MCP server implementation. We'll explore:

## [Weather Server](Weather-Server)

A complete example demonstrating:
- Tool definition and handling
- Static resource implementation
- Resource template usage
- Both static and dynamic registration methods

Example code snippets:
```lua
-- Tool definition
{
    name = "get_weather",
    description = "Get weather for city",
    handler = function(req, res)
        res:text("Weather data"):send()
    end
}
```

## [Request Context](Request-Context)

Understanding and using request context:
- Editor information (buffers, windows, cursor)
- Caller context (avante, codecompanion, hubui)
- Context-aware responses

Example usage:
```lua
handler = function(req, res)
    -- Access editor info
    local active = req.editor_info.last_active
    
    -- Handle based on caller
    if req.caller.type == "avante" then
        -- Avante-specific response
    end
end
```

## Built-in Neovim Server

For more complex real-world implementations, explore our built-in Neovim server source code:

- [neovim/files](https://github.com/ravitemer/mcphub.nvim/tree/main/lua/mcphub/native/neovim/files): File operations implementation
- [neovim/lsp.lua](https://github.com/ravitemer/mcphub.nvim/blob/main/lua/mcphub/native/neovim/lsp.lua): LSP integration example
- [neovim/terminal.lua](https://github.com/ravitemer/mcphub.nvim/blob/main/lua/mcphub/native/neovim/terminal.lua): Terminal command handling

These implementations show practical usage of:
- Complex tool definitions
- Resource organization
- Error handling
- Neovim API integration

For complete type definitions and API details, see:
- [Server Types](Server-Types)
- [API Reference](API-Reference)
- [Creating a Server](Creating-Server)