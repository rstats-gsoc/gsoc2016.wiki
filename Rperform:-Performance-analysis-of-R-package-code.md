## Background

There exists various tools and software to help developers across different languages [test the performance](https://en.wikipedia.org/wiki/Profiling_%28computer_programming%29) of their code. This analysis can be performed in terms of quantifiable metrics such as time, memory, etc. R, however, lacks a standard tool for performance testing R packages. [Rperform](https://github.com/analyticalmonk/Rperform) had started as a [GSoC 2015 project](https://github.com/rstats-gsoc/gsoc2015/wiki/Test-timings-on-Travis) to tackle the same problem.
From its README, 
> Rperform is an R package that makes it easy for R package developers to track quantitative performance metrics of their code, over time. It focuses on providing changes, related to time and memory, brought over in the package’s performance metrics over subsequent development versions and across git branches. Also, you can use Rperform with travis-ci to do performance testing during your travis build by adding some sample scripts to your git repository.

This particular project will mainly deal with improving and expanding on Rperform's functionalities as well as implementing a coherent user interface (UI) for the package developers to view the performance analysis of their code.

## Related work

**TODO** what tools exist in other languages? e.g. Wes McKinney's vbench project for python, airspeedvelocity and codespeed.<br>
Tools employing visualization and version control:
* [airspeedvelocity (asv)](https://github.com/spacetelescope/asv): A tool for benchmarking Python packages over their lifetime. The results are displayed in an interactive web frontend that requires only a basic static webserver to host.
* [vbench](https://github.com/pydata/vbench): A lightweight Python library to catch performance regressions. It integrates with git to run performance benchmarks for every revision of source repository, persisting the results in SQLite and generating graphs with matplotlib.
* [codespeed](https://github.com/tobami/codespeed/)

Tools employing visualization:
* [snakeviz](https://jiffyclub.github.io/snakeviz/): A browser based graphical viewer for the output of Python’s cProfile module.
* [dotTrace (_Not open source_)](http://www.jetbrains.com/profiler/index.html): Performance profiler for .NET apps. Returns a very detailed analysis.
* [Prophiler](https://github.com/fabfuel/prophiler): A PHP profiler & developer toolbar built for phalcon web framework. Good UI.

Other examples: [stats.js](https://github.com/mrdoob/stats.js/), [benchmark](https://github.com/google/benchmark) by Google


Rperform is a first-of-its-kind package for detailed performance analysis of R packages.

Various tools are available for profiling R code such as _lineprof_, _Rprof_, _proftools_, _summaryRprof_, etc. These tools have limitations which make them unsuitable for performing relatively large-scale code performance analysis, which is required by package developers.

Tools such as Rprof, R's sampling/statistical profiler, stops the execution of code at regular intervals (typically few milliseconds or seconds). It then records which function or line of code is currently being executed. In this manner, a memory/time profile is built. 
summaryRprof and proftools are examples of packages which help summarize the output from Rprof. [profvis](https://github.com/rstudio/profvis) is an interesting tool currently in development for visualizing code profiling data as well.

But such profiling methods make profiling a time-consuming and strenuous task for package developers when faced with multiple files across directories. Moreover, there's no simple way to compare across different versions of a package's git repository. **Rperform** overcomes these limitations and provides additional functionalities such as visualization and integration with Travis-CI builds. It builds on top of the [testthat](https://github.com/hadley/testthat) framework allowing developers to use testthat unit tests for performance analysis in addition to correctness testing if they want.

Finally, Rperform's two critical advantage are: 
* [Ability to perform and visualize runtime and memory analysis of code across git versions and branches.](https://github.com/analyticalmonk/Rperform/wiki/Plotting-package-metrics-with-Rperform) This can help us answer questions like "which commit contains the bit of code that slowed down my R package?".
* [Ability to include Rperform's analysis in the development workflow by integration with Travis-CI.](https://github.com/analyticalmonk/Rperform/wiki/Integrating-Rperform-with-Travis-CI) This can help us answer questions such as "does this Pull Request change the speed or memory usage of my R package?" before performing a merge. More on this below.

## Details of your coding project

There are several focus areas which will be worked upon on this project. They include:

* _Improvement of the visualization functions_:
One of the most prominent and helpful feature of Rperform are the visualization functions it provides. Here's an example plot generated by Rperform after analyzing the runtime performance of a unit test from Hadley Wickham's [stringr](https://github.com/hadley/stringr) package.

![Rperform plot](https://github.com/analyticalmonk/Rperform/wiki/images/stringr_plottime.jpeg) 

Details about the same can be found on the [Rperform Wiki](https://github.com/analyticalmonk/Rperform/wiki/Plotting-package-metrics-with-Rperform). The visualization functions need to be improved upon and more functions will be required to be added. Maybe the plots can be made interactive using packages such as [animint](https://github.com/tdhock/animint). The direction this aspect of the project takes will heavily depend on how the UI implementation is done (see below).

* _Creating a coherent and useful user interface_: Currently, Rperform does have a function which generates a webpage comprised of multiple plots obtained after analyzing the package code. However, there is a need for development of a proper user interface for the package developer to be able to interact meaningfully with the results. Inspiration for the same can be taken from projects such as [asv](https://github.com/spacetelescope/asv) and [codespeed](https://github.com/tobami/codespeed/). **TODO** list specific features from these other tools that you would like to implement.
Some potentially useful features are:
    * Option to display plots for various files using a dropdown menu. Also, being able to display multiple plots at the same time for comparison purposes.
    * Function to find a commit that produces a large regression (inspired from [asv](http://asv.readthedocs.org/en/latest/using.html#finding-a-commit-that-produces-a-large-regression)).
    * Make the plots interactive. Hovering over a datapoint provides details about the commit such as date, author, etc.

* _Improvement and addition of multiple functionalities_: Rperform currently provides metrics for two cases. First is by comparing multiple commits in a single branch. In the second case, metrics are provided across two specified branches which can then be compared. The latter case isn't fully developed and needs to be worked upon. Also, being able to compare specific commits separated by a decent amount of commits in between would be useful. This is explored in an issue [here](https://github.com/analyticalmonk/Rperform/issues/1). Currently the performance analysis of commits can be done in a sequential manner.<br><br>
**Some of the most important questions that Rperform could answer are "does this Pull Request change the speed or memory usage of my R package?" and "which commit contains the bit of code that slowed down my R package?"** So the package developer knows where to look to solve the regression. Assuming that a gh-page and Travis build has been setup for the repo, Rperform can help answer such questions. By including few scripts in the package's git repo, a webpage can be generated comprised of performance plots. Every time a travis build is triggered by pushing from the local repo, the webpage will be generated on the repo's gh-page. This can be done by using the scripts to run Rperform commands before the build on the Travis machine. And then pushing to the gh-pages branch. Details can be found [here](https://github.com/analyticalmonk/Rperform/wiki/Integrating-Rperform-with-Travis-CI). 
<br>However, the same functionality hasn't been implemented successfully for PR builds as of now. Primary obstacle being the information (name) of the branch from which a PR originates being unavailable in the Travis environment. An [issue](https://github.com/travis-ci/travis-ci/issues/4643) is open on Travis' tracker addressing the same.<br> There are two possible ways to deal with this:<br>
1.) Wait for the Travis developers to implement the required functionality. Getting it done on the Travis machine itself would be the ideal and most efficient way to deal with this.<br>
2.) Look for a temporary way around. One way would be to modify the scripts to allow the developers to specify the branch name in one of them itself before making a PR. One issue that can arise with such a method is that of conflicts arising in large projects during merging due to multiple developers modifying the same script. Maybe specify a work-flow to do the same. Or look for another way altogether.


* _Development of a test suite_: Rperform currently lacks adequate number of unit tests. With increased functionality, working on this aspect will become even more important. **TODO** what tests currently exist? What tests would you like to write?

## Expected impact

Currently, package developers that use GitHub and Travis can only judge Pull Requests in terms of Unit/Regression tests and code coverage. Rperform will make it easy to also judge Pull Requests in terms of performance metrics, e.g. does this PR make my code faster or slower?

## Mentors

* [Toby Dylan Hocking](https://github.com/tdhock) initiated and mentored the project last year.
* [Joshua Ulrich](https://github.com/joshuaulrich) has agreed to co-mentor this year.

## Tests

- Easy: something that any useR should be able to do, e.g. download some existing package listed in the Related Work, and run it on some example data.
- Medium: something a bit more complicated. You can encourage students to write a script or some functions that show their R coding abilities.
- Hard: Can the student write a package with Rd files, tests, and vigettes? If your package interfaces with non-R code, can the student write in that other language?

## Solutions of tests

Students, please post a link to your test results here.
