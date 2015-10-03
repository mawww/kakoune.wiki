# Installation
## Requirements (Unix)
- libboost
- libncursesw5-dev (wide character support

## Installation _TLDR_
1. Clone repository
2. <code>cd</code> into <code>src</code> subdirectory
3. run <code>make</code> to compile on kakoune your machine
3. run <code>make userconfig</code> to make the binary available in your PATH 

## Installation
You can get started with kakoune by cloning the repository, going into the `src/` subdirectory, doing `make` followed by `make userconfig`. Once that is done, you can run directly `kak` from the `src/` directory.

If you would like to install kakoune on you system, you can use `make install`, note that `make userconfig` creates symlinks in `.config/kak/autoload` to the files in the `rc/` directory of kakoune source tree, so you will need to recreate these links to the installed files (in `/usr/share/kak/rc`)

If you are familiar with Vim, please read the [VIMTOKAK](https://github.com/mawww/kakoune/blob/master/VIMTOKAK) file for a fast introduction.

## fasd integration
Add <code>function k () kak `fasd -f $1`</code> to your .zshrc to open frecent files with <code>v filename</code>
