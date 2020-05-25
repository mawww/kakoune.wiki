A [**lint.kak**](https://github.com/mawww/kakoune/blob/master/rc/tools/lint.kak) rc script is provided by default in kakoune.

Its goal is to run an external linter program asynchronously and to display useful feedback:

- In a new `*lint-output*` buffer it will list the current diagnostic.
- In the _gutter column_ it will add red or yellow flags on each line needing your attention.
- Inline infoboxes will display messages about the issue where it's relevant.

The `lint.kak` script offers the following commands:

```
# main linting functions
def lint-buffer -docstring "Check the current buffer with a linter"
def lint-selections -docstring "Check each selection with a linter"
alias global lint lint-buffer

# switches
def lint-enable -docstring "Activate automatic diagnostics of the code"
def lint-disable -docstring "Disable automatic diagnostics of the code"

# navigation commands
def lint-next-message -docstring "Jump to the next line that contains a lint message"
def lint-prev-message -docstring "Jump to the previous line that contains a lint message"
```

In order to make the lint operations work, you must tell kakoune how to run your external linter by setting `lintcmd` option:

```
declare-option \
    -docstring %{
        The shell command used by lint-buffer and lint-selections.

        It will be given the path to a file containing the text to be
        linted, and must produce output in the format:

            {filename}:{line}:{column}: {kind}: {message}

        If the 'kind' field contains 'error', the message is treated
        as an error, otherwise it is assumed to be a warning.
    } \
    str lintcmd
```

as stated above, you need to set the `lintcmd` option with a linter that output a certain log format *on stdout*. If messages are printed on *stderr*, they won't get read by kakoune.

You can use different linters for each different languages. For instance with JavaScript, you can put
the following snippet in your `kakrc`:

```
hook global WinSetOption filetype=javascript %{
  set window lintcmd 'eslint -f ~/eslint-kakoune.js'
  lint-enable
}
```

in this case we're setting [eslint](http://eslint.org/) as our `lintcmd`. In order for eslint to output something
that can be digested by kakoune, we need to specify a [custom formatter](https://github.com/Delapouite/eslint-formatter-kakoune).

# Pylint

To use pylint, add the following snippet in your `kakrc`:

```
hook global WinSetOption filetype=python %{
    set window lintcmd %{ run() { pylint --msg-template='{path}:{line}:{column}: {category}: {msg_id}: {msg} ({symbol})' "$1" | awk -F: 'BEGIN { OFS=":" } { if (NF == 6) { $3 += 1; print } }'; } && run }
    lint-enable
}
```
where we needed to modify `pylint` output format to use 1-based columns and emit an error category that is parseable by `lint.kak`.

# PHP

```
#lint https://github.com/mawww/kakoune/issues/2828
hook global WinSetOption filetype=php %{
    set window lintcmd 'run() { cat "$1" | phpcs --standard=WordPress-Core --report="emacs" --stdin-path="$kak_buffile" - | sed "s/ - /: /" ; } && run'
    set window formatcmd 'phpcbf -q --standard=WordPress-Core --stdin-path="$kak_buffile" - || true'
    lint-enable
}
```

# JavaScript eslint

`npm i -g eslint-formatter-kakoune`

```kak
hook global WinSetOption filetype=javascript %{
    set window lintcmd 'run() { cat "$1" | npx eslint -f ~/.npm-global/lib/node_modules/eslint-formatter-kakoune/index.js --stdin --stdin-filename "$kak_buffile";} && run '
    # using npx to run local eslint over global
    # formatting with prettier `npm i prettier --save-dev`
    set window formatcmd 'npx prettier --stdin-filepath=${kak_buffile}'

    alias window fix format2 # the patched version, renamed to `format2`.
    lint-enable
}

# Formatting with eslint:
define-command eslint-fix %{
	evaluate-commands -draft -no-hooks -save-regs '|' %sh{
		path_file_tmp=$(mktemp kak-formatter-XXXXXX)
		printf %s\\n "write -sync \"${path_file_tmp}\"
		nop %sh{ npx eslint --fix \"${path_file_tmp}\" }

		execute-keys '%|cat<space>$path_file_tmp<ret>'
		nop %sh{rm -f "${path_file_tmp}"}
		"
	}
}
```

The above formatting command copies the contents of the buffer into a temporary file outside your project directory which may lead to wrong settings for `eslint`. If you have [jq](https://github.com/stedolan/jq) available in your shell (or another JSON processor), you can do the following instead. It pipes the buffer into `eslint` on `stdin` and replaces it with the fixed output from `eslint`:

```kak
define-command format-eslint -docstring %{
    Formats the current buffer using eslint.
    Respects your local project setup in eslintrc.
} %{
    evaluate-commands -draft -no-hooks -save-regs '|' %{
        # Select all to format
        execute-keys '%'

        # eslint does a fix-dry-run with a json formatter which results in a JSON output to stdout that includes the fixed file.
        # jq then extracts the fixed file output from the JSON. -j returns the raw output without any escaping.
        set-register '|' %{
            format_out="$(mktemp)"
            cat | \
            npx eslint --format json \
                       --fix-dry-run \
                       --stdin \
                       --stdin-filename "$kak_buffile" | \
            jq -j ".[].output" > "$format_out"
            if [ $? -eq 0 ] && [ $(wc -c < "$format_out") -gt 4 ]; then
                cat "$format_out"
            else
                printf 'eval -client %s %%{ fail eslint formatter returned an error %s }\n' "$kak_client" "$?" | kak -p "$kak_session"
                printf "%s" "$kak_quoted_selection"
            fi
            rm -f "$format_out"
        }

        # Replace all with content from register:
        execute-keys '|<ret>'
    }
}
```

# Ruby Rubocop

When using Ruby version management, it might be convenient to set link to [rubocop](https://github.com/rubocop-hq/rubocop) in `/usr/local/bin/` like so `sudo ln -s path/to/rubocop /usr/local/bin/rubocop`. If using [rvm](https://rvm.io/), use `wrappers` folder to locate rubocop binary: `~/.rvm/gems/ruby-x.x.x/wrappers/rubocop`

```kak
hook global WinSetOption filetype=ruby %{
    set-option window lintcmd 'run() { cat "$1" | /usr/local/bin/rubocop -s "$kak_buffile"; } && run '
    set-option window formatcmd '/usr/local/bin/rubocop -a "$kak_buffile"'
    lint-enable
}
```