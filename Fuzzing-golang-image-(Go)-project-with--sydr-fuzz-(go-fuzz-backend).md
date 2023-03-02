## Introduction

In this article we will try to apply hybrid fuzzing tool **sydr-fuzz** for fuzzing Go projects. Sydr-fuzz combines the power of [Sydr](https://arxiv.org/abs/2011.09269) - dynamic symbolic execution tool and [AFLplusplus](https://github.com/AFLplusplus/AFLplusplus). It also supports another fuzzing engine [libFuzzer](https://llvm.org/docs/LibFuzzer.html), which we will use. We are lucky, [go-fuzz](https://github.com/dvyukov/go-fuzz) has libFuzzer support, so we could try to use it as libFuzzer engine in sydr-fuzz. In this guide we will focus on preparing targets for go-fuzz(libFuzzer), Sydr, and code coverage. We will do hybrid fuzzing using Sydr & go-fuzz and then we will collect code coverage. Also, we will use our crash triage tool [casr](https://github.com/ispras/casr), and apply **Sydr** to check [security predicates](https://arxiv.org/abs/2111.05770) for finding interesting bugs using symbolic execution techniques. And of course, I'll focus on some interesting cases that I met during my experience in fuzzing Go projects.

## Preparing Fuzz Target

Image decoders such as [golang/image](https://github.com/golang/image) is a nice target to apply fuzzing. Before I start, there is already prepared for building docker [container](https://github.com/ispras/oss-sydr-fuzz/tree/master/projects/image-go) with all fuzz environment: targets for go-fuzz, Sydr, and code coverage.

[go-fuzz](https://github.com/dvyukov/go-fuzz) has detailed instruction how to build fuzz targets and start fuzzing. Also there is a nice [go-fuzz-corpus](https://github.com/dvyukov/go-fuzz-corpus) repository where you can find fuzz targets and initial corpus. In this repository there are fuzz targets for golang/image project (png, webp, tiff, jpeg, etc.). According to go-fuzz project manual we could just build fuzz target from go-fuzz-corpus repository, but let's just borrow fuzz targets and pretend that we write them from scratch.

Okay, let's write fuzz target for **webp** decoder. First, I clone `golang/image` repository and create `fuzz.go` file there with the following contents:

```go
package image

import (
	"bytes"
	"golang.org/x/image/webp"
)

func FuzzWebp(data []byte) int {
    cfg, err := webp.DecodeConfig(bytes.NewReader(data))
    if err != nil {
       return 0
    }
    if cfg.Width*cfg.Height > 4000000 {
       return 0
    }
    if _, err := webp.Decode(bytes.NewReader(data)); err != nil {
       return 0
    }
    return 1
}
```
I slightly modified the fuzz target using image-rs webp [target](https://github.com/image-rs/image/blob/master/fuzz-afl/fuzzers/fuzz_webp.rs):

```go
if cfg.Width*cfg.Height > 4000000 { // originally 1e6
```
To build fuzz target we can use just use `go-fuzz-build` with `-libfuzzer` option:

```bash
go-fuzz-build -libfuzzer -func=FuzzWebp -o webp.a
clang -fsanitize=fuzzer webp.a -o fuzz_webp
```
 Great, now we have fuzz target for Go project that looks and works like `libFuzzer` fuzz target. Let's build a target for DSE tool (Sydr).
For this purpose we will create a binary that reads input file and calls `FuzzWebp` function. Let's create a file `cmd/sydr_webp/main.go` with the following contents:

```go
package main

import (
    "os"
    "golang.org/x/image"
)

func main() {
    data, _ := os.ReadFile(os.Args[1])
    image.FuzzWebp(data)
}
```

 To build target for Sydr (dse tool) we need to do the following:

```bash
cd cmd/sydr_webp && go build
```
Nice, we've got `sydr_webp` binary for Sydr. It remains for us to build the binary for collecting coverage. It's took a lot of time for me to investigate how to do it. We don't have nice options such as: `"-C instrument-coverage"` for Rust, or `"-fprofile-instr-generate -fcoverage-mapping"` for C/C++. In [OSS-Fuzz](https://github.com/google/oss-fuzz) is done a lot work for that, but I can't use their work outside OSS-Fuzz environment. I found some nice hack suitable for me and hybrid fuzzing approach that I use. Let's talk about it later at *Coverage* section.