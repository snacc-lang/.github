# Contributing

Thanks for having a look!

**Found a bug?** Open an issue with the smallest program that shows it, what you got, what you expected and `snacc --version`.

**Want to change something bigger?** Open an issue first. The language is small on purpose, so some good ideas still get a no, and it'd be sad to hear that after you wrote the code.

**Sending code:**

```sh
./build                     # builds the compiler from its seed
bin/snacc run tests         # the whole suite, a few minutes on a laptop
bin/snacc format compiler   # the layout
bin/snacc check compiler --library library
```

A bug fix comes with a test that failed before. The rest is in [conventions](https://github.com/snacc-lang/snacc/blob/main/docs/contributing/conventions.md).

## Using AI

Go ahead, we do too (nearly all of snacc is written with it). A few rules so that nobody's time gets wasted:

- **Say so.** One line in the pull request is enough: which tool, and for what.
- **It's your code.** Read all of it, run it, and be able to explain it. "The AI wrote that" is no answer to a question.
- **Talk to us yourself.** No generated issues, comments or replies. Translating your own words is fine.
- **Reproduce it first.** A bug or a security hole comes with a program that you ran and that shows it. Reports that nobody tried get closed.
- **Don't bring in code that isn't yours to give.** If it looks like it was copied from somewhere, find out from where.

A small change you understand beats a big one you don't.
