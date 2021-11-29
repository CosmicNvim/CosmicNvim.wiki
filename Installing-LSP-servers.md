### Prerequisites 
- [Node.js](https://nodejs.org/en/) 
- [prettierd](https://github.com/fsouza/prettierd) (for prettier formatting w/null_ls, optional)
- [eslint_d](https://www.npmjs.com/package/eslint_d) (for eslint w/null_ls, optional)
- [stylelint](https://stylelint.io/) (for scss/css formatting and diagnostics w/null_ls)

### Installation
Cosmic utilizes the plugin [nvim-lsp-installer](https://github.com/williamboman/nvim-lsp-installer) in order to facilitate super easy installation of any language server that you want.

By default, CosmicNvim will auto install an initial default list of LSP servers. You may choose to uninstall certain ones and install others as you like.

#### Examples:
- Install server
  - `:LspInstall rust_analyzer`
- Uninstall server
  - `:LspUninstall rust_analyzer`
- List of servers available
  - `:LspInstallInfo` - hit enter to install

You can also install servers by enabling them in your config file [here](https://github.com/mattleong/CosmicNvim/blob/main/lua/cosmic/config/examples/config.lua).

### Notes
While my main day to day is JS/TS development, I've found Cosmic to work also work particularly will with Go, PHP, Python, and Lua.