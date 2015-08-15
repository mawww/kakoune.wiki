You can get started with kakoune by cloning the repository, going into the `src/` subdirectory, doing `make` followed by `make userconfig`. Once that is done, you can run directly `kak` from the `src/` directory.

If you would like to install kakoune on you system, you can use `make install`, note that `make userconfig` creates symlinks in `.config/kak/autoload` to the files in the `rc/` directory of kakoune source tree, so you will need to recreate these links to the installed files (in `/usr/share/kak/rc`)

If you are familiar with Vim, please read the [VIMTOKAK](https://github.com/mawww/kakoune/blob/master/VIMTOKAK) file for a fast introduction.