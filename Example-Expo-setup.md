[Expo](https://expo.dev/) or [React Native](https://reactnative.dev/) development is likely to be one of the main use cases for simctl.nvim, although the following examples could also apply to web development targeting the iOS Simulator.

## The problem

Using NeoVim for developing Expo apps works great, but as with VS Code, I often find myself Option-Tabbing over to the iOS Simulator and using the mouse to clumsily force quit the running Expo Go app. Sometimes I also need to start from scratch and have to go through the somewhat cumbersome delete and reinstall app process. Too many mouse clicks for my liking.

## A solution

In my personal setup I combine [toggleterm.nvim](https://github.com/akinsho/toggleterm.nvim) with simctl.nvim to provide a dev setup for Expo that I can trigger with shortcuts. I've made a simple module in `~/.config/nvim/lua/user/expo.lua`. You can place this anywhere and adjust your import accordingly:

```lua
local M = {}

local slug = "myapp"

--- Kill yarn app process
local kill = function(callback)
  vim.schedule(function()
    vim.fn.jobstart("kill $(pgrep -f 'yarn ' .. slug .. ':start')", {
      on_exit = callback,
    })
  end)
end

--- Run expo app using Yarn
local run = function()
  kill(function()
    local terminal = require "toggleterm"
    terminal.toggle()
    terminal.exec("yarn ' .. slug .. ':start")
  end)
end

--- Quit Expo Go on running iOS Simulators
M.quit = function(callback)
  require("simctl.api").terminate({ appId = "host.exp.Exponent" }, callback)
end

M.run = function()
  M.quit(function()
    run(slug)
  end)
end

return M
```

I can now assign this to a shortcut using [which-key.nvim](https://github.com/folke/which-key.nvim):

```lua
require("which-key").register(["<leader>me"] = { require("user.expo").run, "Expo Run" }))
```

When I run the shortcut, any running Expo Go app is quit automatically, a floating terminal window is opened and a new Expo server is run. I can then press `i` in the normal way to run this app on the iOS Simulator again. In this way, I can completely restart the running app without having to touch the Simulator with the mouse.

## Expanding with a quit action

Sometimes just restarting the Expo Go app is not enough, so I have a separate action in `expo.lua` for uninstalling before restarting:

```lua
--- Uninstall Expo Go from running iOS Simulators
M.uninstall = function(callback)
  require("simctl.api").uninstall({ appId = "host.exp.Exponent" }, callback)
end
```

This can then be triggered with another shortcut:
```lua
require("which-key").register(["<leader>mu"] = {
  function()
    local expo = require "user.expo"
    expo.uninstall(function()
      vim.fn.notify "Expo app uninstalled"
      expo.run()
    end)
  end,
  "Expo Uninstall & Run",
})
```

## Monorepo

I work in a monorepo with several Expo apps, so my actual setup is slightly more complex. Here's a version that presents an app picker with the apps listed in the `./apps` folder:

```lua
local M = {}

--- Kill yarn app processes running from monorepo
local kill = function(callback)
  vim.schedule(function()
    vim.fn.jobstart("kill $(pgrep -f 'yarn [^ ]+:start')", {
      on_exit = callback,
    })
  end)
end

--- Run expo app using Yarn
-- Starts yarn command with app name (eg `yarn app:start`)
-- @param appName string
local run = function(appName)
  kill(function()
    local terminal = require "toggleterm"
    terminal.toggle()
    terminal.exec("yarn " .. appName .. ":start")
  end)
end

local map = function(tbl, func)
  local newtbl = {}
  for i, v in ipairs(tbl) do
    newtbl[i] = func(v)
  end
  return newtbl
end

--- Select app name in a monorepo from a list
-- Looks for all apps under ./apps directory
-- @param callback function to call with selected app slug
local selectApp = function(callback)
  local scan = require "plenary.scandir"
  local apps = scan.scan_dir("./apps", { hidden = false, depth = 1, only_dirs = true })
  local slugs = map(apps, function(v)
    return v:match "([^/]-)/?$"
  end)

  vim.ui.select(slugs, { prompt = "Select app" }, function(selected)
    callback(selected)
  end)
end

--- Quit Expo Go on running iOS Simulators
M.quit = function(callback)
  require("simctl.api").terminate({ appId = "host.exp.Exponent" }, callback)
end

M.run = function()
  selectApp(function(slug)
    M.quit(function()
      run(slug)
    end)
  end)
end

return M
```