# Zeen Nvim
[Zeen Programming Language](https://github.com/zeen-lang/zeen) support for Neovim.

## Installation
Make sure you have installed `zeen` and `zeen-lsp` binaries from the latest release.

### Lazy
```lua
return {
  "zeen-lang/zeen-nvim"
}
```

With settings:
```lua
return {
    "zeen-lang/zeen-nvim",
    opts = {
        cmd = { "zeen-lsp" },
        root_markers = {
            ".git",
            "Zora.toml",
            "Zora.lock",
        },
        inlay_hints = true,
    },
    config = function(_, opts)
        require("zeen-lsp").setup(opts)
    end,
}
```

### Packer
```lua
use({
    "zeen-lang/zeen-nvim",
    config = function()
        require("zeen-lsp").setup()
    end,
})
```

### Vim-plug
```vim
Plug 'zeen-lang/zeen-nvim'

require("zeen-lsp").setup()
```
