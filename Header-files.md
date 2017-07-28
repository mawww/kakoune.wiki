## 73 header files

The following table offers a bird eye view of kakoune C++ source code.

<table>
<tbody>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/alias_registry.hh">alias_registry.hh</a></td>
<td>Registry to add/remove command aliases</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/array_view.hh">array_view.hh</a></td>
<td>ArrayView<T> a non owning view into consecutive memory</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/assert.hh">assert.hh</a></td>
<td>kak_assert macro and associated utility functions</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/backtrace.hh">backtrace.hh</a></td>
<td>Callstack gathering utility</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/buffer.hh">buffer.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/buffer.inl.hh">buffer.inl.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/buffer_manager.hh">buffer_manager.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/buffer_utils.hh">buffer_utils.hh</a></td>
<td>Various utility functions related to buffers</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/changes.hh">changes.hh</a></td>
<td>Utilities for updating ranges/selections according to buffer changes</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/client.hh">client.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/client_manager.hh">client_manager.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/clock.hh">clock.hh</a></td>
<td>Aliases for Clock and Timepoint</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/color.hh">color.hh</a></td>
<td>Struct Color { r, g, b }</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/command_manager.hh">command_manager.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/commands.hh">commands.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/completion.hh">completion.hh</a></td>
<td>Build CandidateList from a string query used to populate menus</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/containers.hh">containers.hh</a></td>
<td>Various container related utilities, such as range based adapters and pipe syntax support (container | filter(<func>) | transform(<func>)...</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/context.hh">context.hh</a></td>
<td>Jumplist</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/coord.hh">coord.hh</a></td>
<td>BufferCoord, DisplayCoord</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/diff.hh">diff.hh</a></td>
<td>Diff algorithm implementation used on file reloading</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/display_buffer.hh">display_buffer.hh</a></td>
<td>A DisplayBuffer has a vector of DisplayLine made of DisplayAtom</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/enum.hh">enum.hh</a></td>
<td>Utilities for ad-hoc reflection support for enums</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/env_vars.hh">env_vars.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/event_manager.hh">event_manager.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/exception.hh">exception.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/face.hh">face.hh</a></td>
<td>Face struct { fg, bg, attributes }</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/face_registry.hh">face_registry.hh</a></td>
<td>This registry maps Faces with FaceAliases (like "Prompt"). Provides get_face()</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/file.hh">file.hh</a></td>
<td>Connect buffers and the underlying file system representation through read/write operations</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/flags.hh">flags.hh</a></td>
<td>Utilities for adding flag like bitwise operations on enum types</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/hash.hh">hash.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/hash_map.hh">hash_map.hh</a></td>
<td>Custom insertion order preserving hash map implementation</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/highlighter_group.hh">highlighter_group.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/highlighter.hh">highlighter.hh</a></td>
<td>An Highlighter is a function which mutates a DisplayBuffer in order to change the visual representation of a file. It could be changing text color, adding information text (line numbering for example) or replacing buffer content (folding for example)</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/highlighters.hh">highlighters.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/hook_manager.hh">hook_manager.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/input_handler.hh">input_handler.hh</a></td>
<td>modes definition: Normal, Insert, Menu, Prompt…</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/insert_completer.hh">insert_completer.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/json_ui.hh">json_ui.hh</a></td>
<td>RPC interface emitting JSON to stdout instead of printing box on the screen</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/keymap_manager.hh">keymap_manager.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/keys.hh">keys.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/line_modification.hh">line_modification.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/memory.hh">memory.hh</a></td>
<td>Utilities for tracking where memory is allocated</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/meta.hh">meta.hh</a></td>
<td>meta programming utilities</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/ncurses_ui.hh">ncurses_ui.hh</a></td>
<td>Draw the screen, the menus, the info-boxes.</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/normal.hh">normal.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/optional.hh">optional.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/option.hh">option.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/option_manager.hh">option_manager.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/option_types.hh">option_types.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/parameters_parser.hh">parameters_parser.hh</a></td>
<td>
ParametersParser provides tools to parse command parameters.
There are 3 types of parameters:
* unnamed options, which are accessed by position (ignoring named ones)
* named boolean options, which are enabled using '-name' syntax
* named string options,  which are defined using '-name value' syntax
</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/ranked_match.hh">ranked_match.hh</a></td>
<td>Fuzzy matching completion ranking utilities</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/ref_ptr.hh">ref_ptr.hh</a></td>
<td>Intrusive reference counter pointer implementation</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/regex.hh">regex.hh</a></td>
<td>Regular expression wrapping class, providing correct utf8 support on top of boost::regex</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/register_manager.hh">register_manager.hh</a></td>
<td>StaticRegister, DynamicRegister with get/set operations</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/remote.hh">remote.hh</a></td>
<td>Client/Server communication code</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/safe_ptr.hh">safe_ptr.hh</a></td>
<td>Special RefPtr variant that does not participate in lifetime handling, but asserts at destruction that the ref count is 0</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/scope.hh">scope.hh</a></td>
<td>Nested bags: global -> buffer -> window. Bring together: OptionManager, HookManager, KeymapManager and AliasRegistry</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/selection.hh">selection.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/selectors.hh">selectors.hh</a></td>
<td>select_word, select_to_next_word, select_paragraph, select_matching…</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/shared_string.hh">shared_string.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/shell_manager.hh">shell_manager.hh</a></td>
<td>Manager in charge of evaluating %sh{ } blocks</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/string.hh">string.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/unicode.hh">unicode.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/units.hh">units.hh</a></td>
<td>LineCount, ByteCount, CharCount, ColumnCount</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/unit_tests.hh">unit_tests.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/user_interface.hh">user_interface.hh</a></td>
<td>Abstract class for Ncurses, JSON and dummy UIs</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/utf8.hh">utf8.hh</a></td>
<td>utf8 decoding/encoding support functions</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/utf8_iterator.hh">utf8_iterator.hh</a></td>
<td>utf8 adapter iterator</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/utils.hh">utils.hh</a></td>
<td></td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/value.hh">value.hh</a></td>
<td>Value class, able to contain an object of any other type</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/vector.hh">vector.hh</a></td>
<td>Vector type using specific memory domain</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/window.hh">window.hh</a></td>
<td>A view on a Buffer. set_dimensions, scroll…</td></tr>

<tr><td><a href="https://github.com/mawww/kakoune/blob/master/src/word_db.hh">word_db.hh</a></td>
<td>Word Database support, maintaining the list of words available in a buffer for fast word completion</td></tr>

</tbody></table>
