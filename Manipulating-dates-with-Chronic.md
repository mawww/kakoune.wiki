###### [Chronic][]

> A natural language date and time parser.

# Examples

## Changing date format

### Selection

```
2018-03-21
```

### Command

``` kak
|chronic '%A, %d %B %Y'
```

### Result

```
Wednesday, 21 March 2018
```

## Incrementing / Decrementing dates

### Selection

```
2018-03-21
```

### Command

``` kak
|chronic tomorrow %F
```

### Result

```
2018-03-22
```

[Chronic]: https://github.com/alexherbo2/chronic