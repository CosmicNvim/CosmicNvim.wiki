### Prerequisites 
- [Node.js](https://nodejs.org/en/) 
- [prettierd](https://github.com/fsouza/prettierd) (for Prettier formatting, optional)
- [eslint_d](https://www.npmjs.com/package/eslint_d) (for eslint w/efm, optional)

### Installation
Cosmic utilizes the plugin [nvim-lsp-installer](https://github.com/williamboman/nvim-lsp-installer) in order to facilitate super easy installation of any language server that you want.

- The essentials:
  - `:LspInstall tsserver eslint efm`
- List of servers available
  - `:LspInstallInfo` - hit enter to install

### Notes
While my main day to day is JS/TS development, I've found Cosmic to work also work particularly will with Go, PHP, Python, and Lua.