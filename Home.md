Welcome to the kakoune wiki!

**The wiki is world writable, so do not hesitate to add information you found useful in it.** (See [revisions history](https://github.com/mawww/kakoune/wiki/_history))

It offers extra knowledge complementing common topics covered in the [README](https://github.com/mawww/kakoune/blob/master/README.asciidoc) and in the [official kakoune doc](https://github.com/mawww/kakoune/tree/master/doc). So be sure to read those documents beforehand.

If you need more help, don't hesitate to ask on:

- [libera IRC `#kakoune`](https://web.libera.chat/?channels=kakoune)
- [discuss (forum / mailing list)](https://discuss.kakoune.com/)
- https://www.reddit.com/r/kakoune/

---

## Onboarding

- [Why Kakoune?](https://kakoune.org/why-kakoune/why-kakoune.html)
- [Walkthrough / tutorial](https://github.com/mawww/kakoune/blob/master/contrib/TRAMPOLINE)
- [[Migrating from Vim|Migrating-from-Vim]]
- [[Migrating from Vim popular plugins|Migrating-from-Vim-popular-plugins]]
- [Migrating from Vis](https://github.com/martanne/vis/wiki/Differences-from-Kakoune)

## Keys

- [[Normal mode commands|Normal-mode-commands]] — cheat sheet of all keys used in normal mode (also with `alt`, `ctrl`)
- [[Avoid the escape key|Avoid-the-escape-key]] — leave insert mode quickly
- [[Ambiguous Keys]] - how to deal with `<c-i>` versus `<tab>` in the terminal
- [[Implementing user mode (Leader key)|Implementing-user-mode]] — organize personal mappings
- [Kakoune explain](https://delapouite.github.io/kakoune-explain) — translate kakoune keys sequence to plain english
- [Kakoune TV](https://delapouite.github.io/kakoune-tv/) — screencasts with keys explanations

## Editing

- [[Indentation & Tabulation|Indentation-and-Tabulation]] — tabs vs spaces
- [[Wrapping|Wrapping]] — stop at 80chars
- [[Selections|Selections]] — derived text manipulation primitives
- [[Selections Combinations|Selections-Combinations]] — discover `<a-z>` and `<a-Z>`
- [[Regex|Regex]] — expressions used in prompt, for searching, splitting, filtering…
- [[Undo tree|Undo-tree]] — navigate through history
- [[Increment and Decrement|Increment-and-Decrement]]
- [[Reverse search|Reverse-search]] - `<a-/>`

## Configuring

- [[Running commands at startup]] - How to use the `kakrc` file and `autoload` directory
- [[Setting Plugin Options]] - Some plugins' options can't just be set directly in `kakrc`

## Emulation in other Editors

- Emacs - [kakoune.el](https://github.com/jmorag/kakoune.el)
- VS Code: 
    - [Dance](https://github.com/71/dance/): Kakoune emulation in native operations
    - [kakoune-mode](https://git.sr.ht/~reykjalin/kakoune-mode): Kakoune process used as editing driver

## User Interface

Tips to customize the way kakoune looks in the terminal

- [[Highlighters|Highlighters]] — enhance buffer content, with syntax color
- [[Line flags|Line-flags]] — line numbers, gutter signs
- [[Status line|Status-Line]] — modeline
- [[Info boxes|Info-boxes]] — interactive help
- [Kakoune Ink](https://delapouite.github.io/kakoune-ink/) — online editor to build colorschemes
- [[Highlight status line|distinguish-between-focused-and-unfocused-clients-in-Tmux]] - distinguish between focused and unfocused clients in tmux

## Integration with OS and other tools

- [[Languages|Languages]] — support for `C`, `C++`, `Java`, `Python`…
- [[IDE|IDE]] — organize multiple windows
- [[Bar|Bar]] – use lemonbar / polybar to display extra info like the buffer list
- [[Dynamic Window Title]] - use the terminal title to display a buffer list
- [Kak daemon helper : 1 session per project](https://github.com/mawww/kakoune/wiki/Kak-daemon-helper-:-1-session-per-project)
- [[Registers & Clipboard|Registers---Clipboard]] — cut, copy, paste with system
- [[macOS tips|macOS-tips]] — specific to the Apple OS
- [[Windows tips|Windows-tips]] — specific to the Microsoft OS
- [[Fuzzy finders|Fuzzy-finder]] — FZF, FASD…
- [[JSON-RPC UI|JSON-RPC]] — build custom UI
- [[bc|Bc]] — increment numbers, simple math…
- [[Qalculate!|Qalculate]] — advanced math…
- [[wc|Wc]] — count chars, words, lines
- [[Shell Scripting|Shell-scripting]]
- [[Manipulating dates with Chronic]] — Changing time format, Incrementing / Decrementing dates
- [[Readline]] - Making `bash` and other apps that use Readline feel more Kakoune-y
- [[zsh zle|zsh-zle]] - make zsh line editor Kakoune Style (like Readline for zsh)

## Plugins

Find Plugins: https://kakoune.org/plugins.html

- [[Writing Plugins]] — Tips, tricks and conventions
- [[Documenting Plugins]] — What to write and where
- [[Installing Plugins]] — How to add somebody else's plugin to your configuration
- [[Plugin Managers]] — tools that are aimed to simplify maintenance of installed plugins.

## Supported tools in `rc` dir

For the meaning the content of the _Clients_ column below, see [[use kakoune as an IDE|IDE]]

<table><thead><tr>
<th>Name</th>
<th>Commands</th>
<th>Clients</th>
<th>Site</th>
<th>More info…</th>
</tr></thead><tbody>

<tr><th colspan=6><h3>rc/detection<h3></th></tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/detection/editorconfig.kak">editorconfig</a></td>
<td>editorconfig-load</td>
<td></td>
<td><a href="http://editorconfig.org">http://editorconfig.org</a></td>
<td><a href="https://github.com/mawww/kakoune/wiki/EditorConfig">editorconfig…</a></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/detection/modeline.kak">modeline</a></td>
<td>modeline-parse</td>
<td></td>
<td><a href="https://neovim.io/doc/user/options.html#auto-setting">:h modeline</a></td>
<td></td>
</tr>

<tr><th colspan=6><h3>rc/tools<h3></th></tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/tools/clang.kak">clang</a></td>
<td>clang-parse, clang-complete, clang-enable-autocomplete, clang-enable-diagnostics, clang-diagnostics-next</td>
<td></td>
<td><a href="https://clang.llvm.org/">https://clang.llvm.org</a></td>
<td><a href="https://github.com/mawww/kakoune/wiki/Clang">clang…</a></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/tools/comment.kak">comment</a></td>
<td>comment-block, comment-line, align-selections-left</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/tools/ctags.kak">ctags</a></td>
<td>tag, tag-complete, ctags-funcinfo, ctags-enable-autoinfo, ctags-generate, update-tags</td>
<td></td>
<td><a href="https://ctags.io">https://ctags.io</a></td>
<td><a href="https://github.com/mawww/kakoune/wiki/Ctags">ctags…</a></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/tools/doc.kak">doc</a></td>
<td>doc</td>
<td>docsclient</td>
<td></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/tools/format.kak">format</a></td>
<td>format, format-buffer, format-selections</td>
<td></td>
<td></td>
<td><a href="https://github.com/mawww/kakoune/wiki/Format">format…</a></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/tools/git.kak">git</a></td>
<td>git</td>
<td>docsclient</td>
<td><a href="https://git-scm.com">https://git-scm.com</a></td>
<td><a href="https://github.com/mawww/kakoune/wiki/Git-integration-via-Tig">Integrating Tig</a></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/tools/grep.kak">grep</a></td>
<td>grep, grep-previous-match, grep-next-match</td>
<td>jumpclient, toolsclient</td>
<td></td>
<td><a href="https://github.com/mawww/kakoune/wiki/Grep">grep…</a></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/windowing/iterm.kak">iterm</a></td>
<td>iterm-new-vertical, iterm-new-horizontal, iterm-new-tab, iterm-new-window, iterm-focus</td>
<td></td>
<td><a href="https://www.iterm2.com">https://www.iterm2.com</a></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/tools/lint.kak">lint</a></td>
<td>lint, lint-enable, lint-disable, lint-prev, lint-next</td>
<td></td>
<td></td>
<td><a href="https://github.com/mawww/kakoune/wiki/Lint">lint…</a></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/tools/make.kak">make</a></td>
<td>make, make-prev, make-next</td>
<td>jumpclient, toolsclient</td>
<td></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/tools/man.kak">man</a></td>
<td>man</td>
<td>docsclient</td>
<td></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/tools/spell.kak">spell</a></td>
<td>spell, spell-next, spell-replace</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr><th colspan=6><h3>rc/tools/go<h3></th></tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/tools/go/go-tools.kak">go</a></td>
<td>go-complete, go-enable-autocomplete, go-disable-autocomplete, go-doc-info, go-print-signature, go-jump, go-share-selection</td>
<td>jumpclient</td>
<td><a href="https://github.com/nsf/gocode">https://github.com/nsf/gocode</a></td>
<td></td>
</tr>

<tr><th colspan=6><h3>rc/tools/python<h3></th></tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/tools/python/jedi.kak">jedi</a></td>
<td>jedi-complete, jedi-enable-autocomplete, jedi-disable-autocomplete</td>
<td></td>
<td><a href="https://github.com/davidhalter/jedi">https://github.com/davidhalter/jedi</a></td>
<td></td>
</tr>

<tr><th colspan=6><h3>rc/tools/rust<h3></th></tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/tools/rust/racer.kak">racer</a></td>
<td>racer-complete, racer-enable-autocomplete, racer-disable-autocomplete</td>
<td></td>
<td><a href="https://github.com/racer-rust/racer">https://github.com/racer-rust/racer</a></td>
<td></td>

<tr><th colspan=6><h3>rc/windowing<h3></th></tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/windowing/kitty.kak">kitty</a></td>
<td>kitty-terminal, kitty-terminal-tab, kitty-focus, kitty-repl</td>
<td></td>
<td><a href="https://github.com/kovidgoyal/kitty">https://github.com/kovidgoyal/kitty</a></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/windowing/screen.kak">screen</a></td>
<td>screen-terminal-vertical, screen-terminal-horizontal, screen-terminal-window, screen-focus</td>
<td></td>
<td><a href="https://www.gnu.org/software/screen/">https://www.gnu.org/software/screen/</a></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/windowing/tmux.kak">tmux</a></td>
<td>tmux-terminal-vertical, tmux-terminal-horizontal, tmux-terminal-window, tmux-focus</td>
<td></td>
<td><a href="https://github.com/tmux/tmux">https://github.com/tmux/tmux</a></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/windowing/repl/tmux.kak">tmux-repl</a></td>
<td>tmux-repl-vertical, tmux-repl-horizontal, tmux-repl-window</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/windowing/x11.kak">x11</a></td>
<td>x11-terminal, x11-focus</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/windowing/repl/x11.kak">x11-repl</a></td>
<td>x11-repl, x11-send-text</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr><th colspan=6><h3>rc/filetype<h3></th></tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/rust.kak">rust</a></td>
<td></td>
<td></td>
<td></td>
<td><a href="https://github.com/mawww/kakoune/wiki/Rust">rust...</a></td>
</tr>

</tr>
</tbody></table>
