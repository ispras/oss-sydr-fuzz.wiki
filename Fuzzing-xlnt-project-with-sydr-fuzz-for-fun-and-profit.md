## Introduction

_"Syrio says that every hurt is a lesson, and every lesson makes you better"_
 
― George R. R. Martin, A Song of Ice and Fire

This article is dedicated to fuzzing open source software. There are many proven fuzzers (libFuzzer, AFLplusplus, Honggfuzz, etc.) and much more well written tutorials. But I want to tell you about how to apply hybrid fuzzing approaches (combination of fuzzing and symbolic execution) to test open source software. For this purpose I will use our hybrid fuzzing tool **sydr-fuzz**, that combines the power of [Sydr](https://arxiv.org/abs/2011.09269) - dynamic symbolic execution tool and [libFuzzer](https://llvm.org/docs/LibFuzzer.html) - an in-process, coverage-guided, evolutionary fuzzing engine. We will learn not only how to prepare fuzz targets, do hybrid fuzzing, but also how to use our crash triage tool [casr](https://arxiv.org/abs/2112.13719), how to collect code coverage reports and apply **Sydr** to check [security predicates](https://arxiv.org/abs/2111.05770) for finding interesting bugs using symbolic execution techniques.

It is a hard task to find a single open source project to show all declared above features at once. For this purpose [xlnt](https://github.com/tfussell/xlnt) project suites very well. So, we are ready to start our journey for the glory of bug finding!

## Preparing fuzz target

_"It is no easy thing to slay a dragon, but it can be done."_

― George R.R. Martin, A Song of Ice and Fire

The first thing we might want to do is to find an function or a code snippet for fuzzing. For complex projects like (suricata, postgresql, nginx, etc.) it is a hard task: you need a good comprehension of code int!rnals  and build system. Fortunately, our project is a library. It has nice API and it is easy to build. 

So, what is [xlnt](https://github.com/tfussell/xlnt)? Xlnt is a modern C++ library for manipulating spreadsheets in memory and reading/writing them from/to XLSX files. Let's look at API maybe we could found some functions, that could load .xlsx file?

In [xlnt.hpp](https://github.com/tfussell/xlnt/blob/master/include/xlnt/xlnt.hpp) header very interesting header is included:

```c++
#include <xlnt/workbook/workbook.hpp>
```

In this header there is a bunch of interesting functions that work with xlsx files. I put an eye on this [function](https://github.com/tfussell/xlnt/blob/master/include/xlnt/workbook/workbook.hpp#L530):

```c++
/// <summary>
/// Interprets byte vector data as an XLSX file and sets the content of this
/// workbook to match that file.
/// </summary>
void load(const std::vector<std::uint8_t> &data);
```
Yes, that's exactly what we need! Function Interprets byte vector data as an XLSX file. So it parses xls file in other words and input function parameters suites well to libFuzzer. Ok, we have a target function, now we need a plan to do:

