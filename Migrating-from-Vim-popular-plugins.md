This page lists how tasks performed by popular Vim plugins can be executed by kakoune native commands.

## Plugins

- [tabular](#tabular)
- [vim-exchange](#vim-exchange)
- [vim-swap](#vim-swap)
- [vim-highlightedyank](#vim-highlightedyank)
- [vim-textobj-entire](#vim-textobj-entire)
- [vim-textobj-indent](#vim-textobj-indent)
- [NERD Commenter / vim-commentary](#nerd-commenter--vim-commentary)
- [syntastic](#syntastic)
- [vim-gitgutter](#vim-gitgutter)
- [rainbow](#rainbow)
- [vim-hexokinase](#vim-hexokinase)
- [latex-unicoder.vim](#latex-unicodervim)

## tabular

https://github.com/godlygeek/tabular

Easily align text.

#### vim usage

from

```
one = 1
two = 2
three = 3
four = 4
```

`:Tab/=`

to

```
one   = 1
two   = 2
three = 3
four  = 4
```

#### kakoune usage

- select all buffer `%`
- select all `=` chars with `s=`
- confirm selection with `<cr>`
- use the align command `&`

## vim-exchange

https://github.com/tommcdo/vim-exchange

Easy text exchange operator for Vim.

#### vim usage

    cx

    On the first use, define the first {motion} to exchange. On the second use, define the second {motion} and perform the exchange.

#### kakoune usage

Let's say we want to exchange the words bananas and chocolate in the following sentence :

I like bananas but I prefer chocolate

- select the word `bananas` (without the trailing white space, for example by placing the
cursor on the letter `b` and select until the end of the word using the `e` movement)
- save this selection to the default mark register (^) with `Z`
- select the word `chocolate`
- append the previous selection from the default mark register with `<a-z> a`
- rotate the selections content with `<a-)>` forward or `<a-(>` backward

Note that this approach is not limited to only 2 selections.

## vim-swap

https://github.com/machakann/vim-swap

Swap delimited items, like function arguments `(foo, bar, quux)` to `(quux, foo, bar)`

#### vim usage

new operator are available to do the swapping `g<` and `g>`

#### kakoune usage

- select inside the parens with `<a-i>(`
- split selection pressing `S`, then `, ` (notice trailing white space) and confirm `<cr>`
- rotate the selections content with `<a-)>`

## vim-highlightedyank

https://github.com/machakann/vim-highlightedyank

Make the yanked region apparent!

#### vim usage

By adding this plugin, every time you yank something, like a text-object, it will briefly flash to visually confirm that you yanked what you intented.

#### kakoune usage

It is in kakoune's DNA to always highlight the current selections, so there's no surprise. It always matches your expectations.

## vim-textobj-entire

https://github.com/kana/vim-textobj-entire

Entire content of buffer.

#### vim usage

It avoids the `ggVG` dance. Let you do things like `yie` to yank all buffer.

#### kakoune usage

Use the builtin `%`. To yank all buffer: `%y`

## vim-textobj-indent

https://github.com/kana/vim-textobj-indent

#### vim usage

Add the `i` text object to select a block of lines which are similarly indented to the current line. Example to delete `dii`.

#### kakoune usage

Use the builtin `i` text object. Example to delete `<a-i>id`

## NERD Commenter / vim-commentary

https://github.com/scrooloose/nerdcommenter
https://github.com/tpope/vim-commentary

#### vim usage

use the new command `gc` followed by a move or a text-object to add comments.

#### kakoune usage

use the [builtin commands](https://github.com/mawww/kakoune/blob/master/rc/tools/comment.kak) `comment-block` and `comment-line`.

## syntastic

https://github.com/vim-syntastic/syntastic

#### vim usage

syntastic runs an external tool in background to find syntax errors. it then updates the UI to show them

#### kakoune usage

use the [builtin lint commands](https://github.com/mawww/kakoune/blob/master/rc/tools/lint.kak).
When you provide the correct path to the external tool for a given language (example `eslint` for JavaScript files), it will list the errors in a dedicated buffer (similar to location list in vim), add error and warning flags in the gutter and also show inline infoboxes displaying error messages.

## vim-gitgutter

https://github.com/airblade/vim-gitgutter

#### vim usage

vim-gitgutter displays signs like `+` (green) or `-` (red) near line numbers indicating additions or deletions of code.

#### kakoune usage

use the [builtin git command](https://github.com/mawww/kakoune/blob/master/rc/tools/git.kak) `git show-diff`

## rainbow

https://github.com/luochen1990/rainbow or https://github.com/p00f/nvim-ts-rainbow

#### vim usage

This plugin help you read complex codes were composed of a mass of different kinds of parentheses by showing different levels of parentheses in different colors

#### kakoune usage

There are [Kak-rainbow](https://github.com/Bodhizafa/kak-rainbow), [Kakoune-rainbow](https://github.com/listentolist/kakoune-rainbow), [Kak-rainbower](https://github.com/crizan/kak-rainbower), or [Kakeidoscope](https://git.sr.ht/~orchid/kakeidoscope) plugins.

## vim-hexokinase

https://github.com/RRethy/vim-hexokinase

#### vim usage

The plugin for asynchronously displaying the colours in the file (`#rrggbb`, `#rgb`, `rgb(a)?` functions, `hsl(a)?` functions, web colours, custom patterns).

#### kakoune usage

Try [Kakoune-palette](https://github.com/Delapouite/kakoune-palette) or [Colorcol](https://github.com/SolitudeSF/colorcol) plugins. If non satisfied you, check out [this discuss](https://discuss.kakoune.com/t/colorize-hexadecimal-colors/1623).

## latex-unicoder.vim

https://github.com/joom/latex-unicoder.vim

#### vim usage

`latex-unicoder` installs a command, which, given highlighted LaTeX, converts the selection to Unicode.

#### kakoune usage

The [texpand](https://github.com/thoughtpatterns/texpand) utility gives a complementary Kakoune snippet to convert lone LaTeX macros to Unicode. With the split command (e.g., `S <ret>`), the provided command could be used to convert sequences of macros.

## Bonus time

Kakoune also has many [plugins](http://kakoune.org/plugins.html) on its own!
