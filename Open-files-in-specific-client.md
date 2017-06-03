TODO
----

- Make [YouTube][] video (demo)
- Add `-export <variable>` flag to `:{shell,terminal}` commands

Make use of `$KAK_{SESSION,CLIENT}` to open files in a client.

The implications are not obvious, but you will be able to open files in the client from where you opened a shell or terminal, using the `:shell` and `:terminal` commands.

[WIP Demo](http://i.imgur.com/IvFQuBa.mp4) ([imgur][])

Scripts
-------

[.config/kak/bin/kak](https://github.com/alexherbo2/dotfiles/blob/master/kak/bin/kak)

``` kak
#!/bin/sh

[ $KAK_SESSION ] && [ $KAK_CLIENT ] &&
{
  for file in $@; do
    command="edit $(realpath $file); $command"
  done
  echo "eval -client $KAK_CLIENT '$command'" | kak -p $KAK_SESSION
} ||
[ $KAK_SESSION ] &&
{
  kak -c $KAK_SESSION $@
} ||
{
  kak $@
}
```

[.config/kak/autoload/rc/shell.kak](https://github.com/alexherbo2/dotfiles/blob/master/kak/autoload/rc/shell.kak)

``` kak
def -params .. shell -docstring 'Execute shell command' %{ %sh{
  export KAK_SESSION=$kak_session
  export KAK_CLIENT=$kak_client
  ($@) < /dev/null > /dev/null 2>&1 &
}}
```

[.config/kak/autoload/rc/terminal.kak](https://github.com/alexherbo2/dotfiles/blob/master/kak/autoload/rc/terminal.kak)

``` kak
# require shell.kak
# require x11.kak

def -params .. terminal -docstring 'Open terminal' %{
  shell %opt{termcmd} %sh{
    [ $# = 0 ] &&
      echo ${SHELL:-sh} ||
      echo $@
  }
}
```

Configure your shell.

``` sh
EDITOR=$XDG_CONFIG_HOME/kak/bin/kak
```

``` sh
alias kak=$XDG_CONFIG_HOME/kak/bin/kak
```

[YouTube]: https://youtube.com
[imgur]: http://imgur.com