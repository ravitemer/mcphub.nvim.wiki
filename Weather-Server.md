# Weather Server Example

A simple example demonstrating the three core components of an MCP server. See [Server Types](Server-Types) for detailed type information.

## Tool Definition

```lua
-- Simple weather tool
{
    name = "get_weather",
    description = "Get current weather for a city",
    inputSchema = {
        type = "object",
        properties = {
            city = {
                type = "string",
                description = "City name"
            }
        }
    },
    handler = function(req, res)
        res:text(string.format(
            "Weather in %s: ☀️ 22°C",
            req.params.city
        )):send()
    end
}
```

## Resource Definition

```lua
-- Static weather resource
{
    name = "london_weather",
    uri = "weather://current/london",
    description = "Current weather in London",
    handler = function(req, res)
        res:text("London: ☀️ 22°C"):send()
    end
}
```

## Template Definition

```lua
-- Dynamic weather template
{
    name = "city_weather",
    uriTemplate = "weather://current/{city}",
    description = "Get weather for any city",
    handler = function(req, res)
        res:text(string.format(
            "%s: ⛅ 20°C",
            req.params.city
        )):send()
    end
}
```

## Prompt Definition

```lua
-- Weather chat prompt
{
    name = "weather_chat",
    description = "Chat about weather in any city",
    arguments = {
        {
            name = "city",
            description = "City to check weather for"
        }
    },
    handler = function(req, res)
        return res:user()
            :text(string.format("What's the weather like in %s?", req.params.city))
            :llm()
            :text(string.format("Let me check the weather in %s for you...", req.params.city))
            :text(string.format("The weather in %s is ☀️ 22°C. Perfect day for outdoor activities!", req.params.city))
            :send()
    end
}
```

## Registration Methods

### 1. Static Registration

```lua
require("mcphub").setup({
    native_servers = {
        weather = {
            name = "weather",
            capabilities = {
                tools = { get_weather },       -- Tool from above
                resources = { london_weather }, -- Resource from above
                resourceTemplates = { city_weather }, -- Template from above
                prompts = { weather_chat }     -- Prompt from above
            }
        }
    }
})
```

### 2. Dynamic Registration

```lua
local mcphub = require("mcphub")

-- Add components incrementally
mcphub.add_tool("weather", get_weather)
mcphub.add_resource("weather", london_weather)
mcphub.add_resource_template("weather", city_weather)
mcphub.add_prompt("weather", weather_chat)
```

See [Creating a Server](Creating-Server) for more registration details.