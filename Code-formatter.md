Kakoune include :format command which pipe the current buffer content to code formatter command. The formatter command should be in stdio mode.

```kak
hook global WinSetOption filetype=LANGUAGE %{
    declare-option str formatcmd 'FORMATTER_CMD'
}
```

### Example of Python with [black](https://github.com/ambv/black)

```kak
hook global WinSetOption filetype=python %{
    declare-option str formatcmd 'black -q -'
}
```