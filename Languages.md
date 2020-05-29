The programming languages listed on this page have built-in support in kakoune through the use of `rc` files.

This encompass such common operations as highlighting, indenting, tagging, building, debugging…

For a list of linters that may be used alongside the support languages, refer to the [[Lint|Lint]] page.

#### Columns in the following table:

- _Name_: points to the source file of the related kak script.
- _Alt File_: the script creates an `alt` command to switch between related buffers, for example switching between `.c` and `.h` files in **C**.
- _Linting_: linting is available through third-party programs, documented on the given link
- _formatcmd_: the language can be [formatted](https://github.com/mawww/kakoune/blob/master/rc/tools/format.kak) through this external command, but you need to plug in explicitly in your `kakrc`. Example with `rust` using a [hook](https://github.com/mawww/kakoune/blob/master/doc/pages/hooks.asciidoc):

```kak
hook global WinSetOption filetype=rust %{
  set window formatcmd 'rustfmt'
}
```

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Alt File</th>
            <th>Linting</th>
            <th>formatcmd</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/asciidoc.kak">AsciiDoc</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th rowspan="2"><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/c-family.kak">C</a></th>
            <td rowspan="2">✔</td>
            <td rowspan="2"><a href="../Lint#C">yes</a></td>
            <td><a href="http://astyle.sourceforge.net/">astyle</a></td>
        </tr>
        <tr>
            <td><a href="https://www.gnu.org/software/indent/">GNU indent</a></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/c-family.kak">C++</a></th>
            <td>✔</td>
            <td><a href="../Lint#C-1">yes</a></td>
            <td><a href="http://astyle.sourceforge.net/">astyle</a></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/clojure.kak">Clojure</a></th>
            <td></td>
            <td><a href="../Lint#Clojure">yes</a></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/coffee.kak">CoffeeScript</a></th>
            <td></td>
            <td><a href="../Lint#CoffeeScript">yes</a></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/css.kak">CSS</a></th>
            <td></td>
            <td><a href="../Lint#CSS">yes</a></td>
            <td><a href="https://github.com/prettier/prettier">prettier</a></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/d.kak">D</a></th>
            <td></td>
            <td><a href="../Lint#D">yes</a></td>
            <td><a href="https://github.com/dlang-community/dfmt">dfmt</a><br /> <code>dfmt</code></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/elixir.kak">elixir</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/elm.kak">elm</a></th>
            <td></td>
            <td></td>
            <td><a href="https://github.com/avh4/elm-format">elm-format</a></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/fish.kak">fish</a></th>
            <td></td>
            <td></td>
            <td><a href="https://fishshell.com/docs/current/commands.html#fish_indent">fish_indent</a></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/go.kak">Go</a></th>
            <td></td>
            <td><a href="../Lint#Go">yes</a></td>
            <td><a href="https://golang.org/cmd/gofmt/">gofmt</a></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/haml.kak">HAML</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/html.kak">HTML</a></th>
            <td></td>
            <td></td>
            <td><a href="https://github.com/reshape/reshape">reshape</a></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/hbs.kak">Handlebars</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/haskell.kak">Haskell</a></th>
            <td></td>
            <td><a href="../Lint#Haskell">yes</a></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/ini.kak">INI</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/java.kak">Java</a></th>
            <td></td>
            <td><a href="../Lint#Java">yes</a></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/javascript.kak">JavaScript</a></th>
            <td></td>
            <td><a href="../Lint#JavaScript">yes</a></td>
            <td><a href="https://github.com/prettier/prettier">prettier</a></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/json.kak">JSON</a></th>
            <td></td>
            <td></td>
            <td><a href="https://stedolan.github.io/jq/">jq</a><br /><a href="https://github.com/prettier/prettier">prettier</a></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/julia.kak">Julia</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/latex.kak">Latex</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/lua.kak">Lua</a></th>
            <td>✔</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/lisp.kak">LISP</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/makefile.kak">Makefile</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/markdown.kak">Markdown</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/moon.kak">MoonScript</a></th>
            <td>✔</td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/nim.kak">Nim</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/ocaml.kak">Ocaml</a></th>
            <td></td>
            <td></td>
            <td><a href="https://github.com/OCamlPro/ocp-indent">ocp-indent</a></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/perl.kak">Perl</a></th>
            <td></td>
            <td></td>
            <td><a href="http://perltidy.sourceforge.net/">perltidy</a></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/php.kak">PHP</a></th>
            <td></td>
            <td><a href="../Lint#PHP">yes</a></td>
            <td></td>
        </tr>
        <tr>
            <th rowspan="2"><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/python.kak">Python</a></th>
            <td rowspan="2"></td>
            <td rowspan="2"><a href="../Lint#Python">yes</a></td>
            <td><a href="https://pypi.python.org/pypi/autopep8">autopep8</a></td>
        </tr>
        <tr>
            <td><a href="https://github.com/ambv/black">black</a></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/pony.kak">Pony</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/pug.kak">Pug</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/ragel.kak">Ragel</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/ruby.kak">Ruby</a></th>
            <td>✔</td>
            <td><a href="../Lint#Ruby">yes</a></td>
            <td> <a href="http://batsov.com/rubocop/">rubocop</a><br /> <code>rubocop -x -o /dev/null -s '${kak_buffile}' | sed -n '2,$p'</code> </td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/rust.kak">Rust</a></th>
            <td></td>
            <td></td>
            <td> <a href="https://github.com/rust-lang-nursery/rustfmt">rustfmt</a><br /> <code>rustfmt</code> </td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/sass.kak">SASS</a> &amp; <a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/scss.kak">SCSS</a></th>
            <td></td>
            <td></td>
            <td><a href="https://github.com/prettier/prettier">prettier</a></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/scala.kak">Scala</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/sh.kak">Shell</a></th>
            <td></td>
            <td><a href="../Lint#Shell">yes</a></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/swift.kak">Swift</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/tupfile.kak">TUP</a></th>
            <td></td>
            <td></td>
            <td></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/yaml.kak">YAML</a></th>
            <td></td>
            <td></td>
            <td><a href="https://github.com/prettier/prettier">prettier</a></td>
        </tr>
        <tr>
            <th><a href="https://github.com/mawww/kakoune/blob/master/rc/filetype/zig.kak">Zig</a></th>
            <td></td>
            <td></td>
            <td><a href="https://github.com/ziglang/zig">zig fmt</a><br /> <code>zig fmt --stdin</code></td>
        </tr>
    </tbody>
</table>

## Lint supported by the community:

- [stylus](https://github.com/Delapouite/kakoune-stylus)
- [typescript](https://github.com/atomrc/kakoune-typescript)
- [crystal](https://gitlab.com/notramo/crystal.kak)
- [elvish](https://gitlab.com/notramo/elvish.kak)
- [Context Free Art (CFDG)](https://github.com/TeddyDD/kakoune-cfdg)
- [Mint](https://github.com/TeddyDD/kakoune-mint)
- [Pixilang](https://github.com/TeddyDD/kakoune-pixilang)
