## Introduction

_"Mistakes are also important to me. I don’t cross them out of my life, or memory. And I never blame others for them."_

― Geralt of Rivia.

From this article you will learn how to use hybrid fuzzing tool **sydr-fuzz**, that combines the power of [Sydr](https://arxiv.org/abs/2011.09269) - dynamic symbolic execution tool and [AFLplusplus](https://github.com/AFLplusplus/AFLplusplus). Sydr-fuzz also supports another fuzzing engine [libFuzzer](https://llvm.org/docs/LibFuzzer.html), here is the previous [guide](https://github.com/ispras/oss-sydr-fuzz/wiki/Fuzzing-xlnt-project-with-sydr-fuzz-for-fun-and-profit) that shows how to apply sydr-fuzz with libFuzzer engine. In this guide we will focus on preparing fuzz targets for AFLplusplus and Sydr, hybrid fuzzing, code coverage collection. Also, we will use our crash triage tool [Casr](https://arxiv.org/abs/2112.13719), and apply **Sydr** to check [security predicates](https://arxiv.org/abs/2111.05770) for finding interesting bugs using symbolic execution techniques.

Like last time, it is a hard task to find a single open source project to show all declared above features at once. I succeeded to find [FreeImage](https://sourceforge.net/projects/freeimage/) project that suits us perfectly. Let's dive into our fuzzing journey with Sydr and AFLplusplus!

## Preparing Fuzz Target
_"If I have to choose between one evil or another, I'd rather not choose at all"_

― Geralt of Rivia.

In the [guide](https://github.com/ispras/oss-sydr-fuzz/wiki/Fuzzing-xlnt-project-with-sydr-fuzz-for-fun-and-profit) for xlnt project I covered some aspects of fuzz target creation and how to add new project to [oss-sydr-fuzz](https://github.com/ispras/oss-sydr-fuzz/tree/master/projects/xlnt). Here I want to remind the basic concepts and explain the difference between fuzz targets for libFuzzer and AFLplusplus.

So, before we could start fuzzing, we have to do the following steps:

* Create a fuzz target for AFLplusplus in persistent mode. If you aren't familiar with AFLplusplus, you may look at this [tutorial](https://github.com/AFLplusplus/AFLplusplus/blob/stable/instrumentation/README.persistent_mode.md).
* Create a fuzz target for Sydr and code coverage. For this purpose, you just need to add *main* function that reads file and passes its contents to *LLVMFuzzerTestOneInput*.
* Build three executable binaries for AFLplusplus, Sydr, and coverage.
* Prepare corpus.

FreeImage is already added to [oss-sydr-fuzz](https://github.com/ispras/oss-sydr-fuzz/tree/master/projects/freeimage). So, you can just clone this repository and build docker container following the [instructions](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/freeimage/README.md). For AFLplusplus in persistent mode we need to wrap *LLVMFuzzerTestOneInput* in main function with some tricks:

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

Furthermore, we use _afl-clang-fast/afl-clang-fast++_ compiler to build fuzz target for AFLplusplus. This is all the difference. Ok, let's build docker container for FreeImage and start fuzzing!

## Fuzzing

_"Sometimes there’s monsters, sometimes there’s money. Rarely both. That’s the life."_


― Geralt of Rivia.

Before starting sydr-fuzz for fuzzing we have to write simple config in toml format. Here below is a configuration file _load_from_memory_tiff-afl++.toml_ for FreeImage:

```toml
exit-on-time = 3600

[sydr]
args = "-l debug"
target = "/load_from_memory_tiff_sydr @@"
jobs = 4

[aflplusplus]
target = "/load_from_memory_tiff_afl"
args = "-t 60000 -i /corpus_tiff"
jobs = 16

[cov]
target = "/load_from_memory_tiff_cov @@"
```

Let's have a brief look at this config file:
 
**exit-on-time** - is an optional parameter that takes time in seconds. If during this time (1 hour in our case) the coverage does not increase, fuzzing is automatically terminated.

`[sydr]` table may contain the following parameters:

**args** is an arguments string for Sydr. Options for log files and input files are set automatically.

**target** is a command line for target program to run. Instead input file name use `@@`.

**jobs** is a number of Sydr's to run. Default is 1.

`[aflplusplus]` table contains arguments for AFLplusplus.

`[cov]` table contains target run string for code coverage binary.

To sum up, we will start fuzzing with 16 AFLplusplus instances and 4 Sydr jobs. Fuzzing process will stop if coverage will not increase for 1 hour. The most important thing is that for running parallel fuzzing with AFLplusplus sydr-fuzz uses smart algorithm to start fuzzing instances with different additional arguments. This algorithm is based on [recomendations](https://github.com/AFLplusplus/AFLplusplus/blob/stable/docs/fuzzing_in_depth.md#c-using-multiple-cores) given by AFLplusplus developers. Well, let's build docker:

    $ sudo docker build -t oss-sydr-fuzz-freeimage .

And run:

    $ sudo docker run -v /etc/localtime:/etc/localtime:ro --privileged --network host --rm -it -v $PWD:/fuzz oss-sydr-fuzz-freeimage /bin/bash

Change directory to `/fuzz:`

    # cd /fuzz

Run hybrid fuzzing:

    # sydr-fuzz -c load_from_memory_tiff-afl++.toml run

![fuzz-start](https://user-images.githubusercontent.com/38811376/179510998-f7ead7a0-5672-4c94-b5f2-c17acbba2d32.png)

Finally, we started _sydr-fuzz_. Firstly, _sydr-fuzz_ copies initial corpus directory to it's project corpus directory and minimizes it with _afl-cmin_. After cmin step fuzzing is started. Let's wait until fuzzing is finished.

![fuzz-end](https://user-images.githubusercontent.com/38811376/179511085-55a2c282-ce55-4f48-8c3d-d3936122b1af.png)

According to log we found 394 crashes. Fuzzing was stopped by exit-on-time (Testing aborted programmatically). Sydr was executed 613 times. Before we start collecting coverage and checking security predicates, let's minimize resulting corpus:

    $ sydr-fuzz  -c load_from_memory_tiff-afl++.toml cmin

![cmin-start](https://user-images.githubusercontent.com/38811376/179511380-bb4d6fd2-8370-4ed6-97e0-d823a160e57a.png)

Good, we have minimized corpus (2526 files).

![cmin-end](https://user-images.githubusercontent.com/38811376/179511406-f4bace74-af4c-4566-8888-fe2dfa10ddfe.png)

Now we can collect code coverage and check security predicates.

## Coverage

_"Jaskier: Actually, I've always wanted to know, do witchers ever retire?_

_Geralt: Yeah, when they slow and get killed."_


― Geralt of Rivia.

To collect coverage in lcov format we run this command:

    # sydr-fuzz -c load_from_memory_tiff-afl++.toml cov-export -- -format=lcov > load.lcov

![cov-export](https://user-images.githubusercontent.com/38811376/179512003-488404a7-18c2-4104-9eb5-8c208d417b62.png)

After getting .lcov file let's get html report:

    # genhtml -o load-html load.lcov

![source](https://user-images.githubusercontent.com/38811376/179245530-31d2a079-223f-4fe1-9a84-cb4137d6b3b3.png)

Great, now we can see which parts of code sydr-fuzz has reached. It's time to check security predicates!

## Security Predicates

_"Toss a coin to your witcher_

_O' valley of plenty_

_O' valley of plenty_

_O'_

_Toss a coin to your witcher_

_O' valley of plenty"_

— Jaskier.

The idea behind security predicates shortly described in xlnt [guide](https://github.com/ispras/oss-sydr-fuzz/wiki/Fuzzing-xlnt-project-with-sydr-fuzz-for-fun-and-profit). Let's check security predicates. Well, resulting corpus is still not small. I suggest to check security predicates on subset of inputs (for example 500 inputs) using 32 Sydr jobs.

    $ sydr-fuzz -c load_from_memory_tiff-afl++.toml security --jobs 32 --runs 500

![security-start](https://user-images.githubusercontent.com/38811376/179517326-a01f6306-e06d-4906-9f9f-dd8cebda875a.png)

Let's wait for a while...

![security-end](https://user-images.githubusercontent.com/38811376/179541120-dc579816-712b-4e22-be83-1adbd499c8e4.png)

After security predicates checking we have 398 crash inputs (4 new inputs) and 831 verified inputs by sanitizers: _intoverflow/bounds/zerodiv/null: 811/20/0/0_. Detailed analysis of verified integer overflow that was found during security predicates check you can find in this [issue](https://sourceforge.net/p/freeimage/bugs/347).

Okay, we still have 398 crashes. Let's run Casr for crash triage.

## Crash Triage

_"Beware of an old man in a profession where men usually die young."_

― Geralt of Rivia.

Let's start crash triage using this command:

    $ sydr-fuzz -c load_from_memory_tiff-afl++.toml casr

![casr](https://user-images.githubusercontent.com/38811376/179744377-4142b6fe-f315-441b-9852-e007e8456ed7.png)

Firstly, crash reports (.casrep) for each crash are created. We use AFLplusplus binary compiled with sanitizers for that. The main component of report is a stack trace. Our crash triaging is based on stack trace comparison. Next step is a deduplication of equal stack traces (we consider that such crashes are the same). After deduplication phase crash clustering begins. Then crash inputs are copied next to reports and some information is updated. At the last step for each clustered crash input our `caesar` tool is used to get crash report on binary without sanitizers. It might be useful during crash analysis to see how it works on executable without sanitizers.

![casr-tree](https://user-images.githubusercontent.com/38811376/179744632-5d0b204a-337e-4d13-8ff8-fdc6c723eff8.png)

Deduplication reduces 398 crashes to 9 crashes, that were put into 6 buckets, cool! Let's look at some crash report. For that I use `casr-cli` tool.

    $ casr-cli load_from_memory_tiff-afl++-out/casr/cl2/crash-17492804a7e9699fbbab8e2b92a691b56dde98e6.casrep

![casrep](https://user-images.githubusercontent.com/38811376/179754427-36572205-7d59-4c2c-9f03-7e909e1fec5e.png)

A segmentation fault occurred on _memcpy_ call. From `caesar` report I've learned that _src_tag_ value is equal to `NULL` that is the crash reason. It's look like a real bug, nice catch!

## Conclusion

In this article we learned how to use sydr-fuzz with AFLplusplus and apply well known features like: code coverage collection, security predicates check and crash triage. We found some interesting crashes on [FreeImage](https://sourceforge.net/projects/freeimage/) project.
To sum up, combining symbolic executors with different fuzzing engines are very promising to find novel bugs.
I hope this small guide was interesting and usefull for you:)

***

Andrey Fedotov