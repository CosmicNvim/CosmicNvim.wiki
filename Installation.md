## Prerequisites 

* Neovim (+0.6.0)
* [Nerd Font](https://www.nerdfonts.com/) for your terminal
* NodeJS for LSPs

## Installation

_Install script coming soon..._

Using [stow](https://www.gnu.org/software/stow/)

```
  $ git clone git@github.com:mattleong/CosmicNvim.git
  $ mkdir ~/.config/nvim
  $ stow -t ~/.config/nvim CosmicNvim
```

Symlinking (don't use relative pathing)

```
  $ cd ~/
  $ git clone git@github.com:mattleong/CosmicNvim.git
  $ ln -s ~/.config/nvim ~/CosmicNvim
```

Just clone it
```
  $ cd ~/.config
  $ git clone git@github.com:mattleong/CosmicNvim.git nvim
```

## First run

You will need to set up Packers compiled file via the steps below:

1. Start NVIM
2. Run `PackerUpdate` & `PackerCompile`
3. Restart NVIM
4. Install LSP servers, `:LspInstallInfo` (hit enter to install)

Additional info on installing LSP servers [here](https://github.com/mattleong/CosmicNvim/wiki/Installing-LSP-servers).