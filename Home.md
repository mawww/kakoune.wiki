Welcome to the kakoune wiki!

**The wiki is world writable, so do not hesitate to add information you found useful in it.** (See [revisions history](https://github.com/mawww/kakoune/wiki/_history))

Common topics are also covered in the [official kakoune doc](https://github.com/mawww/kakoune/tree/master/doc). Be sure to read those documents too.

If you need more help, don't hesitate to ask on freenode IRC `#kakoune` or reddit https://www.reddit.com/r/kakoune/

---

## Introduction

- [Getting Started](https://github.com/mawww/kakoune/wiki/Getting-Started)
- [Migrating from Vim](https://github.com/mawww/kakoune/wiki/Migrating-from-Vim)
- [Migrating from Vim popular plugins](https://github.com/mawww/kakoune/wiki/Migrating-from-Vim-popular-plugins)
- [Generic How To](https://github.com/mawww/kakoune/wiki/How-To)

## Keys

- [Normal mode commands](https://github.com/mawww/kakoune/wiki/Normal-mode-commands)
- [Avoid the escape key](https://github.com/mawww/kakoune/wiki/Avoid-the-escape-key)
- [Implementing user mode (Leader key)](https://github.com/mawww/kakoune/wiki/Implementing-user-mode)
- [Kakoune TV: screencasts with keys explanations](https://delapouite.github.io/kakoune-tv/)

## User Interface

- [Syntax highlighting](https://github.com/mawww/kakoune/wiki/Syntax-Highlighting)
- [Search highlighting](https://github.com/mawww/kakoune/wiki/Search-highlighting)
- [Volatile highlighting](https://github.com/mawww/kakoune/wiki/Volatile-highlighters)
- [Line flags](https://github.com/mawww/kakoune/wiki/Line-flags)
- [Custom status bar](https://github.com/mawww/kakoune/wiki/Modeline-formatting-(status-bar-in-the-bottom-right-corner))
- [Custom info boxes](https://github.com/mawww/kakoune/wiki/info-boxes-with-multiple-lines)
- [Kakoune Ink: online editor to build colorschemes](https://delapouite.github.io/kakoune-ink/)

## Integration with OS and other tools

- [Open files in specific client](https://github.com/mawww/kakoune/wiki/Open-files-in-specific-client)
- [Kak daemon helper : 1 session per project](https://github.com/mawww/kakoune/wiki/Kak-daemon-helper-:-1-session-per-project)
- [Registers and Clipboard](https://github.com/mawww/kakoune/wiki/Registers-&-Clipboard)
- [Using kakoune as a pager](https://github.com/mawww/kakoune/wiki/Using-Kakoune-as-pager)
- [Windows tips](https://github.com/mawww/kakoune/wiki/Windows-tips)
- [Fuzzy finders (FZF, FASD…)](https://github.com/mawww/kakoune/wiki/Fuzzy-finder)
- [JSON-RPC UI](https://github.com/mawww/kakoune/wiki/JSON-RPC)

## Supported tools in `rc` dir

For the meaning the content of the *Clients* column below, see [use kakoune as an IDE](https://github.com/mawww/kakoune/wiki/How-To#use-kakoune-as-an-ide)

<table><thead><tr>
<th>Name</th>
<th>Commands</th>
<th>Clients</th>
<th>Site</th>
<th>More info…</th>
</tr></thead><tbody>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/core/comment.kak">comment</a></td>
<td>comment-block, comment-line</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/base/ctags.kak">ctags</a></td>
<td>tag, tag-complete, ctags-funcinfo, ctags-enable-autoinfo, ctags-generate, update-tags</td>
<td></td>
<td><a href="https://ctags.io">https://ctags.io</a></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/core/doc.kak">doc</a></td>
<td>doc</td>
<td>docsclient</td>
<td></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/editorconfig.kak">editorconfig</a></td>
<td>editorconfig-load</td>
<td></td>
<td><a href="http://editorconfig.org">http://editorconfig.org</a></td>
<td><a href="https://github.com/mawww/kakoune/wiki/EditorConfig">editorconfig…</a></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/core/formatter.kak">format</a></td>
<td>format</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/git-tools.kak">git</a></td>
<td>git</td>
<td>docsclient</td>
<td><a href="https://git-scm.com">https://git-scm.com</a></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/go-tools.kak">go</a></td>
<td>go-complete, go-enable-autocomplete, go-disable-autocomplete, go-doc-info, go-print-signature, go-jump, go-share-selection</td>
<td>jumpclient</td>
<td><a href="https://github.com/nsf/gocode">https://github.com/nsf/gocode</a></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/core/grep.kak">grep</a></td>
<td>grep, grep-prev, grep-next</td>
<td>jumpclient, toolsclient</td>
<td></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/iterm.kak">iterm</a></td>
<td>iterm-new-vertical, iterm-new-horizontal, iterm-new-tab, iterm-new-window, iterm-focus</td>
<td></td>
<td><a href="https://www.iterm2.com">https://www.iterm2.com</a></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/jedi.kak">jedi</a></td>
<td>jedi-complete, jedi-enable-autocomplete, jedi-disable-autocomplete</td>
<td></td>
<td><a href="https://github.com/davidhalter/jedi">https://github.com/davidhalter/jedi</a></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/base/lint.kak">lint</a></td>
<td>lint, lint-enable, lint-disable, lint-prev, lint-next</td>
<td></td>
<td></td>
<td><a href="https://github.com/mawww/kakoune/wiki/Lint">lint…</a></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/core/make.kak">make</a></td>
<td>make, make-prev, make-next</td>
<td>jumpclient, toolsclient</td>
<td></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/core/man.kak">man</a></td>
<td>man</td>
<td>docsclient</td>
<td></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/racer.kak">racer</a></td>
<td>racer-complete, racer-enable-autocomplete, racer-disable-autocomplete</td>
<td></td>
<td><a href="https://github.com/racer-rust/racer">https://github.com/racer-rust/racer</a></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/ranger.kak">ranger</a></td>
<td>ranger</td>
<td></td>
<td><a href="https://github.com/ranger/ranger">https://github.com/ranger/ranger</a></td>
<td><a href="https://github.com/mawww/kakoune/wiki/Ranger">ranger…</a></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/base/spell.kak">spell</a></td>
<td>spell, spell-next, spell-replace</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/base/tmux.kak">tmux</a></td>
<td>tmux-new-vertical, tmux-new-horizontal, tmux-new-window, tmux-focus</td>
<td></td>
<td><a href="https://github.com/tmux/tmux">https://github.com/tmux/tmux</a></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/tmux-repl.kak">tmux-repl</a></td>
<td>tmux-repl-vertical, tmux-repl-horizontal, tmux-repl-window</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/base/x11.kak">x11</a></td>
<td>x11-new, x11-focus</td>
<td></td>
<td></td>
<td></td>
</tr>

<tr>
<td><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/x11-repl.kak">x11-repl</a></td>
<td>x11-repl, x11-send-text</td>
<td></td>
<td></td>
<td></td>
</tr>

</tbody></table>

## Supported languages in `rc` dir

Highlighting, indenting, tagging, building, linting…

#### Columns in the following table:

- *Alt File*: the script creates an `alt` command to switch between related buffers, for example switching between `.c` and `.h` files in **C**.
- *lintcmd*: the language can be [linted](https://github.com/mawww/kakoune/blob/master/rc/base/lint.kak) by this command external tool
- *formatcmd*: the language can be [formatted](https://github.com/mawww/kakoune/blob/master/rc/core/formatter.kak) through this external command, but you need to plug in explicitly in your `kakrc`. Example with `rust` using a [hook](https://github.com/mawww/kakoune/blob/master/doc/manpages/hooks.asciidoc):

```
hook global WinSetOption filetype=rust %{
  set window formatcmd 'rustfmt'
}
```

<table><thead><tr>
<th>Name</th>
<th>Alt File</th>
<th>formatcmd</th>
<th>lintcmd</th>
</tr></thead><tbody>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/core/asciidoc.kak">AsciiDoc</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/core/c-family.kak">C & C++</a></th>
<td>✔</td><td><a href="http://astyle.sourceforge.net/">astyle</a></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/clojure.kak">Clojure</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/coffee.kak">CoffeeScript</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/css.kak">CSS</a></th>
<td></td><td></td><td><a href="https://stylelint.io">stylelint</a></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/d.kak">D</a></th>
<td></td><td><a href="https://github.com/dlang-community/dfmt">dfmt</a></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/elm.kak">elixir</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/elixir.kak">elm</a></th>
<td></td><td><a href="https://github.com/avh4/elm-format">elm-format</a></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/go.kak">Go</a></th>
<td></td><td><a href="https://golang.org/cmd/gofmt/">gofmt</a></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/haml.kak">HAML</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/html.kak">HTML</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/hbs.kak">Handlebars</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/haskell.kak">Haskell</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/ini.kak">INI</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/java.kak">Java</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/javascript.kak">JavaScript</a></th>
<td></td>
<td><a href="https://github.com/prettier/prettier">prettier</a></td>
<td><a href="http://http://eslint.org">eslint</a></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/json.kak">JSON</a></th>
<td></td><td><a href="https://stedolan.github.io/jq/">jq</a></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/julia.kak">Julia</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/latex.kak">Latex</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/lua.kak">Lua</a></th>
<td>✔</td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/lisp.kak">LISP</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/core/makefile.kak">Makefile</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/markdown.kak">Markdown</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/moon.kak">MoonScript</a></th>
<td>✔</td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/ocaml.kak">Ocaml</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/perl.kak">Perl</a></th>
<td></td><td><a href="http://perltidy.sourceforge.net/">perltidy</a></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/php.kak">PHP</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/core/python.kak">Python</a></th>
<td></td><td><a href="https://pypi.python.org/pypi/autopep8">autopep8</a></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/pony.kak">Pony</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/pug.kak">Pug</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/ragel.kak">Ragel</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/ruby.kak">Ruby</a></th>
<td>✔</td><td><a href="http://batsov.com/rubocop/">rubocop</a></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/rust.kak">Rust</a></th>
<td></td><td><a href="https://github.com/rust-lang-nursery/rustfmt">rustfmt</a></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/sass.kak">SASS</a>
& <a href="https://github.com/mawww/kakoune/blob/master/rc/extra/scss.kak">SCSS</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/scala.kak">Scala</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/core/sh.kak">Shell</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/swift.kak">Swift</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/tupfile.kak">TUP</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/yaml.kak">YAML</a></th>
<td></td><td></td><td></td></tr>

</tbody></table>