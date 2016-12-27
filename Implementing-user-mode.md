The common pattern to do that is to use the `on-key` command-line command, plus the switch statement of your shell.

``` kak
def -hidden repl-mode %{ on-key %{ %sh{
  case $kak_key in
    R) echo repl ;;
    r) echo send-text ;;
  esac
}}}
```

Then expose the mode on a key.

``` kak
map global user r :repl-mode<ret>
```