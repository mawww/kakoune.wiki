## Automatically break lines at 80 chars

```kak
hook buffer InsertChar [^\n] %{
   exec -draft "gh<a-k>.{80,}<ret><a-;>bi<ret><esc>"
}
```