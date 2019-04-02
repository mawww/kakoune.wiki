## Using the builtin highlighter

This makes Kakoune visually wrap text to fit within the terminal, without actually modifying the content of the buffer (sometimes called "soft wrap").

```kak
addhl global/ wrap
```

See [the highlighter documentation](https://github.com/mawww/kakoune/blob/master/doc/pages/highlighters.asciidoc) for more details about the wrap highlighter.

## Automatically break lines at a fixed width

The [autowrap script](https://github.com/mawww/kakoune/blob/master/rc/tools/autowrap.kak) included with Kakoune will automatically insert newline characters as you type. To turn it on, use the `autowrap-enable` command:

```kak
hook global WinSetOption filetype=mail %{
    set window autowrap_column 72
    autowrap-enable
}
```

## Semi-automatically breaking lines at a fixed width

The `autowrap` script can be a bit quirky, so maybe you only want to rewrap paragraphs after you're finished with them, rather than while you're editing them, in the manner of Vim's <kbd>=</kbd> command. Here's a hook that will do that:

```kak
map global normal = '|fmt -w $kak_opt_autowrap_column<ret>'
```

This mapping pipes the selected text through the `fmt` command, but you can easily use a different tool like `fold` or `par` if you prefer.

Note that this wraps to the value of the `autowrap_column` option, so you can mix fully-automatic and semi-automatic wrapping and have them be consistent with each other.

## See also

- [[Indentation and Tabulation|Indentation-and-Tabulation]]
- [rc/formatter.kak](https://github.com/mawww/kakoune/blob/master/rc/tools/formatter.kak)
- [fold command](<https://en.wikipedia.org/wiki/Fold_(Unix)>)
- [fmt command](<https://en.wikipedia.org/wiki/Fmt_(Unix)>)
- [par command](http://www.nicemice.net/par/)
