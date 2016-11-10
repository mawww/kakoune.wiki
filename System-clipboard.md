Copy
----

``` kak
hook global NormalKey y|d|c %{ nop %sh{
  printf %s "$kak_reg_dquote" | xsel --input --clipboard
}}
```

Paste
-----

Paste after current selection end:

``` kak
map global user p '<a-!>xsel --output --clipboard<ret>'
```

Paste before current selection begin:

``` kak
map global user P '!xsel --output --clipboard<ret>'
```