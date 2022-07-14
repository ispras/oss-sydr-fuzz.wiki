## Introduction

_"Mistakes are also important to me. I don’t cross them out of my life, or memory. And I never blame others for them."_

― Geralt of Rivia.

From this article you will learn how to use hybrid fuzzing tool **sydr-fuzz**, that combines the power of [Sydr](https://arxiv.org/abs/2011.09269) - dynamic symbolic execution tool and [AFLplusplus](https://github.com/AFLplusplus/AFLplusplus). Sydr-fuzz also supports another fuzzing engine [libFuzzer](https://llvm.org/docs/LibFuzzer.html), here is the previous [guide](https://github.com/ispras/oss-sydr-fuzz/wiki/Fuzzing-xlnt-project-with-sydr-fuzz-for-fun-and-profit) shows how to apply sydr-fuzz with libFuzzer engine. In this guide we will focus on preparing fuzz targets for AFLplusplus and Sydr, hybrid fuzzing, code coverage collection. Also we will use our crash triage tool [casr](https://arxiv.org/abs/2112.13719), and apply **Sydr** to check [security predicates](https://arxiv.org/abs/2111.05770) for finding interesting bugs using symbolic execution techniques.

Like last time, it is a hard task to find a single open source project to show all declared above features at once. I succeeded to find [FreeImage](https://sourceforge.net/projects/freeimage/) project that suits us perfectly. Let's dive into our fuzzing journey whit Sydr and AFLplusplus!