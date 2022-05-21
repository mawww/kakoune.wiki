## C++ tooling setup

If you want to use Clang tools (e.g. clangd via kak-lsp) to hack on Kakoune's C++ sources. you'll need to create a `compile_commands.json` file so the Clang tool will use the correct build flags.

One solution is to wrap your `make` invocations with [bear](https://github.com/rizsotto/Bear):

    bear -- make debug=yes clean all

Another solution is to [teach the build system to output `compile_commands.json`](https://github.com/krobelus/kakoune/commit/compile-commands).