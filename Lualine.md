# Lualine Integration

MCPHub provides a status component for [lualine.nvim](https://github.com/nvim-lualine/lualine.nvim) that shows server status and activity.

## Setup

Add the MCPHub component to your lualine configuration:

```lua
require('lualine').setup {
    sections = {
        lualine_x = {
            {require('mcphub.extensions.lualine')},
        },
    },
}
```

## Status Indicators

The component shows different states:

When connecting show warning state

![image](https://github.com/user-attachments/assets/f67802fe-6b0c-48a5-9275-bff9f830ce29)

When idle shows total number of connected servers

![image](https://github.com/user-attachments/assets/f90f7cc4-ff34-4481-9732-a0331a26502b)

When a tool or resources is being called, shows spinner

![image](https://github.com/user-attachments/assets/f6bdeeec-48f7-48de-89a5-22236a52843f)


## How It Works

For implementation details of the Lualine integration, see [mcphub/extensions/lualine.lua](https://github.com/ravitemer/mcphub.nvim/blob/main/lua/mcphub/extensions/lualine.lua)