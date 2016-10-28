jj to escape
------------

``` kak
hook global InsertChar j %{ try %{
  exec -draft h H <a-k> j j <ret> d
  exec <esc>
}}
```