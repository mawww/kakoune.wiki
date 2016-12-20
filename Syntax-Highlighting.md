# Adding a Syntax Highlighter
Syntax highlighting is supported through highlighters. You may add your own Syntax definitions in the <code>rc</code> directory. There is a syntax highlighting section in the [highlighters.asciidoc](https://github.com/mawww/kakoune/blob/master/doc/manpages/highlighters.asciidoc) file, along with reading an existing highlighter that should give you a good idea of how highlighting works.

## Faces

Faces can be taken from the `colorscheme` files, which is what is usually done, or directly from the the list of [default faces](https://github.com/mawww/kakoune/blob/master/src/face_registry.cc#L101):

**Name, Foreground, Background**

- Default, Default, Default,
- PrimarySelection, White, Blue,
- SecondarySelection, Black, Blue,
- PrimaryCursor, Black, White,
- SecondaryCursor, Black, White,
- LineNumbers, Default, Default,
- LineNumberCursor, Default, Default, Reverse,
- MenuForeground, White, Blue,
- MenuBackground, Blue, White,
- MenuInfo, Cyan, Default,
- Information, Black, Yellow,
- Error, Black, Red,
- StatusLine, Cyan, Default,
- StatusLineMode, Yellow, Default,
- StatusLineInfo, Blue, Default,
- StatusLineValue, Green, Default,
- StatusCursor, Black, Cyan,
- Prompt, Yellow, Default,
- MatchingChar, Default, Default, Bold,
- BufferPadding, Blue, Default,
- Whitespace, Default, Default,