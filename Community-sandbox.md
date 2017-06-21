**This page is intended as an incubator for great kak scripts.**

Members of the community can write down ideas of functionalities they don't have the time or skill to implement right now.

Other members can then chime in and offer their support or solutions.

## Done

- `gF`: a more intelligent go to file command, that modify the current selection under / after the cursor so it matches a fs path, and try opening it by optionally trying appending common file extension if needed. https://github.com/Delapouite/kakoune-goto-file

## Wish list

- surround.kak: better handling of asymmetric HTML/XML tags, like in the original. https://github.com/mawww/kakoune/pull/1295
- Keybinding for copying selections on matching substrings vertically https://github.com/mawww/kakoune/issues/1115  https://github.com/mawww/kakoune/pull/1116
- Support for raw ansi escape codes by transforming them into highlight ranges. Use case: kak as a pager with syntax highlighting for exotic file formats via [highlight.js](https://highlightjs.org/) or [Andre Simon's highlight](http://www.andre-simon.de/doku/highlight/en/highlight.php) etc.
- Persistent undo
- Restore cursor position on open
- [Splitjoin](https://github.com/AndrewRadev/splitjoin.vim) vim plugin functionality
- [parinfer](https://github.com/shaunlebron/parinfer/blob/master/lib/doc/integrating.md)
- [join](https://github.com/sk1418/Join)