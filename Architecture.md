# Architecture

This page describes the internal architecture of mcphub.nvim and how its components interact.

## Overview

mcphub.nvim uses an Express server to manage MCP servers and handle client requests. The architecture ensures consistent server management, real-time status monitoring, efficient resource usage, clean process handling, and multiple client support.

## Core Components

### 1. Express Server
- Manages MCP server configurations
- Handles tool execution requests
- Provides resource access
- Supports multiple clients
- Handles automatic cleanup

### 2. Hub Instance
- Provides REST API interface
- Manages client registration/cleanup
- Handles tool and resource access
- Maintains server state

### 3. UI Interface
- Real-time updates via `:MCPHub` command
- Server management interface
- Tool testing capabilities
- Log viewing and monitoring

## Architecture Flows

### Server Lifecycle

```mermaid
sequenceDiagram
    participant N1 as First Neovim
    participant N2 as Other Neovims
    participant S as MCP Hub Server

    Note over N1,S: First Client Connection
    N1->>S: Check if Running
    activate S
    S-->>N1: Not Running
    N1->>S: start_hub()
    Note over S: Server Start
    S-->>N1: Ready Signal
    N1->>S: Register Client
    S-->>N1: Registration OK

    Note over N2,S: Other Clients
    N2->>S: Check if Running
    S-->>N2: Running
    N2->>S: Register Client
    S-->>N2: Registration OK

    Note over N1,S: Server stays active

    Note over N2,S: Client Disconnection
    N2->>S: Unregister Client
    S-->>N2: OK
    Note over S: Keep Running

    Note over N1,S: Last Client Exit
    N1->>S: Unregister Client
    S-->>N1: OK
    Note over S: Grace Period
    Note over S: Auto Shutdown
    deactivate S
```

### Request Flow

```mermaid
sequenceDiagram
    participant N as Neovim
    participant P as Plugin
    participant S as MCP Hub Server
    N->>P: start_hub()
    P->>S: Health Check
    alt Server Not Running
        P->>S: Start Server
        S-->>P: Ready Signal
    end
    P->>S: Register Client
    S-->>P: Registration OK
    N->>P: :MCPHub
    P->>S: Get Status
    S-->>P: Server Status
    P->>N: Display UI
```

### Cleanup Flow

```mermaid
flowchart LR
    A[VimLeavePre] -->|Trigger| B[Stop Hub]
    B -->|If Ready| C[Unregister Client]
    C -->|Last Client| D[Server Auto-shutdown]
    C -->|Other Clients| E[Server Continues]
    B --> F[Clear State]
    F --> G[Ready = false]
    F --> H[Owner = false]
```

### API Flow

```mermaid
sequenceDiagram
    participant C as Chat Plugin
    participant H as Hub Instance
    participant S as MCP Server
    C->>H: call_tool()
    H->>H: Check Ready
    alt Not Ready
        H-->>C: Error: Not Ready
    end
    H->>S: POST /tools
    S-->>H: Tool Result
    H-->>C: Return Result
    Note over C,S: Similar flow for resources

    C->>H: access_resource()
    H->>H: Check Ready
    H->>S: POST /resources
    S-->>H: Resource Data
    H-->>C: Return Data
```

## Plugin Extensions

### Integration Architecture

mcphub.nvim provides extensions that integrate with popular Neovim chat plugins. These extensions allow using MCP tools and resources directly within chat interfaces.

1. **CodeCompanion Integration**
   - Adds MCP capabilities to CodeCompanion
   - Provides tool access in chat interface
   - Handles approval workflows

2. **Avante Integration**
   - Adds MCP capabilities to Avante
   - Dynamic system prompts with active servers
   - Custom tool integration

## Performance Considerations

1. **Parallel Startup**
   - Servers start independently
   - Non-blocking operations
   - Efficient resource usage

2. **State Management**
   - Persistent server state
   - Clean shutdown handling
   - Configurable grace periods

3. **Resource Optimization**
   - Lazy loading capabilities
   - Efficient tool execution
   - Smart cleanup

## Security Architecture

1. **Environment Variables**
   - Secure credential management
   - Process environment fallback
   - No sensitive data in config

2. **Server Isolation**
   - Independent server processes
   - Controlled resource access
   - Clean process termination

## Developer Notes

### Adding New Features

1. **Extension Points**
   - Tool registration
   - Resource handlers
   - UI components
   - Event handlers

2. **Best Practices**
   - Follow existing patterns
   - Maintain backward compatibility
   - Document changes
   - Add tests

### Testing Architecture

- Unit tests for core functionality
- Integration tests for server communication
- End-to-end tests for UI operations

## Future Improvements

Planned architectural improvements:

- [ ] Neovim MCP Server for better editing
- [ ] Enhanced help view
- [ ] Improved state management
- [ ] Extended testing capabilities

## Contributing

See our [Contributing Guide](Contributing-Guide) for details on:
- Code structure
- Development setup
- Testing procedures
- Pull request process
