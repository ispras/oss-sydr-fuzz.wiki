## Introduction

_"Mistakes are also important to me. I don’t cross them out of my life, or memory. And I never blame others for them."_

― Geralt of Rivia.

From this article you will learn how to use hybrid fuzzing tool **sydr-fuzz**, that combines the power of [Sydr](https://arxiv.org/abs/2011.09269) - dynamic symbolic execution tool and [AFLplusplus](https://github.com/AFLplusplus/AFLplusplus). Sydr-fuzz also supports another fuzzing engine [libFuzzer](https://llvm.org/docs/LibFuzzer.html), here is the previous [guide](https://github.com/ispras/oss-sydr-fuzz/wiki/Fuzzing-xlnt-project-with-sydr-fuzz-for-fun-and-profit) shows how to apply sydr-fuzz with libFuzzer engine. In this guide we will focus on preparing fuzz targets for AFLplusplus and Sydr, hybrid fuzzing, code coverage collection. Also we will use our crash triage tool [casr](https://arxiv.org/abs/2112.13719), and apply **Sydr** to check [security predicates](https://arxiv.org/abs/2111.05770) for finding interesting bugs using symbolic execution techniques.

Like last time, it is a hard task to find a single open source project to show all declared above features at once. I succeeded to find [FreeImage](https://sourceforge.net/projects/freeimage/) project that suits us perfectly. Let's dive into our fuzzing journey whit Sydr and AFLplusplus!

## Preparing Fuzz Target
_If I have to choose between one evil or another, I'd rather not choose at all_

― Geralt of Rivia.

In the [guide](https://github.com/ispras/oss-sydr-fuzz/wiki/Fuzzing-xlnt-project-with-sydr-fuzz-for-fun-and-profit) for xlnt project I covered some aspects of fuzz target creation and how to add new project to [oss-sydr-fuzz](https://github.com/ispras/oss-sydr-fuzz/tree/master/projects/xlnt). Here I want to remind the basic concepts and explain the difference between fuzz targets for libFuzzer and AFLplusplus.

So, before we could start fuzzing, we have to do the following steps:

* Create a fuzz target for AFLplusplus in persistent mode. If you aren't familiar with AFLplusplus, you may look at this [tutorial](https://github.com/AFLplusplus/AFLplusplus/blob/stable/instrumentation/README.persistent_mode.md).
* Create a fuzz target for Sydr and code coverage. For this purpose, you just need to add *main* function that reads file and passes its contents to *LLVMFuzzerTestOneInput*.
* Build three executable binaries for libFuzzer, Sydr, and coverage.
* Prepare corpus.

FreeImage is already added to [oss-sydr-fuzz](https://github.com/ispras/oss-sydr-fuzz/tree/master/projects/xlnt). So, you can just clone this repository and build docker container following the [instructions](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/freeimage/README.md). For AFLplusplus in persistent mode we need to wrap *LLVMFuzzerTestOneInput* in main function with some tricks:

```c++
#include <stdint.h>
#include <unistd.h>
#include <string.h>

__AFL_FUZZ_INIT();

extern "C" int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size);

int
main()
{

#ifdef __AFL_HAVE_MANUAL_CONTROL
    __AFL_INIT();
#endif

    uint8_t *data = __AFL_FUZZ_TESTCASE_BUF;

    while (__AFL_LOOP(1000))
    {
        size_t size = __AFL_FUZZ_TESTCASE_LEN;

        LLVMFuzzerTestOneInput(data, size);
    }

    return 0;
}
```
Also, to build fuzz target for AFLplusplus we use _afl-clang-fast/afl-clang-fast++_ compiler. This is all the difference. Ok, let's build docker container for FreeImage and start fuzzing at last!
