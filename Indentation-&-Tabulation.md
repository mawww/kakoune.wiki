## Paste some text from the clipboard without triggering indentation

Use `\` before entering insert mode to prevent hooks from being executed in this insert session (`\i` for example, then use your terminal pasting capability like `shift-insert` or mouse middle click).


## Indent when the `<tab>` is pressed

Put this line in your kakrc:

```kak
map global insert <tab> '<a-;><gt>'
```

to automatically indent with spaces. The number of spaces specified in the `indentwidth` option will be used.
It can be paired to an analogous commands that deindents when `shift`+`tab` is pressed:

```kak
map global insert <backtab> '<a-;><lt>'
```


## Expand tabs to spaces when `<tab>` is pressed

This effectively makes tab jump to the next tabstop, and replace the newly inserted tab with the right amount of spaces.

``` kak
hook global InsertChar \t %{
  exec -draft -itersel h@
}
```

When `\t` is inserted, it will go back one char (`h`), and expand tabs (`@`). 
This in an exposable context (`-draft`) for each selection (`-itersel`).

``` kak
hook global InsertKey <backspace> %{ try %{
  exec -draft hGh<a-k>\A\h+\Z<ret>gihyp<lt>
}}
```

## See also

- [[Wrapping|Wrapping]]