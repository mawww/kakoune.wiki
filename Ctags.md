Kakoune provides the `ctags.kak` script, but this won't work with out of the box ctags from sourceforge.net. It relies on the readtags command that is available in universal-ctags, but not installed by default. The easiest way would be to use ctags from http://github.com/universal-ctags/ctags which will install the readtags command.

## Search for `tags` file

Use the following [hook](https://github.com/mawww/kakoune/blob/master/doc/pages/hooks.asciidoc) to search for a `tags` file in the current directory, then parent directories, until found or the home or root directory is reached.

```
hook global WinCreate .* %{
    evaluate-commands %sh{
        path="$PWD"
        while [ "$path" != "$HOME" ] && [ "$path" != "/" ]; do
            if [ -e "./tags" ]; then
                printf "%s\n" "set-option -add window ctagsfiles %{$path/tags}"
                break
            else
                cd ..
                path="$PWD"
            fi
        done
    }
}
```

This is equivalent to vim's `:set tags=./tags;` option.