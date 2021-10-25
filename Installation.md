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

During the first run, CosmicNvim will install packer (if not already installed), run `PackerSync` and `PackerCompile`.

Additionally, it will also auto install an initial default list of LSP servers. You may choose to uninstall certain ones and install others as you like.

Additional info on installing LSP servers [here](https://github.com/mattleong/CosmicNvim/wiki/Installing-LSP-servers).