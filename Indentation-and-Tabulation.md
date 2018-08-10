[![Tabs versus Spaces (Silicon Valley)](https://img.youtube.com/vi/V7PLxL8jIl8/0.jpg)](https://youtu.be/V7PLxL8jIl8)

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
map global insert <s-tab> '<a-;><lt>'
```


## Expand tabs to spaces when `<tab>` is pressed

This effectively makes tab jump to the next tabstop, and replace the newly inserted tab with the right amount of spaces.

``` kak
hook global InsertChar \t %{ try %{
    execute-keys -draft h %opt{indentwidth}@
} }
```

When `\t` is inserted, it will go back one char (`h`), and expand tabs (`@`), converting the tab into the number of spaces configured with `indentwidth` (instead of the default, which is to use `tabstop`). 
This in an exposable context (`-draft`).

You probably also want to be able to delete a `indentwidth`'s worth of spaces when you press `<backspace>`:

```kak
map global insert <backspace> ⌫
hook global InsertChar ⌫ %{ try %{
    execute-keys <backspace>
    try %{
        execute-keys -draft hGh <a-k>\A\h+\z<ret> <lt>
    } catch %{
        execute-keys <backspace>
    }
} }
```

This is a messy workaround, which should soon become unnecessary. This will intercept `<backspace>`, and replace it with the unicode character "⌫" (this can be substituted with a different character if you plan to type "⌫" into your buffers). Then the hook will execute, deleting the unicode character. The hook the checks if the part of the line before the cursor is all whitespace (`hGh <a-k>\A\h+\z<ret>`). If it is, reduce the indentation (`<lt>`), otherwise execute the normal backspace behavior.

## Use Tab for both indenting and completion

When the completion menu is visible in insert mode, `<tab>` and `<s-tab>` will cycle through the available options. When the completion menu is not shown, or when the character before the cursor is whitespace, `<tab>` and `<s-tab>` are just handled normally, so the previous tab-expansion example still works.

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

## See also

- [[Wrapping|Wrapping]]