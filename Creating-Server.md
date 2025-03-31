# Creating a Native MCP Server

There are two ways to create native MCP servers in MCPHub:

1. [Static Definition](#static-definition): Define complete server in config
2. [Dynamic Registration](#dynamic-registration): Build server incrementally

## Static Definition

Add complete server definition in `setup()` config:

```lua
require("mcphub").setup({
    native_servers = {
        weather = {
            name = "weather",
            capabilities = {
                tools = {
                    {
                        name = "get_weather",
                        description = "Get current weather information",
                        inputSchema = {
                            type = "object",
                            properties = {
                                city = {
                                    type = "string",
                                    description = "City name",
                                    examples = ["London", "New York"]
                                }
                            }
                        },
                        handler = function(req, res)
                            local weather_data = {
                                London = { temp = 22, condition = "☀️" },
                                ["New York"] = { temp = 25, condition = "⛅" }
                            }
                            local city_data = weather_data[req.params.city]
                            
                            if city_data then
                                res:text(string.format(
                                    "Weather in %s: %s %d°C",
                                    req.params.city,
                                    city_data.condition,
                                    city_data.temp
                                )):send()
                            else
                                res:error("City not found")
                            end
                        end
                    }
                },
                resources = {
                    {
                        name = "london_weather",
                        uri = "weather://current/london",
                        description = "Current London weather",
                        handler = function(req, res)
                            res:text("London: ☀️ 22°C"):send()
                        end
                    }
                },
                resourceTemplates = {
                    {
                        name = "city_weather",
                        uriTemplate = "weather://current/{city}",
                        description = "Get weather for any city",
                        handler = function(req, res)
                            res:text(req.params.city .. ": ⛅ 20°C"):send()
                        end
                    }
                }
            }
        }
    }
})
```

## Dynamic Registration

Build server incrementally using the API:

```lua
local mcphub = require("mcphub")

-- Add a tool (creates server if not exists)
mcphub.add_tool("weather", {
    name = "get_weather",
    description = "Get current weather",
    inputSchema = {
        type = "object",
        properties = {
            city = {
                type = "string",
                description = "City name",
                examples = ["London", "New York"],
            },
        },
    },
    handler = function(req, res)
        -- Handler implementation
        res:text("Weather data"):send()
    end,
})

-- Add a resource
mcphub.add_resource("weather", {
    name = "london_weather",
    uri = "weather://current/london",
    description = "Current London weather",
    handler = function(req, res)
        res:text("London: ☀️ 22°C"):send()
    end,
})

-- Add a resource template
mcphub.add_resource_template("weather", {
    name = "city_weather",
    uriTemplate = "weather://current/{city}",
    description = "Get weather for any city",
    handler = function(req, res)
        res:text(req.params.city .. ": ⛅ 20°C"):send()
    end,
})
```

## Key Components

1. **Server Name**: Unique identifier for your server
2. **Tools**: Functions with input schemas and handlers
3. **Resources**: Static data with URIs
4. **Resource Templates**: Dynamic resources with parameters

See [Server Types](Server-Types) for detailed type information.

## Best Practices

1. **Organization**
   - Group related functionality in one server
   - Use descriptive names for tools and resources
   - Include example values in schemas

2. **Error Handling**
   - Always validate input parameters
   - Return clear error messages
   - Handle edge cases gracefully

3. **Documentation**
   - Provide detailed descriptions
   - Include usage examples
   - Document response formats

4. **Resource URIs**
   - Use consistent naming patterns
   - Make templates flexible but specific
   - Document URI parameters

See [Example Servers](Example-Servers) for real-world implementations.