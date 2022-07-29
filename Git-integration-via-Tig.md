[Tig](http://jonas.github.io/tig/) is an ncurses-based interface for Git

Here's how to show [`git blame`](https://git-scm.com/docs/git-blame) information in Tig:

```kak
define-command tig -params .. -docstring "Run tig" %{
	terminal env "EDITOR=kak -c %val{session}" tig %arg{@}
}
define-command tig-blame-here -docstring "Run tig blame on the current line" %{
	evaluate-commands %sh{
		dir="$(git rev-parse --show-toplevel)"
		printf %s "tig -C $dir blame -C +$kak_cursor_line -- ${kak_buffile##$dir/}"
	}
}
```

For an alternative approach, see https://github.com/mawww/kakoune/wiki/Integrating-Other-CLI-apps#tig