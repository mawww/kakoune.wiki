The programming languages listed on this page have built-in support in kakoune through the use of `rc` files.

This encompass such common operations as highlighting, indenting, tagging, building, debugging, linting…

#### Columns in the following table:

- *Name*: points to the source file of the related kak script.
- *Alt File*: the script creates an `alt` command to switch between related buffers, for example switching between `.c` and `.h` files in **C**.
- *lintcmd*: the language can be [linted](https://github.com/mawww/kakoune/blob/master/rc/base/lint.kak) by this command external tool
- *formatcmd*: the language can be [formatted](https://github.com/mawww/kakoune/blob/master/rc/tools/formatter.kak) through this external command, but you need to plug in explicitly in your `kakrc`. Example with `rust` using a [hook](https://github.com/mawww/kakoune/blob/master/doc/pages/hooks.asciidoc) (note that this hook is [added upstream](https://github.com/mawww/kakoune/commit/ac4ad861ab4ab70369cff6a774ae85e953cf9f69)):

```kak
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
<td></td><td></td>
<td><a href="https://github.com/clutchski/coffeelint">coffeelint</a></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/css.kak">CSS</a></th>
<td></td><td><a href="https://github.com/prettier/prettier">prettier</a></td><td><a href="https://stylelint.io">stylelint</a></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/d.kak">D</a></th>
<td></td><td><a href="https://github.com/dlang-community/dfmt">dfmt</a></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/elixir.kak">elixir</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/elm.kak">elm</a></th>
<td></td><td><a href="https://github.com/avh4/elm-format">elm-format</a></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/go.kak">Go</a></th>
<td></td><td><a href="https://golang.org/cmd/gofmt/">gofmt</a></td>
<td><a href="https://github.com/golang/lint">golint</a></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/haml.kak">HAML</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/html.kak">HTML</a></th>
<td></td><td><a href="https://github.com/reshape/reshape">reshape</a></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/hbs.kak">Handlebars</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/haskell.kak">Haskell</a></th>
<td></td><td></td>
<td><a href="https://github.com/ndmitchell/hlint">hlint</a></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/ini.kak">INI</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/java.kak">Java</a></th>
<td></td><td></td><td><a href="https://github.com/checkstyle/checkstyle">checkstyle</a></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/javascript.kak">JavaScript</a></th>
<td></td>
<td><a href="https://github.com/prettier/prettier">prettier</a></td>
<td><a href="https://eslint.org/">eslint</a></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/json.kak">JSON</a></th>
<td></td><td><a href="https://stedolan.github.io/jq/">jq</a><br><a href="https://github.com/prettier/prettier">prettier</a></td></td><td></td></tr>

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
<td></td><td><a href="https://github.com/OCamlPro/ocp-indent">ocp-indent</a></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/perl.kak">Perl</a></th>
<td></td><td><a href="http://perltidy.sourceforge.net/">perltidy</a></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/php.kak">PHP</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/core/python.kak">Python</a></th>
<td></td><td><a href="https://pypi.python.org/pypi/autopep8">autopep8</a><br><a href="https://github.com/ambv/black">black</a></td><td></td></tr>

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
<td></td><td><a href="https://github.com/prettier/prettier">prettier</a></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/scala.kak">Scala</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/core/sh.kak">Shell</a></th>
<td></td><td></td><td><a href="https://www.shellcheck.net/">shellcheck</a></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/swift.kak">Swift</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/extra/tupfile.kak">TUP</a></th>
<td></td><td></td><td></td></tr>

<tr><th><a href="https://github.com/mawww/kakoune/blob/master/rc/base/yaml.kak">YAML</a></th>
<td></td><td><a href="https://github.com/prettier/prettier">prettier</a></td></td><td></td></tr>

</tbody></table>

## Languages supported by the community:

- [stylus](https://github.com/Delapouite/kakoune-stylus)
- [typescript](https://github.com/atomrc/kakoune-typescript)
- [crystal](https://gitlab.com/notramo/crystal.kak)
- [elvish](https://gitlab.com/notramo/elvish.kak)