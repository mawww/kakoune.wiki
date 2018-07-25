## Using the builtin highlighter

```kak
addhl global/ wrap
```

## Automatically break lines at 80 chars

The following hook will add newline characters `\n' in the buffer.

```kak
hook buffer InsertChar [^\n] %{ try %{
   exec -draft "Gh<a-k>.{80,}<ret><a-;>bi<ret><esc>"
} }
```

## See also

- [[Indentation and Tabulation|Indentation-and-Tabulation]]
- [rc/formatter.kak](https://github.com/mawww/kakoune/blob/master/rc/core/formatter.kak)
- [fold command](https://en.wikipedia.org/wiki/Fold_(Unix))
- [fmt command](https://en.wikipedia.org/wiki/Fmt_(Unix))
- [par command](http://www.nicemice.net/par/)