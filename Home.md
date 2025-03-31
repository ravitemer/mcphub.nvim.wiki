# MCPHub.nvim Wiki

Central hub for managing Model Context Protocol (MCP) servers in Neovim. 

## What MCPHub Does

- Manages MCP servers through `:MCPHub` command
- Provides native Lua-based MCP server creation
- Integrates with chat plugins (Avante, CodeCompanion)
- Offers marketplace for discovering and installing servers

## Key Components

1. **Built-in Servers**
   - `neovim`: File operations, LSP, terminal access
   - `mcphub`: Plugin docs and implementation details

2. **Native MCP Server System**
   - Create servers in pure Lua
   - Define tools and resources
   - Handle sync/async operations
   - Use server lifecycle hooks

3. **Hub Interface**
   - Enable/disable servers
   - Configure tools per server
   - Monitor server status
   - Test tools interactively

## Getting Started

See [Quick Start](Quick-Start) guide for installation and basic usage.

## Architecture Overview

See [MCP Architecture](MCP-Architecture) for understanding the core concepts.