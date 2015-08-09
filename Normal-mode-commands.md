A list of key and commands for normal mode. Meant to supplement the
 [keymap](https://raw.githubusercontent.com/mawww/kakoune/master/doc/keymap) - especially for people using alternate keyboard layouts.

<table>
  <tr><th>Key</th><th> </th><th>ALT</th><th>CTRL</th></tr>
  <tr>
    <th>!</th>
    <td class="none">insert command output</td>
    <td class="alt">append command output</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>$</th>
    <td class="none">pipe each selection through shell command and keep the ones whose command succeed</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>%</th>
    <td class="none">select whole buffer</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>&#8203;Down</th>
    <td class="none">move down</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>&#8203;End</th>
    <td class="none">select to line end</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>&#8203;Escape</th>
    <td class="none">end macro recording</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>&#8203;Home</th>
    <td class="none">select to line begin</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>&#8203;Left</th>
    <td class="none">move left</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>&#8203;PageDown</th>
    <td class="none">scroll one page down</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>&#8203;PageUp</th>
    <td class="none">scroll one page up</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>&#8203;Right</th>
    <td class="none">move right</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>&#8203;Space</th>
    <td class="none">remove all selection except main</td>
    <td class="alt">remove main selection</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>&#8203;Up</th>
    <td class="none">move up</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>&amp;</th>
    <td class="none">align selection cursors</td>
    <td class="alt">copy indentation</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>&apos;</th>
    <td class="none">rotate main selection</td>
    <td class="alt">rotate selections content</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>&gt;</th>
    <td class="none">indent</td>
    <td class="alt">indent, including empty lines</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>&lt;</th>
    <td class="none">deindent</td>
    <td class="alt">deindent, not including incomplete indent</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>*</th>
    <td class="none">set search pattern to main selection content</td>
    <td class="alt">set search pattern to main selection content, do not detect words</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>,</th>
    <td class="none">user mappings</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>.</th>
    <td class="none">repeat last insert command</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>/</th>
    <td class="none">select next given regex match</td>
    <td class="alt">select previous given regex match</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>:</th>
    <td class="none">enter command prompt</td>
    <td class="alt">ensure selection cursor is after anchor</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>;</th>
    <td class="none">reduce selections to their cursor</td>
    <td class="alt">swap selections cursor and anchor</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>?</th>
    <td class="none">extend with next given regex match</td>
    <td class="alt">extend with previous given regex match</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>@</th>
    <td class="none">convert tabs to spaces in selections</td>
    <td class="alt">convert spaces to tabs in selections</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>A</th>
    <td class="none">insert at line end</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>a</th>
    <td class="none">insert after selected text</td>
    <td class="alt">select whole object</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>b</th>
    <td class="none">select to prevous word start</td>
    <td class="alt">select to prevous WORD start</td>
    <td class="ctrl">scroll one page up</td>
  </tr>
  <tr>
    <th>B</th>
    <td class="none">extend to prevous word start</td>
    <td class="alt">extend to prevous WORD start</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>C</th>
    <td class="none">copy selection on next lines</td>
    <td class="alt">copy selection on previous lines</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>c</th>
    <td class="none">change selected text</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>d</th>
    <td class="none">erase selected text</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>E</th>
    <td class="none">extend to next word end</td>
    <td class="alt">extend to next WORD end</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>e</th>
    <td class="none">select to next word end</td>
    <td class="alt">select to next WORD end</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>F</th>
    <td class="none">extend to next character included</td>
    <td class="alt">extend to previous character included</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>f</th>
    <td class="none">select to next character included</td>
    <td class="alt">select to previous character included</td>
    <td class="ctrl">scroll one page down</td>
  </tr>
  <tr>
    <th>g</th>
    <td class="none">go to location</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>G</th>
    <td class="none">extend to location</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>h</th>
    <td class="none">move left</td>
    <td class="alt">select to line begin</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>H</th>
    <td class="none">extend left</td>
    <td class="alt">extend to line begin</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>i</th>
    <td class="none">insert before selected text</td>
    <td class="alt">select inner object</td>
    <td class="ctrl">jump forward in jump list</td>
  </tr>
  <tr>
    <th>I</th>
    <td class="none">insert at line begin</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>j</th>
    <td class="none">move down</td>
    <td class="alt">join lines</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>J</th>
    <td class="none">extend down</td>
    <td class="alt">join lines and select spaces</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>k</th>
    <td class="none">move up</td>
    <td class="alt">keep selections matching given regex</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>K</th>
    <td class="none">extend up</td>
    <td class="alt">keep selections not matching given regex</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>l</th>
    <td class="none">move right</td>
    <td class="alt">select to line end</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>L</th>
    <td class="none">extend right</td>
    <td class="alt">extend to line end</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>m</th>
    <td class="none">select to matching character</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>M</th>
    <td class="none">extend to matching character</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>n</th>
    <td class="none">select next current search pattern match</td>
    <td class="alt">select previous current search pattern match</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>N</th>
    <td class="none">extend with next current search pattern match</td>
    <td class="alt">extend with previous current search pattern match</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>o</th>
    <td class="none">insert on new line below</td>
    <td class="alt"></td>
    <td class="ctrl">jump backward in jump list</td>
  </tr>
  <tr>
    <th>O</th>
    <td class="none">insert on new line above</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>P</th>
    <td class="none">paste before selected text</td>
    <td class="alt">paste every yanked selection before selected text</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>p</th>
    <td class="none">paste after selected text</td>
    <td class="alt">paste every yanked selection after selected text</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>Q</th>
    <td class="none">start or end macro recording</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>q</th>
    <td class="none">replay recorded macro</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>r</th>
    <td class="none">replace with character</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>R</th>
    <td class="none">replace selected text with yanked text</td>
    <td class="alt">replace selected text with yanked text</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>s</th>
    <td class="none">select regex matches in selected text</td>
    <td class="alt">split selected text on line ends</td>
    <td class="ctrl">push current selections in jump list</td>
  </tr>
  <tr>
    <th>S</th>
    <td class="none">split selected text on regex matches</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>T</th>
    <td class="none">extend to next character</td>
    <td class="alt">extend to previous character</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>t</th>
    <td class="none">select to next character</td>
    <td class="alt">select to previous character</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>u</th>
    <td class="none">undo</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>U</th>
    <td class="none">redo</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>v</th>
    <td class="none">move view</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>W</th>
    <td class="none">extend to next word start</td>
    <td class="alt">extend to next WORD start</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>w</th>
    <td class="none">select to next word start</td>
    <td class="alt">select to next WORD start</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>X</th>
    <td class="none">extend line</td>
    <td class="alt">crop selections to whole lines</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>x</th>
    <td class="none">select line</td>
    <td class="alt">extend selections to whole lines</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>y</th>
    <td class="none">yank selected text</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>Z</th>
    <td class="none">save selections</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>z</th>
    <td class="none">restore selections</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>[</th>
    <td class="none">select to object start</td>
    <td class="alt">select to inner object start</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>]</th>
    <td class="none">select to object end</td>
    <td class="alt">select to inner object end</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>`</th>
    <td class="none">convert to lower case in selections</td>
    <td class="alt">swap case in selections</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>{</th>
    <td class="none">extend to object start</td>
    <td class="alt">extend to inner object start</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>|</th>
    <td class="none">pipe each selection through filter and replace with output</td>
    <td class="alt">pipe each selection through command and ignore output</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>}</th>
    <td class="none">extend to object end</td>
    <td class="alt">extend to inner object end</td>
    <td class="ctrl"></td>
  </tr>
  <tr>
    <th>~</th>
    <td class="none">convert to upper case in selections</td>
    <td class="alt"></td>
    <td class="ctrl"></td>
  </tr>
</table>