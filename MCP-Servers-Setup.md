# MCP Servers Setup Guide

This guide walks you through setting up and configuring different types of MCP servers in mcphub.nvim.

## Understanding MCP Servers

MCP (Model Context Protocol) servers are standalone processes that provide tools and resources to enhance your Neovim workflow. Each server can offer multiple tools and resources, accessed through the MCPHub interface.

## Basic Server Structure

```json
{
  "mcpServers": {
    "server-name": {
      "command": "command-to-run",
      "args": ["array", "of", "arguments"],
      "disabled": false,
      "env": {
        "ENV_VAR": null  // Falls back to process.env.ENV_VAR
      }
    }
  }
}
```

## Common Server Types

### 1. NPX-based Servers

```json
{
  "mcpServers": {
    "my-server": {
      "command": "npx",
      "args": ["-y", "@username/server-package"]
    }
  }
}
```

### 2. UVX-based Servers

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
    }
  }
}
```

### 3. Local Package Servers

```json
{
  "mcpServers": {
    "local-server": {
      "command": "node",
      "args": ["/path/to/local/server.js"]
    }
  }
}
```

## Environment Variables

### Setting Environment Variables

1. **Using process.env (Recommended)**
   ```json
   {
     "mcpServers": {
       "github": {
         "command": "npx",
         "args": ["@user/github-mcp-server"],
         "env": {
           "GITHUB_TOKEN": null  // Will use process.env.GITHUB_TOKEN
         }
       }
     }
   }
   ```

2. **Direct Configuration**
   ```json
   {
     "mcpServers": {
       "custom": {
         "command": "npx",
         "args": ["custom-server"],
         "env": {
           "API_KEY": "direct-value-here"  // Not recommended for sensitive data
         }
       }
     }
   }
   ```

### Security Best Practices

1. Never commit sensitive tokens directly in the configuration file
2. Use environment variables from your shell
3. Use `null` values in the config to fallback to process.env
4. Keep API keys and tokens secure

## Custom Instructions

Custom instructions help guide server behavior. They are configured as an object:

```json
{
  "mcpServers": {
    "my-server": {
      "command": "npx",
      "args": ["my-package"],
      "customInstructions": {
        "disabled": false,
        "text": "Specific instructions for this server's behavior"
      }
    }
  }
}
```

## Managing Multiple Servers

### Example Multi-Server Configuration

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
    },
    "github": {
      "command": "npx",
      "args": ["@user/github-mcp-server"],
      "env": {
        "GITHUB_TOKEN": null
      }
    },
    "custom": {
      "command": "node",
      "args": ["./local-server.js"],
      "disabled": true
    }
  }
}
```

## Server States

- **Enabled**: Server starts with MCPHub
- **Disabled**: Server won't start automatically (`"disabled": true`)

## Troubleshooting Server Issues

### Common Problems

1. **Server Won't Start**
   - Check command and args are correct
   - Verify package is installed
   - Check environment variables

2. **Missing Environment Variables**
   - Ensure variables are set in your shell
   - Check spelling matches configuration

3. **Permission Issues**
   - Check file permissions for local servers
   - Verify API keys have correct permissions

### Debugging Tips

1. Check server logs in MCPHub UI
2. Verify environment variables are loaded
3. Test commands manually in terminal
4. Use MCPHub logging for detailed information

## Best Practices

1. **Organization**
   - Use meaningful server names
   - Group related servers together
   - Comment complex configurations

2. **Security**
   - Use environment variables for sensitive data
   - Keep tokens and keys secure
   - Regularly rotate API keys

3. **Maintenance**
   - Regularly update packages
   - Monitor server health
   - Keep configurations backed up

## Next Steps

- Explore [Advanced Settings](Advanced-Settings)
- Check [Integration Examples](Integration-Examples)
- Learn about [Troubleshooting](Troubleshooting)

Need help? Visit our [Discussions](https://github.com/ravitemer/mcphub.nvim/discussions) page.
