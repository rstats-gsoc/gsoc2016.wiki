** Background

Regular expressions are powerful tools for parsing loosely structured text data. Russ Cox's "[[https://swtch.com/~rsc/regexp/regexp1.html][Regular Expression Matching Can Be Simple And
Fast]]" explains that due to backreference support, several common
regular expression engines have an time complexity which is exponential in pattern size
(including PCRE which is used by R).
One way to achieve polynomial time complexity is to drop backreference support and use the [[https://github.com/google/re2][re2]] C++
library.

** Related work

- Base R functions such as =regexpr= use PCRE when given the perl=TRUE argument. PCRE includes many useful features such as [[https://github.com/tdhock/regex-tutorial#motivation-for-using-named-capture-regular-expressions-5-minutes][named capture]], but has an exponential time complexity.
- Base R functions such as =regexpr= use TRE when given the perl=FALSE argument. TRE has a polynomial time complexity but does not include named capture groups.
- =stringr::str_match= and =stringi::stri_match= use the ICU library, which has an exponential time complexity. [[https://github.com/hadley/stringr/pull/16][The stringi package does not support named capture]].

** Coding project: library(re2)

The GSOC student should write an R package interface to the re2 C++ code, providing the R community with the first regular expression package with both named capture and polynomial time complexity.

| R function            | library | named capture | complexity  |
|-----------------------+---------+---------------+-------------|
| regexpr(perl=FALSE)   | TRE     | no            | polynomial  |
| stringi::stri_match() | ICU     | no            | exponential |
| regexpr(perl=TRUE)    | PCRE    | yes           | exponential |
| str_match_re2()       | re2     | yes           | polynomial  |

Use the [[https://github.com/tdhock/namedCapture][namedCapture]] package as a model for the re2 package API:


 and copy the tests from that package. [[https://github.com/google/re2/wiki/CplusplusAPI][RE2::PartialMatch]] C++ function
to obtain a match matrix like the output of =str_match_named=.
- Write a vignette with benchmarks.

** Mentors

Please get in touch with [[https://github.com/tdhock][Toby Dylan Hocking]] <tdhock5@gmail.com> as soon as possible.

** Tests

Do one or several --- doing more hard tests makes you more likely to
be selected.
- Easy: add the =stringr::str_match= function to the benchmark, and re-compute the timings.
- Medium: make a package with a vignette that has the benchmark timings figures.
- Hard: demonstrate that you know how to interface C++ code with R by writing a package with a function that calls some custom C++ code.

** Solutions of tests

None yet.