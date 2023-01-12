## Introduction

From this article you will learn how to use hybrid fuzzing tool **sydr-fuzz** for fuzzing Rust :crab: projects. Sydr-fuzz combines the power of [Sydr](https://arxiv.org/abs/2011.09269) - dynamic symbolic execution tool and [AFLplusplus](https://github.com/AFLplusplus/AFLplusplus). It also supports another fuzzing engine [libFuzzer](https://llvm.org/docs/LibFuzzer.html). In this guide we will focus on preparing targets for AFLplusplus, Sydr, code coverage, and libFuzzer. We will do hybrid fuzzing using Sydr & AFL++ and then we will collect code coverage. Also, we will use our crash triage tool [casr](https://github.com/ispras/casr), and apply **Sydr** to check [security predicates](https://arxiv.org/abs/2111.05770) for finding interesting bugs using symbolic execution techniques. And of course,  we will take into account the Rust :crab: projects specific while doing all that stuff!

## Preparing Fuzz Target

[Goblin](https://github.com/m4b/goblin) is a nice library for binary parsing various executable formats. Before I start, there is already prepared for building docker [container](https://github.com/ispras/oss-sydr-fuzz/tree/master/projects/goblin) with all fuzz environment: targets for AFL++, Sydr, libFuzzer and code coverage. Later, we will use it with some modifications.
 
We are lucky, goblin already supports fuzzing with libFuzzer! Fuzzing rust crates with libFuzzer is often done by using [cargo fuzz](https://github.com/rust-fuzz/cargo-fuzz). You could learn how to use cargo fuzz from [Rust Fuzz Book](https://rust-fuzz.github.io/book/cargo-fuzz.html). So, goblin has two fuzz targets: [parse](https://github.com/m4b/goblin/blob/master/fuzz/fuzz_targets/parse.rs) and [parse_elf](https://github.com/m4b/goblin/blob/master/fuzz/fuzz_targets/parse_elf.rs). Building fuzz targets for libFuzzer is easy with this command: `cargo fuzz build -O`. Now I want to give you my first advice. Build fuzz target with these flags: `RUSTFLAGS="-C panic=abort" cargo fuzz build -O`. Why is it useful? According to [this](https://doc.rust-lang.org/book/ch09-01-unrecoverable-errors-with-panic.html), with `panic=abort` we will not waste time on stack unwinding on each crash occurred and will produce more accurate and small stacktraces for later triaging with [casr](https://github.com/ispras/casr).

So far so good, but we want to use AFL++ as fuzzer for our needs. For this purpose [cargo afl](https://github.com/rust-fuzz/afl.rs) is suitable. You also could learn how to use cargo afl from [Rust Fuzz Book](https://rust-fuzz.github.io/book/afl.html). Now we need to create fuzz targets for AFL++ using fuzz targets for libFuzzer. It's easy. Here is the example of [parse](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/goblin/fuzz-afl/fuzz_targets/afl_parse.rs) target.

```rust
#[macro_use]
extern crate afl;

fn main() {
    fuzz!(|data: &[u8]| {
        let _ = goblin::Object::parse(data);
    });
}
```

Like for libFuzzer we build target with `-C panic=abort` using this command: `RUSTFLAGS="-C panic=abort" cargo afl build --release`.

Now we need to build a target for Sydr. It's also easy. The example [parse](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/goblin/sydr_parse.rs) target.

```rust
extern crate goblin;

use std::env;
use std::fs::File;
use std::io::Read;

fn main() -> std::io::Result<()> {
    let args: Vec<String> = env::args().collect();
    if args.len() >= 2 {
        let filename = &args[1];
        let mut f = File::open(filename).expect("no file found");
        let metadata = std::fs::metadata(filename).expect("unable to read metadata");
        let mut data = vec![0; metadata.len() as usize];
        f.read(&mut data).expect("buffer overflow");
        let _ = goblin::Object::parse(&data);
    }

    Ok(())
}
```
We just need to read input file as u8 vector and pass it to `parse` function. Build it using `RUSTFLAGS="-C panic=abort" cargo build --release`. Also, I have to mention that we build release, but we want `overflow-checks` to be enabled. It is very useful for symbolic execution, because these checks are conditional branches, that could be inverted by symbolic execution and as the result lead the target to an error state. Here is the example of [Cargo.toml](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/goblin/build-config/Cargo.toml), but you could do it via RUSTFLAGS.

```toml
[profile.release]
debug = true
panic = 'abort'
overflow-checks = true
```
And last but not least, binary for code coverage. For this purpose we use sydr target and build it with provided command: `RUSTFLAGS="-C instrument-coverage" cargo build`.

Good, we have learned how to prepare all needed binaries. Let's build the docker with fuzzing environment using these [instructions](https://github.com/ispras/oss-sydr-fuzz/tree/master/projects/goblin). But before we start building let's checkout some old commit in [Dockerfile](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/goblin/Dockerfile#L31) (for example `git checkout 59ec2f3c57c53aa828b6a4cb4730d1efe3e43a05`). Goblin is nice library where new crashes found by fuzzing are rapidly fixed. So, due to this change we would definitely find some crashes.

## Fuzzing

We are going to start hybrid fuzzing using sydr-fuzz with Sydr & AFL++. I've slightly modified the [parse-afl++.toml](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/goblin/parse.toml).

```toml
exit-on-time = 3600

[sydr]
target = "/sydr_parse @@"
jobs = 2

[aflplusplus]
target = "/afl_parse"
args = "-i /corpus"
jobs = 4

[cov]
target = "/cov_parse @@"
```
Let's have a brief look at this config file:

*exit-on-time* - is an optional parameter that takes time in seconds. If during this time (1 hour in our case) the coverage does not increase, fuzzing is automatically terminated.

I set two Sydr instances and four AFL++ instances. It's time to start fuzzing:

    # sydr-fuzz -c parse-afl++.toml run

After several minutes I noticed that AFL++ and Sydr by itself found some crashes. Let's wait till fuzzing ends.
![sydr-crashes-found](https://user-images.githubusercontent.com/38811376/211544741-8c22f0cf-be80-46a1-ad86-8f56fbf59324.png)

After 17 hours fuzzing has ended and we have found 2 timeouts and 559 crashes!
![goblin-fuzz-end](https://user-images.githubusercontent.com/38811376/211545228-7ccc52c0-d1f7-4ebd-af36-0cdc24751587.png)

I know you want to apply [casr](https://github.com/ispras/casr) as soon as possible to analyze crashes.
_"Now don't be hasty, Master Meriadoc." (c) Treebeard_.

Let's minimize the input corpus first:

    # sydr-fuzz -c parse-afl++.toml cmin

![goblin-cmin](https://user-images.githubusercontent.com/38811376/211545931-18b7ea56-ee2f-4e89-99a8-4969f588b2a9.png)

`afl-cmin` narrowed down 14994 files to 1982. It's nice result, let's collect code coverage and check security predicates before crash triage.

## Coverage

`sydr-fuzz` provides a convenient way to collect coverage also for rust targets. Let's try to do this.

    # sydr-fuzz -c parse.toml cov-export -- -format=lcov > parse.lcov
    # genhtml --ignore-errors source -o parse_html parse.lcov

Here is some output that we've got.
![sydr-fuzz-cov](https://user-images.githubusercontent.com/38811376/211549244-7fff1542-1996-456a-b152-61cac1f65fc3.png)

    # export PATH=/root/.rustup/toolchains/nightly-x86_64-unknown-linux-gnu/lib/rustlib/x86_64-unknown-linux-gnu/bin/:$PATH

This is already done in [Dockerfile](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/goblin/Dockerfile#L58). We need this change because sydr-fuzz needs to use the same llvm toolchain that has been applied for building coverage binary.  As the result, we have collected code coverage that could be analyzed.
![lcov-report](https://user-images.githubusercontent.com/38811376/211552333-98188708-262a-4ef4-adb9-0e9ac966ea32.png)

## Security Predicates

The idea behind security predicates is shortly described in xlnt [guide](https://github.com/ispras/oss-sydr-fuzz/wiki/Fuzzing-xlnt-project-with-sydr-fuzz-for-fun-and-profit). Let's check security predicates. Well, resulting corpus is still not small. I use my PC for fuzzing this example. It has 6 cores and 32GB RAM. So I'll check security predicates on subset of inputs (for example 256 inputs) using 4 Sydr jobs.
Here I've to say that we need to build Sydr's target with `-C panic=abort`, because we don't have UBSAN&ASAN. We have `overflow-checks = true`. Without `-C panic=abort` the target will silently exit and we won't know about overflow or any other panic.

To check security predicates, I use this command:

    # sydr-fuzz  -c parse-afl++.toml security -j 4 --runs 256

After some time Sydr has found something. Let's wait till security predicates check is finished.
![security-crash](https://user-images.githubusercontent.com/38811376/211556574-190ffe6f-da75-4cdc-b305-ba7ff7c3e960.png)
Security predicates check is finished. We have found one more crash. Now we have 560 crashes to analyze.
![security-end](https://user-images.githubusercontent.com/38811376/211597408-82ed64f1-b112-4866-9998-c595a29c9d68.png)

## Crash Triage

At last, it's time for crash triage! For crash triage I use [casr](https://github.com/ispras/casr) via `sydr-fuzz casr` subcommand:

    # sydr-fuzz  -c parse-afl++.toml casr

You can learn more about `casr` from it's [repository](https://github.com/ispras/casr) or from my other fuzzing [tutorial](https://github.com/ispras/oss-sydr-fuzz/wiki/Fuzzzing-FreeImage-project-with-Sydr-and-AFLplusplus#crash-triage).

Let's look at casr output:
![casr-results](https://user-images.githubusercontent.com/38811376/211601898-64921e3b-3131-4e8c-ada8-8eaa3dca574e.png)

After deduplication we have **11** crashes splitted into **4** clusters. We also can see, that in `cl3` there are 5 crashes with the same crash line. From a brief look, all crashes were fixed already except one from `cl4`. Let's look at its casr report.

![casrep](https://user-images.githubusercontent.com/38811376/211604686-ca580f39-8055-45f8-9634-cf32e7990e20.png)

So what do we have here? There is an integer overflow. Honestly, I don't know does it affect something or not. It looks safe for now. Maybe we need to open an issue for it.

The attentive reader will ask me: "What about two timeouts?". I've checked them. Target works slow on them, about a minute each, but no infinite loops were spotted! I think we need some automation for this, hmm?

## Conclusion

In this article I tried to shed some light on interesting aspects of fuzzing Rust :crab: projects. I've showed how to use hybrid fuzzing with sydr-fuzz, minimize corpus, collect code coverage, check security predicates, and triage crashes. Though, Sydr and sydr-fuzz are commercial products, and if you don't have access to them, you could try to do some parts without them.

1. **Preparing fuzz targets** is in the same way for AFL++ without sydr-fuzz, and also for other symbolic executors, such as [Fuzzolic](https://github.com/season-lab/fuzzolic). Also you could build and use provided docker [container](https://github.com/ispras/oss-sydr-fuzz/tree/master/projects/goblin) for fuzzing.
2. Starting **hybrid fuzzing** is different. You need to start some AFL++ instances manually or using some scripts. A lot of useful information about it you could get from AFL++ [docs](https://github.com/AFLplusplus/AFLplusplus/blob/stable/docs/fuzzing_in_depth.md#c-using-multiple-cores) (also about how to run AFL++ with Fuzzolic). For corpus minimization you could do the following: copy inputs from all nodes into one folder and run `afl-cmin`. 
3. To collect **coverage** you need to run coverage binary on minimized corpus, merge `.profraw` files and export the result as `lcov` (maybe write some script for that). Then use `genhtml` to create html report.
4. Checking **security predicates** is a Sydr feature ([paper](https://arxiv.org/abs/2111.05770)). Though there are some similar academic papers in the wild.
5. [casr](https://github.com/ispras/casr) is open-sourced and has integration with AFL++! You could easily use it:

    `casr-afl -i /path/to/afl/out/dir -o /path/to/casr/out/dir`

***

Andrey Fedotov