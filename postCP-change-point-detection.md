** Background

Change-point detection algorithms are useful for analyzing time series data that exhibit abrupt changes in distribution.

** Related work

There are many R packages for multiple change-point detection, but only a few are able to compute error bands (confidence intervals) for change point locations.

| paper         | package | status                  | time        |
|---------------+---------+-------------------------+-------------|
| [[http://link.springer.com/article/10.1007%252Fs11222-011-9258-8][Rigaill et al]] | [[https://cran.r-project.org/web/packages/EBS/index.html][EBS]]     | too slow | $O(KN^2)$   |
| [[http://www.sciencedirect.com/science/article/pii/S0167947313002326][Luong et al]]   | [[https://cran.r-project.org/src/contrib/Archive/postCP/][postCP]]  | buggy  | $O(N)$      |
| [[http://onlinelibrary.wiley.com/doi/10.1111/rssb.12047/abstract][Frick et al]]   | [[https://cran.r-project.org/package%3DstepR][stepR]]   | code works              | [[http://www.lancs.ac.uk/~maidston/maidstonepickering2013.pdf][near-linear]] |

Last time I checked (25 Nov 2015), CRAN has put the [[https://cran.r-project.org/web/packages/postCP/][postCP package]] in the Archive: "Archived on 2014-09-26 as misused .C(DUP = FALSE) and failed its checks on several platforms, including Solaris and Linux under valgrind."

** Coding project: postCP back on CRAN

Start from [[https://cran.r-project.org/src/contrib/Archive/postCP/postCP_1.7.2.tar.gz][the most recent version of postCP on CRAN]], and make the necessary changes to get it passing checks and back on CRAN.

Writing a vignette and tests for this package would also be nice.

** Mentors

[[https://github.com/tdhock][Toby Dylan Hocking]] <tdhock5@gmail.com> wrote this wiki page and could co-mentor since he would be a user of the postCP package. Gregory Nuel nuel@math.cnrs.fr is listed as a Contact on postCP and any interested students should email him to ask if he wants to be a mentor.

** Tests

Do one or several --- doing more hard tests makes you more likely to
be selected.
- Easy: run =example(postCP)= and explain why the output is problematic.
- Medium: ??
- Hard: demonstrate that you know how to interface C++ code with R using =.C= and/or =.Call=.

** Solutions of tests

Students, please post a link to your test results here.
