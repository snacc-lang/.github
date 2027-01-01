# snacc

A friendly little programming language.

```
main := (sys: System) {
    mut total := 0
    for n in 1..11 { total += n * n }
    sys.stdout.print("the squares add up to {total}")
}
```

- [snacc](https://github.com/snacc-lang/snacc): the compiler, the library and all the tools
- [discussions](https://github.com/snacc-lang/snacc/discussions): ask something, or show what you made
- [snacc.bar](https://snacc.bar): the website, with a [tour](https://snacc.bar/manual/docs/tour) and the manual

It's young and still changing, so expect a rough edge here and there. If you hit one, [tell us](https://github.com/snacc-lang/snacc/issues).
