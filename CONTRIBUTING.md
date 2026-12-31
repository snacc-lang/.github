# Contributing

Thanks for having a look!

**Found a bug?** Open an issue with the smallest program that shows it, what you got, what you expected and `snacc --version`.

**Want to change something bigger?** Open an issue first. The language is small on purpose, so some good ideas still get a no, and it'd be sad to hear that after you wrote the code.

**Sending code:**

```sh
./build                     # builds the compiler from its seed
bin/snacc run tests         # the whole suite, a few minutes on a laptop
bin/snacc format compiler   # the layout
bin/snacc check compiler --library compiler
```

A bug fix comes with a test that failed before. The rest is in [conventions](https://github.com/snacc-lang/snacc/blob/main/docs/conventions.md).
