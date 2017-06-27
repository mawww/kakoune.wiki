Make use of `$KAK_{SESSION,CLIENT}` to open files in a client.

The implications are not obvious, but you will be able to open files in the client from where you opened a shell or terminal, using the `:shell` and `:terminal` commands.

[![Kakoune – Open files in specific client (YouTube)](https://i.ytimg.com/vi/v_Ffno9wiJ4/hqdefault.jpg)](https://youtu.be/v_Ffno9wiJ4)

See [Kakoune – Open files in specific client (YouTube)](https://youtu.be/v_Ffno9wiJ4).

Scripts
-------

[.config/kak/bin/kak](https://github.com/alexherbo2/dotfiles/blob/master/kak/bin/kak)

``` sh
#!/bin/sh

if [ $KAK_SESSION ] && [ $KAK_CLIENT ]; then
  # Support to target line and column for the first file
  # $ kak <file> +<line>:[column]
  if test $# -ge 2; then
    file=$(realpath $1)
    target=$(echo $2 | pcregrep --om-separator ' ' --only-matching={1,2} '^[+]([0-9]+)(?::([0-9]+))?$')
    if [ "$target" ]; then
      command="edit $file $target"
      shift
      shift
    fi
  fi
  for file in $@; do
    command="edit $(realpath $file); $command"
  done
  echo "eval -client $KAK_CLIENT '$command'" | kak -p $KAK_SESSION
elif [ $KAK_SESSION ]; then
  kak -c $KAK_SESSION $@
else
  kak $@
fi
```

[.config/kak/autoload/rc/shell.kak](https://github.com/alexherbo2/dotfiles/blob/master/kak/autoload/rc/shell.kak)

``` kak
def -params .. shell -docstring %(shell [<switch>]… [<command>]…: execute shell command

Switches:
  -export <variable>: export variable) %{ %sh{
  # Ensure Kakoune sets these variables by making them appear in the source:
  # – kak_session
  # – kak_client
  # – kak_buffile
  while [ "$1" ]; do
    case $1 in
      -export)
        export="$export $2"
        shift
      ;;
      *)
        command="$command $1"
      ;;
    esac
    shift
  done
  for variable in $export; do
    key=$(echo kak_$variable | tr [:lower:] [:upper:])
    value=kak_$variable
    eval export $key='$'$value
  done
  ($command) < /dev/null > /dev/null 2>&1 &
}}
```

[.config/kak/autoload/rc/terminal.kak](https://github.com/alexherbo2/dotfiles/blob/master/kak/autoload/rc/terminal.kak)

``` kak
# require shell.kak
# require x11.kak

def -params .. terminal -docstring %(terminal [<switch>]… [<command>]…: open terminal

Switches:
  -export <variable>: export variable) %{ %sh{
  params=$@
  default=${SHELL:-sh}
  while [ "$1" ]; do
    case $1 in
      -export)
        shift
      ;;
      *)
        command=true
        break
      ;;
    esac
    shift
  done
  echo shell $kak_opt_termcmd $params $([ $command ] || echo $default)
}}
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