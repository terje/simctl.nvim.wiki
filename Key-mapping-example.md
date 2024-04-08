Here's an example of mapping a few useful functions using [which-key](https://github.com/folke/which-key.nvim): 

<img width="598" alt="Screenshot of the which-key plugin in NeoVim showing the shortcuts defined in the which-key config below" src="https://github.com/terje/simctl.nvim/assets/6210/757fe36e-260f-462e-94a6-71c3992aff42">

```lua
require("which-key").register {
  ["<leader>ib"] = { require("simctl.api").boot, "Boot Simulator" },
  ["<leader>is"] = { require("simctl.api").shutdown, "Shut down Simulator" },
  ["<leader>il"] = { require("simctl.api").launch, "Launch app" },
  ["<leader>it"] = { require("simctl.api").terminate, "Terminate app" },
  ["<leader>io"] = {
    function()
      vim.ui.input({ prompt = "URL: " }, function(url)
        if not url then
          return
        end
        require("simctl.api").openurl { url = url }
      end)
    end,
    "Open URL",
  },
  ["<leader>iu"] = { require("simctl.api").uninstall, "Uninstall app" },
  ["<leader>ia"] = { require("simctl.api").ui.toggleAppearance, "Toggle appearance" },
  ["<leader>ic"] = { require("simctl.api").ui.setContentSize, "Set content size" },
}

```