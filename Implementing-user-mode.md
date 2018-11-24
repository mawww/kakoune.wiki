Kakoune provides a simple way to bind keys to a personal namespace, the `user` mode which is triggered by the `,` by default.

```
map global user e :echo 'foo<ret>'
```

which means that `foo` will be displayed in the status bar by pressing `,e`.

If you don't find the `,` key convenient, you can remap it, for example to `<space>`:

```
# space is my leader
map global normal <space> , -docstring 'leader'
map global normal <backspace> <space> -docstring 'remove all sels except main'
map global normal <a-backspace> <a-space> -docstring 'remove main sel'
```

---
If the `user` keymode is not big enough, you can implement your own, triggered by the key you want.
Good candidates can be `<a-g>` or `<a-v>` since `g` and `v` already work quite the same.

Start by declaring a new mode:
```
declare-user-mode cmd
```

add some bindings on it:

```
map global cmd w ':write<esc>'
map global cmd e ':e<space>'
```

and finally bind a key to trigger this custom mode:

```
map global normal <a-,> ':enter-user-mode<space>cmd<ret>'
```

## Alternative way (pre 2018)

A common pattern to do that is to use the `on-key` command-line command, plus the switch statement of your shell.

``` kak
def -hidden command-mode %{
  info -title Commands %{
    :: command-line mode
    e: edit
    b: buffer mode
    w: write
    q: quit
  }
  on-key %{ %sh{
    case $kak_key in
      :) echo exec : ;;
      e) echo exec ':edit<space>' ;;
      b) echo buffer-mode ;;
      w) echo write ;;
      q) echo quit ;;
    esac
  }}
}
```

``` kak
def -hidden buffer-mode %{
  info -title 'Buffer commands' %{
    <space>: buffer
    n: next
    p: previous
  }
  on-key %{ %sh{
    case $kak_key in
      '<space>') echo exec ':buffer<space>' ;;
      n) echo buffer-next ;;
      p) echo buffer-previous ;;
    esac
  }}
}
```

Then expose the mode on a key.

``` kak
map global normal : :command-mode<ret>
```

## Spacemacs like info when pressing user key : 

by jhentula

```
map global normal <space> :space-fn<ret>

def -allow-override space-fn %{
    %sh{
    	categories=()
    	keys=()
        cmds=()
        infos=()
        IFS=,
        while IFS=, read key cmd info; do
        	keys+=($key)
                cmds+=($cmd)
                infos+=($info)
        done < ~/.config/.spacefn

	infopopup=""
        for ((i=0;i<${#keys[@]};++i)); do
            printf -v line "%s:    %s\n" "${keys[i]}" "${infos[i]}"
            infopopup+=$line
        done
        echo "info \"$infopopup\""

	onkey='on-key %{%sh{ case $kak_key in'
        for ((i=0;i<${#keys[@]};++i)); do
            printf -v line "(%s) %s ;;" "${keys[i]}" "${cmds[i]}"
            onkey+=$line
        done
        onkey+='esac}}'
        echo "$onkey"
    }
}

-----
Content of .spacefn file: 

'<space>',echo "exec <space>",Clear selection 
'h',tmux select-pane -l,Select left pane 
'j',tmux select-pane -D,Select below pane 
'k',tmux select-pane -U,Select above pane 
'l',tmux select-pane -R,Select right pane 
'f',echo "find-file",Find file 
's',echo "find-symbol",Fine symbol 
'w',echo "write",Write buffer 
'e',echo "source ${kak_buffile}",Source buffer 
'k',echo "e ~/.config/kak/kakrc",Open .kakrc 
[0-9],tmux select-window -t ${kak_key},Select window 
```