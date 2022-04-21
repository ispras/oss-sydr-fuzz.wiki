## Introduction

_"Syrio says that every hurt is a lesson, and every lesson makes you better"_
 
― George R. R. Martin, A Song of Ice and Fire

This article is dedicated to fuzzing open source software. There are many proven fuzzers (libFuzzer, AFLplusplus, Honggfuzz, etc.) and much more well written tutorials. But I want to tell you about how to apply hybrid fuzzing approaches (combination of fuzzing and symbolic execution) to test open source software. For this purpose I will use our hybrid fuzzing tool **sydr-fuzz**, that combines the power of [Sydr](https://arxiv.org/abs/2011.09269) - dynamic symbolic execution tool and [libFuzzer](https://llvm.org/docs/LibFuzzer.html) - an in-process, coverage-guided, evolutionary fuzzing engine. We will learn not only how to prepare fuzz targets, do hybrid fuzzing, but also how to use our crash triage tool [casr](https://arxiv.org/abs/2112.13719), how to collect code coverage reports and apply **Sydr** to check [security predicates](https://arxiv.org/abs/2111.05770) for finding interesting bugs using symbolic execution techniques.

It is a hard task to find a single open source project to show all declared above features at once. For this purpose [xlnt](https://github.com/tfussell/xlnt) project suites very well. So, we are ready to start our journey for the glory of bug finding!