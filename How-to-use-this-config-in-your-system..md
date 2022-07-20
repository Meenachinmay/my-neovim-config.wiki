Welcome to the my-neovim-config wiki!

### This specially for M1 user because I have an Mac M1 and I set it up there and it is working. I keep updating the repo as I find something useful like recently I have added autosave plugin and tokyonight colorscheme.


1. Just clone the repo using`git clone <my repo url here>`
2. extract the nvim folder at somewhere then move it to `mv <location of mvim folder> ~/.config`
3. Install packer in your computer using `git clone --depth 1 https://github.com/wbthomason/packer.nvim\
 ~/.local/share/nvim/site/pack/packer/start/packer.nvim`

4. install mvim in your pc using `brew update && brew install --HEAD tree-sitter luajit neovim`
5. go to `cd ~/.config/nvim`
6. do `mvim .` and go to `lua/plugins/init.lua` and do this `:PackerInstall`

This will install all the required plugins and if some plugins are not getting installed at first time then just retry it will work surely.

Thank you, If it still not working or any other issues is there then please let me know. I will try to help.

