
> Share yours in the discussions to feature them here.

## HUB UI

https://github.com/user-attachments/assets/22d14360-5994-455b-8789-4fffd2b598e2

## MCP Hub + Avante + Figma

https://github.com/user-attachments/assets/e33fb5c3-7dbd-40b2-bec5-471a465c7f4d

## MCP Hub + Codecompanion + Todoist

https://github.com/user-attachments/assets/cefce4bb-d07f-4423-8873-cf7d56656cd3

## MCP Hub Marketplace

https://github.com/user-attachments/assets/20a18abc-f2ba-436e-aab7-ea795f6e28d2

## 🔄 True Multi-Instance Support

- Open as many Neovim instances as you want - they all sync perfectly!
- Changes in one instance (like toggling servers or updating config) automatically reflect in all others


https://github.com/user-attachments/assets/31b5802c-a281-4d56-8040-e750db762d47

## 🔍 Smart Config File Watching

Remember having to restart Neovim or hit "R" every time you updated your servers.json?

- Changes to your config file apply instantly
- Only affected servers get reloaded - everything else keeps running
- Changes sync across all your Neovim instances automatically
- It's like having a live config that just works!


https://github.com/user-attachments/assets/23054280-9ad8-4ea6-9ffd-9e4eaba0b6dc

## ⏰ Smarter Server Management

- Previously: Close Neovim = Server stops = Start from scratch next time
- Now: Server waits for a configurable time before shutting down
- Default is 10 minutes, but you can set it as long as you want
- If you open Neovim again within this time, everything's ready to go and timer is cancelled.
- Want it to run like a system service? Just set a really long delay!


https://github.com/user-attachments/assets/c3a93e22-0e0a-46ca-96c1-d060076abd59

## LLMs Can manage MCP Servers themselves

### In action:

* All servers are disabled. We ask LLM if we have any issues open in our repo. It doesn't have access to the github server but can see that the server is disabled. So it uses toggle_mcp_server tool start it. Once started we send the server tool schema with only enabled tools, custom instructions etc. It then uses list_issues to get the open issues. Thanks to our new multi instance support with v4.7.0 we can see changes made in one neovim inside other one in realtime.


https://github.com/user-attachments/assets/2e05344f-0bb1-4999-810b-445ec37aa66f



