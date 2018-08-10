[![Tabs versus Spaces (Silicon Valley)](https://img.youtube.com/vi/V7PLxL8jIl8/0.jpg)](https://youtu.be/V7PLxL8jIl8)

## Paste some text from the clipboard without triggering indentation

Use <kbd>\\</kbd> before entering insert mode to prevent hooks from being executed in this insert session (<kbd>\\</kbd> <kbd>i</kbd> for example, then use your terminal pasting capability like <kbd>Shift</kbd> <kbd>Insert</kbd> or mouse middle click).


## Indentation and <kbd>Tab</kbd> handling — Through a mapping

Put this line in your kakrc:

```kak
map global insert <tab> '<a-;><gt>'
```

to automatically indent with spaces. The number of spaces specified in the `indentwidth` option will be used.
It can be paired to an analogous commands that deindents when <kbd>Shift</kbd> <kbd>Tab</kbd> is pressed:

```kak
map global insert <s-tab> '<a-;><lt>'
```


## Indentation and <kbd>Tab</kbd> handling — Through hooks

``` kak
hook global InsertChar \t %{ try %{
  execute-keys -draft 'h<a-h><a-k>\A\h+\z<ret><a-;>;@'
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

## See also

- [[Wrapping|Wrapping]]