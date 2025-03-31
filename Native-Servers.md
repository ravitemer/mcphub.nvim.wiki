# Native MCP Servers

MCPHub allows creating MCP servers directly in Lua that run natively within Neovim. This powerful feature enables seamless integration with Neovim's APIs and provides a standardized way to create tools and resources.

## Why Use Native MCP Servers?

Many Neovim chat plugins like Avante and CodeCompanion already provide ways to add custom tools:

```lua
-- Avante's custom tools
require("avante").setup({
    custom_tools = {
        get_weather = {
            name,
            description,
            param,
            returns,
            func
        }
    }
})

-- CodeCompanion's tools 
require("codecompanion").setup({
    chat = {
        tools = {
            get_weather = {
                 name,
                 description,
                 cmds,
                 schema,
                 output,
            }
        }
    }
})
```

This leads to several limitations:

| Feature | Regular tools | MCPHub Native Servers |
|---------|-------------------------|----------------------|
| Implementation | Needs reimplementing for each plugin | Write once, works everywhere |
| API | Needs plugin specific docs | Intuitive chained api `res:text():send()` |
| Instructions | Can't have long `schema.description` | Tools,Resources converted to system prompt, instructions in one place |
| Resources Support | No built-in resource handling | Full URI-based resource system |
| Response Types | No standard types | MCP standard types (text, images, blobs) |
| State Management | Per-plugin implementation | Centralized lifecycle management |
| Plugin Updates | May break tool implementations | Tools isolated from plugin changes |

## Architecture

```mermaid
graph TD
subgraph "MCP Servers"
subgraph "Native MCP Servers"
N1["Buffer (Tools)"]
N2["LSP (Resources)"]
end
subgraph "Community"
C1["GitHub (Tools )"]
C2["Figma (Tools)"]
end
end

H[MCPHub]
M["@mcp tool + MCP Servers in text representation"]

subgraph "Chat Plugins"
A["Avante + @mcp tool"]
CC["CodeCompanion + @mcp tool"]
O[Others + @mcp tool]
end

subgraph "LLM Providers"
OAI[OpenAI]
AC[Claude]
M1[Mistral]
G[Grok]
D[DeepSeek]
end

%% MCP Servers provide capabilities
N1 & N2 --> H
C1 & C2 --> H

%% MCPHub transforms capabilities into system prompt
H --> M

%% Tools to plugins
M --> A
M --> CC
M --> O

%% Plugin to LLM connections
A --> OAI & AC
CC --> M1 & G
O --> D
```

## How It Works

MCPHub acts as a central hub that:

1. **Collects Tools & Resources**
   - Gathers capabilities from both native and community servers
   - Manages tool and resource registration
   - Handles server lifecycle

2. **Standardizes Access**
   - Provides a single interface via `@mcp` tool
   - Transforms capabilities into LLM-friendly formats
   - Ensures consistent URI patterns

3. **Manages State**
   - Handles server lifecycles
   - Manages capability registration
   - Provides clean process handling

4. **Multiple Client Support**
   - Real-time updates across instances
   - Shared state management
   - Clean client registration/cleanup

## Next Steps

- [Creating a Server](Creating-Server): Learn how to create native servers
- [Server Types](Server-Types): Understand server components
- [Example Servers](Example-Servers): See real-world implementations