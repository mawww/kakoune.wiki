``` kak
def -hidden repl-mode %{ on-key %{ %sh{
  case $kak_key in
    R) echo repl ;;
    r) echo send-text ;;
  esac
}}}
```

``` kak
map global user r :repl-mode<ret>
```