# HACKING

This page contains some notes for people who are interested in contributing to qpdf. It is updated as people ask questions and is not comprehensive.

# Coding style

* There's not a rigid style.
* Lexically, I prefer spaces to tabs, though older code uses tabs, and I'd rather avoid gratuitous whitespace change than fix it since unnecessary whitespace changes mess up `git annotate`, which I use heavily.
  * If you have to edit the line anyway, feel free to change tabs to spaces.
  * Don't configure your editor to automatically convert tabs to spaces on saving -- pull requests with unnecessary whitespace changes will be rejected.
* Try to keep lines to within 80 columns.
* Try to mimic the bracing and indentation style that you see in the code.
* With the exception of some test files, it is safe to automatically strip trailing whitespace. I am careful to avoid it in my edits.

# Testing

The testing style of qpdf has evolved over time. More recent tests call `assert()`. Older tests print stuff to standard output and compare the output against reference files. Many tests are a mixture of these techniques.

* The [qtest](https://qtest.sourceforge.io) style of testing is to test everything through the application. So effectively most testing is "integration testing" or "end to end testing".
  * See the [QTest Manual](https://qtest.sourceforge.io/doc/qtest-manual.html) here.
  * Keep in mind that, in spite of the recent date on the file, the vast majority of that documentation is from before 2007 and predates many test frameworks and approaches that are in use today.
* In most cases, things in the code are tested through integration tests, though the test suite is very thorough.
* In some cases, there are true "unit tests", but they are exercised through various stand-alone programs that exercise the library in particular ways, including some that have access to library internals.
  * See qpdf/test_driver.cc and qpdf/qpdf-ctest.c as well as programs in libtests.

# Coverage

You wil see calls to `QTC::TC` throughout the code. This is a "manual coverage" system described in depth in the qtest documentation linked above. In brief:

* `QTC::TC` takes two mandatory options and an optional one:
  * The first two arguments must be *string literals* and must lie on the *same source line*. This is because `qtest` finds coverage cases lexically.
  * The first argument is the scope name, usually `qpdf`. This means there is a `qpdf.testcov` file in the source directory.
  * The second argument is a case name. Each case name appears in `qpdf.testcov` with a number after it, usually `0`.
  * If the third argument is present, it is a number. `qtest` ensures that the `QTC::TC` is called for that scope and case at least once with the third argument set to every value from `0` to `n` inclusive, where `n` is the number after the coverage call.
* `QTC::TC` does nothing unless certain environment variables are set. Therefore, `QTC:TC` calls should have no side effects. (In some languages, they may be disabled at compile-time, though qpdf does not actually do this.)

So, for example, if you have this code:

```C++
QTC::TC("qpdf", "QPDF eof skipping spaces before xref",
        skipped_space ? 0 : 1);
```

and this line in `qpdf.testcov`:

```
QPDF eof skipping spaces before xref 1
```

the test suite will only pass if that line of code was called at least once with `skipped_space == 0` and at least once with `skipped_space == 1`.

The manual coverage approach ensures the reader that certain conditions were covered in testing. Use of `QTC::TC` is only part of the overall strategy. `qpdf` has a very thorough test suite because I am a very thorough tester.

I do not require testing on pull requests, but they are appreciated, and I will not merge any code that is not tested. Often someone will submit a pull request that is not adequately tested but is a good contribution. In those cases, I will often take the code, add it with tests, and accept the changes that way rather than merging the pull request as submitted.

# Historical Note

QPDF started as a work project in 2002. The first open source release was in 2008. While there have been a handful of contributors, the vast majority of the code was written by one person over many years as a side project.

I maintain a very strong commitment to backward compatibility. As such, there are many aspects of the code that are showing their age. While I believe the codebase to have high quality, there are things that I would do differently if I were doing them from scratch today. Sometimes people will suggest changes that I like but can't accept for backward compatibility reasons.

While I welcome contributions and am eager to collaborate with contributors, I have a high bar. I only accept things I'm willing to maintain over the long haul, and I am happy to help people get submissions into that state.
