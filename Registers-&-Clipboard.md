# Sharing clipboards between tmux panes
If your kak panes are from the same session (either created through `:new` or explicitly by running in client mode `kak -c <session>`), registers are shared, so copy paste should work directly, without needing to use the system clipboard.

# Using the System Clipboard
You can use kakoune with a system clipboard tool like `xsel`.

To yank: `<a-|> xsel --input --clipboard <ret>`

To paste: `! xsel --output --clipboard <ret>`