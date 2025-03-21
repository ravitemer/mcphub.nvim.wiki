# Troubleshooting Guide

This guide helps you diagnose and resolve common issues with mcphub.nvim.

## Common Issues

### Port Issues

If you see `EADDRINUSE` error:

```bash
# Find process using the port
lsof -i :3000  

# Kill the process
kill [pid]  
```

### Configuration File Issues

1. **Invalid JSON**
   - Ensure your config file has valid JSON syntax
   - Common mistakes:
     - Missing commas between entries
     - Trailing commas (not allowed in JSON)
     - Unmatched brackets or braces

2. **Path Issues**
   - Config path must be absolute
   - Use `vim.fn.expand()` for home directory:
     ```lua
     config = vim.fn.expand("~/mcpservers.json")
     ```

### Environment Variables

1. **Variables Not Loading**
   - Check if variable is set in your shell:
     ```bash
     echo $ENV_VAR_NAME
     ```
   - Verify spelling in config matches shell variable
   - Remember: Using `null` in config falls back to `process.env`:
     ```json
     {
       "mcpServers": {
         "server": {
           "env": {
             "API_KEY": null  // Will use process.env.API_KEY
           }
         }
       }
     }
     ```

### Server Issues

1. **Server Won't Start**
   - Check MCPHub logs
   - Verify command exists and is executable
   - Check package is installed:
     ```bash
     # For NPX packages
     npx package-name --version
     
     # For UVX packages
     uvx package-name --version
     ```

2. **Server Crashes**
   - Check logs in MCPHub UI
   - Verify environment variables
   - Test command directly in terminal

3. **Permission Issues**
   - Check file permissions for local servers
   - Verify API tokens have correct permissions

## Debugging Tips

### Enable Debug Logging

```lua
require("mcphub").setup({
    port = 3000,
    config = vim.fn.expand("~/mcpservers.json"),
    log = {
        level = vim.log.levels.DEBUG,
        to_file = true,
        file_path = "~/mcphub.log",
        prefix = "MCPHub"
    },
})
```

### Test Minimal Config

Use [minimal.lua](https://gist.github.com/ravitemer/c85d69542bdfd1a45c6a9849301e4388) to test with a basic configuration:

```lua
-- minimal.lua
require("mcphub").setup({
    port = 3000,
    config = vim.fn.expand("~/mcpservers.json")
})
```

### Server Validation Tools

1. **MCP Inspector**
   - GUI tool for verifying server operation
   - [GitHub Repository](https://github.com/modelcontextprotocol/inspector)

2. **mcp-cli**
   - Command-line testing tool
   - [GitHub Repository](https://github.com/wong2/mcp-cli)

## Getting Help

1. **Check Logs**
   - MCPHub UI Logs view
   - Debug log file (if enabled)

2. **Search Issues**
   - Check [existing issues](https://github.com/ravitemer/mcphub.nvim/issues)
   - Search [discussions](https://github.com/ravitemer/mcphub.nvim/discussions)

3. **Report Problems**
   - Open an [Issue](https://github.com/ravitemer/mcphub.nvim/issues/new) with:
     - Neovim version
     - mcphub.nvim version
     - Error messages
     - Steps to reproduce
     - Config file (with sensitive data removed)
     - Debug logs (if available)

4. **Ask Questions**
   - Start a [Discussion](https://github.com/ravitemer/mcphub.nvim/discussions)
   - Include as much relevant information as possible

## Prevention Tips

1. **Regular Maintenance**
   - Keep packages updated
   - Monitor server health
   - Review logs periodically

2. **Best Practices**
   - Use environment variables for sensitive data
   - Keep backups of working configurations
   - Test changes in a minimal setup first

3. **Configuration Management**
   - Document your setup
   - Version control your config (without sensitive data)
   - Keep configurations simple and organized

Need more help? Feel free to:
- Open an [Issue](https://github.com/ravitemer/mcphub.nvim/issues)
- Start a [Discussion](https://github.com/ravitemer/mcphub.nvim/discussions)
