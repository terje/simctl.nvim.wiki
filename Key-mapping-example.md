Here's an example of mapping a few useful functions using [which-key](https://github.com/folke/which-key.nvim): 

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
}

```