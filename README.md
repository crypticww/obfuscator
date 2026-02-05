# Syncrya Lua-U Obfuscator v1.7
### By cryptic (solidpainmotion or c48r on discord)
**Copy this into your executor: **

```lua
--[[
Syncrya Lua-U Obfuscator v1.7
By cryptic (solidpainmotion or c48r on discord)
https://github.com/crypticww/obfuscator

- Obfuscated code will be copied to your clipboard automatically -
- Make sure to set your source code in the SOURCE variable below, and adjust the MODE and PRINT_OUTPUT settings as desired - 
- Expect lags when obfuscating large scripts -
- IMPORTANT: This obfuscator is made to be executed by a Roblox Executor, not a regular Lua environment -
]]

-- SETTINGS
getgenv().MODE = "normal" -- normal, safe, intense, extreme
getgenv().PRINT_OUTPUT = false -- prints the obfuscated code to the console, laggy for large scripts

--SOURCE CODE TO OBFUSCATE
getgenv().SOURCE = [[
  print("cryptic was here")
]]

-- MAIN OBFUSCATOR
loadstring(game:HttpGet("https://raw.githubusercontent.com/crypticww/obfuscator/refs/heads/main/obfuscator.lua"))(); -- fun fact: this was obfuscated with Syncrya Lua-U Obfuscator
```
