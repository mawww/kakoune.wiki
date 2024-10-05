[![Tabs versus Spaces (Silicon Valley)](https://img.youtube.com/vi/V7PLxL8jIl8/0.jpg)](https://youtu.be/V7PLxL8jIl8)

## Basic Settings

Kakoune has two relevant settings you might want to check: `tabstop` sets the width of each tab character (inserted with the `<tab>` key), and `indentwidth` sets the number of spaces inserted or removed by the `>` and `<` commands.

If you're the kind of person who hates tabs for indentation and only wants to use spaces, you'll probably want to map `<tab>` to something else, and control the amount of indenting by setting `indentwidth`.

If you're the kind of person who hates spaces for indentation and only wants to use tabs, you'll probably want to set `indentwidth` to 0 (which means "indent with a tab, not spaces") and control the amount of indenting by setting `tabstop`.


## Paste some text from the clipboard without triggering indentation

Use <kbd>\\</kbd> before entering insert mode to prevent hooks from being executed in this insert session (<kbd>\\</kbd> <kbd>i</kbd> for example, then use your terminal pasting capability like <kbd>Shift</kbd> <kbd>Insert</kbd> or mouse middle click).


## Indentation and <kbd>Tab</kbd> handling — Through a mapping

``` kak
# except for Makefile
hook global WinSetOption filetype=(?!makefile).* %{
  map global insert <tab> '<a-;><a-gt>'
  map global insert <s-tab> '<a-;><a-lt>'
}
```

## Indentation and <kbd>Tab</kbd> handling — Through hooks

``` kak
hook global InsertChar \t %{ try %{
  execute-keys -draft "h<a-h><a-k>\A\h+\z<ret><a-;>;%opt{indentwidth}@"
}}
```

``` kak
hook global InsertDelete ' ' %{ try %{
  execute-keys -draft 'h<a-h><a-k>\A\h+\z<ret>i<space><esc><lt>'
}}
```

## Use <kbd>Tab</kbd> for both indenting and completion

When the completion menu is visible in insert mode, <kbd>Tab</kbd> and <kbd>Shift</kbd> <kbd>Tab</kbd> will cycle through the available options. When the completion menu is not shown, or when the character before the cursor is whitespace, <kbd>Tab</kbd> and <kbd>Shift</kbd> <kbd>Tab</kbd> are just handled normally, so the previous tab-expansion example still works.

```kak
hook global InsertCompletionShow .* %{
    try %{
        # this command temporarily removes cursors preceded by whitespace;
        # if there are no cursors left, it raises an error, does not
        # continue to execute the mapping commands, and the error is eaten
        # by the `try` command so no warning appears.
        execute-keys -draft 'h<a-K>\h<ret>'
        map window insert <tab> <c-n>
        map window insert <s-tab> <c-p>
        hook -once -always window InsertCompletionHide .* %{
            unmap window insert <tab> <c-n>
            unmap window insert <s-tab> <c-p>
        }
    }
}
```

## Smarttab, expandtab and noexpandtab

You can use [smarttab.kak](https://github.com/andreyorst/smarttab.kak) plugin. It provides these commands to toggle different policy when using <kbd>Tab</kbd> and <kbd>></kbd> keys: 
- `noexpandtab` - use `tab` for everything.  
  <kbd>Tab</kbd> will insert `\t` character, and <kbd>></kbd> will use `\t` character when indenting. Aligning cursors with <kbd>&</kbd> uses `\t` character.
- `expandtab` - use `space` for everything.  
  <kbd>Tab</kbd> will insert `%opt{indentwidth}` amount of spaces, and <kbd>></kbd> will indent with spaces.
- `smarttab` - indent with `tab`, align with `space`.  
  <kbd>Tab</kbd> will insert `\t` character if your cursor is inside indentation area, e.g. before any non-whitespace character, and insert spaces if cursor is after any non-whitespace character. Aligning cursors with <kbd>&</kbd> uses `space`.

If you are looking for a more faithful implementation of vim's `expandtab` and `softtabstop` options, try this gist: [vimtab.kak](https://gist.github.com/dojoteef/f1b8ce9a8b9dd0562e1c1344fc16ab63). Just copy and paste it into your `kakrc` file and set the options as you wish. It also respects the usage of `\` to disable hooks for insert mode, thus allowing you to insert a `<tab>` even when `expandtab` is enabled.

## See also

- [[Wrapping|Wrapping]]
- [[EditorConfig]]
- [Autoedit](https://github.com/mawww/kakoune/blob/master/doc/autoedit.asciidoc)
- [lineindent.kak](https://github.com/lenormf/kakoune-extra/blob/master/lineindent.asciidoc)