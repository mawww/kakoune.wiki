[![Tabs versus Spaces (Silicon Valley)](https://img.youtube.com/vi/V7PLxL8jIl8/0.jpg)](https://youtu.be/V7PLxL8jIl8)

## Paste some text from the clipboard without triggering indentation

Use <kbd>\\</kbd> before entering insert mode to prevent hooks from being executed in this insert session (<kbd>\\</kbd> <kbd>i</kbd> for example, then use your terminal pasting capability like <kbd>Shift</kbd> <kbd>Insert</kbd> or mouse middle click).


## Indentation and <kbd>Tab</kbd> handling — Through a mapping

``` kak
map global insert <tab> '<a-;><gt>'
```

``` kak
map global insert <s-tab> '<a-;><lt>'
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
    }
}
hook global InsertCompletionHide .* %{
    unmap window insert <tab> <c-n>
    unmap window insert <s-tab> <c-p>
}
```

## Smarttab, expandtab and noexpandtab

You can add this to your `kakrc`:

```kak
define-command -override noexpandtab %{
    hook -group noexpandtab global NormalKey <gt> %{ execute-keys -draft "xs^\h+<ret><a-@>" }
    set-option global aligntab true
    unmap global insert <backspace>
    remove-hooks global expandtab
    remove-hooks global smarttab
}

define-command -override -hidden deindent-or-backspace %{
    try %{
        execute-keys -draft <a-h><a-k> "^\h+.\z" <ret><lt>
    } catch %{
        execute-keys <backspace>
    }
}

define-command -override expandtab %{
    hook -group expandtab global InsertChar '\t' %{
        execute-keys -draft h@
    }
    map global insert <backspace> '<a-;>: deindent-or-backspace<ret>'
    set-option global aligntab false
    remove-hooks global noexpandtab
    remove-hooks global smarttab
}

define-command -override smarttab %{
    hook -group smarttab global InsertKey <tab> %{
        try %{
            execute-keys -draft <a-h><a-k> "^\h*.\z" <ret>
        } catch %{
            execute-keys -draft h@
        }
    }
    hook -group smarttab global NormalKey <gt> %{
        execute-keys -draft "xs^\h+<ret><a-@>"
    }
    set-option global aligntab false
    remove-hooks global expandtab
    remove-hooks global noexpandtab
}
```

This code adds these three commands to toggle different policy when using <kbd>Tab</kbd> and <kbd>></kbd> keys: 
- `noexpandtab` - use `tab` for everything.  
  <kbd>Tab</kbd> will insert `\t` character, and <kbd>></kbd> will use `\t` character when indenting. Aligning cursors with <kbd>&</kbd> uses `\t` character.
- `expandtab` - use `space` for everything.  
  <kbd>Tab</kbd> will insert `%opt{tabstop}` amount of spaces, and <kbd>></kbd> will indent with spaces.
- `smarttab` - indent with `tab`, align with `space`.  
  <kbd>Tab</kbd> will insert `\t` character if your cursor is inside indentation area, e.g. before any non-whitespace character, and insert spaces if cursor is after any non-whitespace character. Aligning cursors with <kbd>&</kbd> uses `space`.

## See also

- [[Wrapping|Wrapping]]