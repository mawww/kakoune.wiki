# Installation
Kakoune works greate with [Tilda](https://github.com/lanoxx/tilda) and the default OSX Terminal in combination with [tmux](https://tmux.github.io/).
## Requirements (Unix)
- libboost-all-dev
- libncursesw5-dev

## Installation _TLDR_
1. Clone repository.
2. <code>cd</code> into <code>src</code> subdirectory.
3. <code>make</code> to compile kakoune on your machine.
4. Add the <code>kakoune/src</code> directory path to PATH to run <code>kak</code> from within any working directory.

## Installation
You can get started with kakoune by cloning the repository, going into the `src/` subdirectory, doing `make` followed by `make userconfig`. Once that is done, you can run directly `kak` from the `src/` directory.

If you would like to install kakoune on you system, you can use `make install`, note that `make userconfig` creates symlinks in `.config/kak/autoload` to the files in the `rc/` directory of kakoune source tree, so you will need to recreate these links to the installed files (in `/usr/share/kak/rc`)

## For vim users
If you are familiar with Vim, please read the [VIMTOKAK](https://github.com/mawww/kakoune/blob/master/VIMTOKAK) file for a fast introduction.

## Fast file finder: [fasd](https://github.com/clvv/fasd) integration
Add <code>function k () kak \`fasd -f $1\`</code> to your .zshrc to open frecent files with <code>k filename</code>
