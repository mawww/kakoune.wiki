Pager
-----

[.config/kak/bin/pager](https://github.com/alexherbo2/dotfiles/blob/master/kak/bin/pager)

``` sh
#!/bin/sh

col --no-backspaces --spaces |

kak -e "map global normal q :quit<ret>; $@"
```

Configure your shell.

``` sh
PAGER=$XDG_CONFIG_HOME/kak/bin/pager
```

Manual pager
------------

[.config/kak/bin/man-pager](https://github.com/alexherbo2/dotfiles/blob/master/kak/bin/man-pager)

``` sh
#!/bin/sh

$(dirname $0)/pager 'set buffer filetype man'
```

Configure your shell.

``` sh
MANPAGER=$XDG_CONFIG_HOME/kak/bin/man-pager
```