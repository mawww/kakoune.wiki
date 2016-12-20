You can put the following line in your kakrc:
```
hook global BufCreate .* %{editorconfig-load}
```
That will set options from editor config for every file you open in Kakoune.

[Source](https://github.com/mawww/kakoune/pull/514#issuecomment-264867203)