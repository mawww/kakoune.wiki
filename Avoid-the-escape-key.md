jj to escape
------------

Unlike Vim, there is no delay to insert _j_ or the stress to type quickly because of timeout.

``` kak
hook global InsertChar j %{ try %{
  exec -draft hH <a-k>jj<ret> d
  exec -with-hooks <esc>
}}
```

jk to escape
------------

For using `jk` to exit insert mode use the following snippet.

``` kak
hook global InsertChar k %{ try %{
  exec -draft hH <a-k>jk<ret> d
  exec -with-hooks <esc>
}}
```

,. to escape (dvorak)
------------

```kak
hook global InsertChar \. %{ try %{
    exec -draft hH <a-k>,\.<ret> d
    exec -with-hooks <esc>
}}
```