# Contributing

Thanks for having a look!

**Found a bug?** Open an issue with the smallest program that shows it, what you got, what you expected and `snacc --version`.

**Got a question, or made something?** That goes into the [discussions](https://github.com/snacc-lang/snacc/discussions). We'd love to see what you made, also when it's tiny.

**Want to change something bigger?** Start with an [idea](https://github.com/snacc-lang/snacc/discussions/categories/ideas), before the code. Say what you were trying to write and what got in the way, best with a program. Everybody can say what they think, and then the maintainer decides and writes down why. The language is small on purpose, so some good ideas still get a no, and it'd be sad to hear that after you wrote the code.

**Looking for something to do?** Issues with [good first issue](https://github.com/snacc-lang/snacc/labels/good%20first%20issue) are small and say where to start.

**Sending code:**

```sh
./build                     # builds the compiler, from a released one
(cd tests/vectors && ../../bin/snacc package fetch)   # once, what the suite compares with
bin/snacc run tests         # the whole suite, a few minutes on a laptop
bin/snacc format compiler   # the layout
bin/snacc check compiler --library library
```

A bug fix comes with a test that failed before. The rest is in [conventions](https://github.com/snacc-lang/snacc/blob/main/docs/contributing/conventions.md).

**Who owns it?** Nobody. snacc is in the public domain under the [Unlicense](https://unlicense.org), and what you send us goes there too. If you port something from elsewhere, say where it's from, so that it lands in [THIRD-PARTY](https://github.com/snacc-lang/snacc/blob/main/THIRD-PARTY) with its own terms.

We have a [code of conduct](CODE_OF_CONDUCT.md). The short version: be kind.

## Using AI

Go ahead, we use it too. A few rules so that nobody's time gets wasted:

- **Say so.** One line in the pull request is enough: which tool, and for what.
- **It's your code.** Read all of it, run it, and be able to explain it. "The AI wrote that" is no answer to a question.
- **Talk to us yourself.** No generated issues, comments or replies. Translating your own words is fine.
- **Reproduce it first.** A bug or a security hole comes with a program that you ran and that shows it. Reports that nobody tried get closed.
- **Don't bring in code that isn't yours to give.** If it looks like it was copied from somewhere, find out from where.

A small change you understand beats a big one you don't.
