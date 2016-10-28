jj to escape
------------

Unlike Vim, there is no delay to insert _j_ or the stress to type quickly because of timeout.

``` kak
hook global InsertChar j %{ try %{
  exec -draft hH <a-k>jj<ret> d
  exec <esc>
}}
```