Highlight on `yank`, `delete`, `change` and `paste` commands.
The highlight disappears at the next command.
The highlighting gives useful visual feedback for what your operation actually changed in the buffer.

``` kak
face volatile +bi

hook global NormalKey [ydcpP] %{ try %{
  add-highlighter dynregex \Q%reg{"}\E 0:volatile
}}

hook global NormalKey [^ydcpP] %{ try %{
  remove-highlighter dynregex_\Q%reg{"}\E
}}
```

### Source

- [volatile-highlighters.kak](https://github.com/alexherbo2/dotfiles/blob/master/kak/autoload/rc/volatile-highlighters.kak)
- [volatile-highlights.el](https://github.com/k-talo/volatile-highlights.el)