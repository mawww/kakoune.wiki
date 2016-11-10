Git
---

``` kak
def git-edit -params 1 -shell-candidates %{ git ls-files } %{ edit %arg{1} }
```