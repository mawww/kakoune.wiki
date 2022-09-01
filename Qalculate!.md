[Qalculate!](https://qalculate.github.io/) is a multipurpose cross-platform desktop calculator.
It is simple to use but provides power and versatility normally reserved for complicated math packages, as well as useful tools for everyday needs (such as currency conversion and percent calculation). [Features](https://qalculate.github.io/features.html) include a large library of customizable functions, unit calculations and conversion, physical constants, symbolic calculations (including integrals and equations), arbitrary precision, uncertainty propagation, interval arithmetic, plotting, and a user-friendly interface (GTK, Qt and CLI).

## Creating a quick math prompt

It can be integrated into Kakoune as a drop-in replacement of [Bc](https://github.com/mawww/kakoune/wiki/bc) for a math prompt:

```
map global normal = ': prompt math: %{exec "a%val{text}<lt>esc>|qalc -t +u8 -f -<lt>ret>"}<ret>'
```

