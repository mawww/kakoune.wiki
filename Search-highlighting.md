Search highlighting
-------------------

First add a `search` face. Here, it will emphasis the searched word in bold and italic without changing the foreground or background colors:

``` kak
face search +bi
```

Then enable search highlighting. Dynregex is plugged on the content of the search register `/`:

``` kak
add-highlighter dynregex '%reg{/}' 0:search
```

Smart search highlighting
-------------------------

Enable search highlighting in context of search.

``` kak
hook global NormalKey [/?*nN]|<a-[/?*nN]> %{ try %{
  add-highlighter dynregex '%reg{/}' 0:search
}}

hook global NormalKey <esc> %{ try %{
  remove-highlighter dynregex_%reg{<slash>}
}}
```

Now you can press `Escape` to disable search highlighting.

Search highlighting is re-enabled when you are searching.

### Source

[search.kak](https://github.com/alexherbo2/dotfiles/blob/master/kak/autoload/rc/search.kak)