## Find

You can define the following command to act as a simple fuzzy file picker from the command line:
``` kak
def find -params 1 -shell-script-candidates %{ find . -type f } %{ edit %arg{1} }
```
Then `:find ` on the command line will find fuzzy matches to the first argument as you type.

From Kakoune 2022.10.31, the switches for providing command completion are discouraged in favor of the `complete-command` command.
The recommended way is now:

``` kak
define-command find -docstring "find files" -params 1 %{ edit %arg{1} }
complete-command find shell-script-candidates %{ find . -type f }
``` 

## Recursive file search under `%opt{path}` option

This command replicates Vim behavior when [`path` option contains `**` item](http://vimdoc.sourceforge.net/htmldoc/editing.html#starstar). `find` will search for file recursively, and if several files found it will prompt you a list of files to choose. This is smart function, so it tries to find match as fast as possible before going full recursive.

```kak
define-command -docstring \
"find <filename>: search for file recusively under path option: %opt{path}" \
find -params 1 %{ evaluate-commands %sh{
    file=$1
    eval "set -- $kak_buflist"
    while [ $# -gt 0 ]; do            # Check if buffer with this
        if [ "$file" = "$1" ]; then   # file already exists. Basically
            printf "%s\n" "buffer $1" # emulating what edit command does
            exit
        fi
        shift
    done
    if [ -e "$file" ]; then                     # Test if file exists under
        printf "%s\n" "edit -existing %{$file}" # servers' working directory
        exit                                    # this is last resort until
    fi                                          # we start recursive searchimg

    # if everthing  above fails - search for file under path
    eval "set -- $kak_opt_path"
    while [ $# -gt 0 ]; do
        case $1 in                        # Since we want to check fewer places
            ./) path=${kak_buffile%/*} ;; # I've swapped ./ and %/ because
            %/) path=$PWD ;;              # %/ usually has smaller scope. So
            *)  path=$1 ;;                # this trick is a speedi-up hack.
        esac
        if [ -z "${file##*/*}" ]; then # test if filename contains path
            if [ -e "$path/$file" ]; then
                printf "%s\n" "edit -existing %{$path/$file}"
                exit
            fi
        else # build list of candidates or automatically select if only one found
            for candidate in $(find -L $path -mount -type f -name "$file"); do
                if [ -n "$candidate" ]; then
                    candidates="$candidates %{$candidate} %{evaluate-commands %{edit -existing %{$candidate}}}"
                fi
            done
            if [ -n "$candidates" ]; then
                printf "%s\n" "menu -auto-single $candidates"
                exit
            fi
        fi
        shift
    done
    printf "%s\n" "echo -markup %{{Error}unable to find file '$file'}"
}}
```

This command can also be mapped to <kbd>g</kbd><kbd>f</kbd> keeping old behavior with <kbd>g</kbd><kbd>Alt+f</kbd>:

```kak
map -docstring "file non-recursive" global goto '<a-f>' '<esc>gf'
map -docstring "file" global goto 'f' '<esc>: find %val{selection}<ret>'
```

## Git

``` kak
def git-edit -params 1 -shell-script-candidates %{ git ls-files } %{ edit %arg{1} }
```

Again, the recommended way is now:
``` kak
define-command git-edit -params 1 %{ edit %arg{1} }
complete-command git-edit shell-script-candidates %{ git ls-files }
```

## FZF

[fzf](https://github.com/junegunn/fzf) is a basic fuzzy finder tool used to interactively filter large lists of data in a shell.

In the following snippets, a tmux pane is opened with fzf ready to filter a list of files and a list of current buffers.

Other kakoune lists could be filtered this way, taking [fzf.vim](https://github.com/junegunn/fzf.vim) as inspiration.

```kak
define-command -docstring 'Invoke fzf to open a file' -params 0 fzf-edit %{
    evaluate-commands %sh{
        if [ -z "${kak_client_env_TMUX}" ]; then
            printf 'fail "client was not started under tmux"\n'
        else
            file="$(find . -type f |TMUX="${kak_client_env_TMUX}" fzf-tmux -d 15)"
            if [ -n "$file" ]; then
                printf 'edit "%s"\n' "$file"
            fi
        fi
    }
}

# the original version no longer works since kak_buflist is no longer ":" separated.
# this one works even you have single quote or newline in file names.

define-command -docstring 'Invoke fzf to select a buffer' fzf-buffer %{
    evaluate-commands %sh{
        BUFFER=$(
            (
                eval "set -- $kak_buflist"
                while [ $# -gt 0 ]; do
                    printf "%s\0" "$1"
                    shift
                done
            ) |
            fzf-tmux -d 15 --read0
        )
        BUFFER=${BUFFER/\'/\'\'}
        if [ -n "$BUFFER" ]; then
            printf "buffer '%s'" "${BUFFER}"
        fi
    }
}

```

### fzf.kak

There's also a [fzf.kak](https://github.com/andreyorst/fzf.kak) plugin, that includes such features:
* Supports both x11 and tmux
* Opening files with `find`, `fd`, `rg`, `ag`
* Previewing file contents with syntax highlighting, backed by `bat`, `coderay`, `highlight`, `rogue`
* Switching buffers
* Automatic detection of your VCS to list project files. Supports:
  * Git
  * GNU Bazaar
  * Subversion
  * Mercurial
* Searching tags with [universal-ctags](https://github.com/universal-ctags/ctags)
  * Filtering tags by `kind`s for all ctags supported languages
* Searching current buffer contents
* Changing server's working directory

## Skim
Use `terminal`, `fd` with [skim](https://github.com/lotabout/skim) to open a interactively fuzzy file finder in a new terminal window.
```kak
define-command shell -docstring "Run commands in a ternimal shell" -params 1.. %{
    terminal %val{client_env_SHELL} -i -c "%arg{@}"
}
define-command find -docstring "find files" -params .. %{
    shell fd -tf %arg{@} | sk -m | while read f\; do echo eval -client %val{client} edit """$f""" \; done | kak -p %val{session}
}
complete-command find shell-script-candidates %{ fd -tf . . }
```

## Rofi

Select an open buffer using [Rofi](https://github.com/DaveDavenport/rofi/)

```kak
define-command rofi-buffers \
-docstring 'Select an open buffer using Rofi' %{ evaluate-commands %sh{
    BUFFER=$(printf "%s\n" "${kak_buflist}" | tr " " "\n" | rofi -dmenu | tr -d \')
    if [ -n "$BUFFER" ]; then
        printf "%s\n" "buffer ${BUFFER}"
    fi
} }
```

Using Ag + Rofi to select files in your project directory.

```kak
define-command rofi-files \
-docstring 'Select files in project using Ag and Rofi' %{nop %sh{
    FILE=$(ag -g "" | rofi -dmenu)
    if [ -n "$FILE" ]; then
        printf 'eval -client %%{%s} edit %%{%s}\n' "${kak_client}" "${FILE}" | kak -p "${kak_session}"
    fi
} }
```

## Fast file finder: [fasd](https://github.com/clvv/fasd) integration

Add <code>function k () kak \`fasd -f $1\`</code> to your .zshrc to open frecent files with <code>k filename</code>