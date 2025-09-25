## Introduction

This article discusses a methodology for directed fuzzing of Rust code using the [Sydr-Fuzz](https://arxiv.org/abs/2211.11595) interface, which is built on top of the [LibAFL-DiFuzz](https://arxiv.org/abs/2412.19143) fuzzer. Sydr-Fuzz provides a convenient way to run hybrid fuzzing by combining dynamic symbolic execution based on [Sydr](https://arxiv.org/abs/2011.09269) tool with modern fuzzers. In addition, Sydr-Fuzz supports corpus minimization, coverage collection in human-readable formats, bug detection via [security predicates](https://arxiv.org/abs/2111.05770), and crash analysis using [Casr](https://github.com/ispras/casr).

The next step in the development of Sydr-Fuzz was the addition of support for directed fuzzing using [LibAFL-DiFuzz](https://arxiv.org/abs/2412.19143). This approach allows the analysis to focus on selected code locations, making it especially useful for in-depth exploration of individual components. [LibAFL-DiFuzz](https://arxiv.org/abs/2412.19143), built on the modular architecture of [LibAFL](https://dl.acm.org/doi/pdf/10.1145/3548606.3560602), makes it possible to specify one or more target points that define the direction of the analysis. A static analysis step is required, during which special metrics used in the fuzzing process are calculated. During analysis, LibAFL-DiFuzz tracks the program’s execution state and manages the energy distribution of inputs, increasing the probability of reaching the target points.

To demonstrate the capabilities of hybrid directed fuzzing with LibAFL-DiFuzz via Sydr-Fuzz, we will use the [image](https://github.com/golang/image) library, written in Go.


## Preparing the fuzzing target

To prepare a fuzzing target, it is necessary to define the target points that need to be reached and analyzed, as well as to create one or more wrappers that allow reaching these points via fuzzing. For the _image_ project, as many as 5 wrappers were written, so we will consider only one: _FuzzWebp_, described in the [wrapper file](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/image-go/fuzz.go).

Next, you'll need to prepare a special build file for the target — [Makefile.toml](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/image-go/directed_target/Makefile.toml). You can generate Makefile.toml from a template using the _gen_target.py_ script by specifying argument values specific to the fuzzing target. To see the required arguments, you can run the following command:

```bash
$ python3 gen_target.py -h
```

In the generated file, build targets are defined for Sydr symbolic execution (_debug_) (it is also used for crash analysis), for LibAFL-DiFuzz fuzzing (_target_), as well as additional build targets for coverage analysis (_coverage_). A detailed description of the `Makefile.toml` file will be provided in the section **"Building for LibAFL-DiFuzz"**.

For now, let’s look at target points and the build process for the fuzzing target.

Target points are specified in the _config.toml_ file in the following format:

```toml
[[target]]
file = "/image/webp/decode.go"
line = 73

[[target]]
file = "/image/webp/decode.go"
line = 175

[[target]]
file = "/image/webp/decode.go"
line = 210
```

For convenience, we build the fuzzing target inside a Docker image, which contains needed environment and compiles the fuzzing targets.
Let’s take a look at the [Dockerfile_libafl](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/image-go/Dockerfile_libafl) file:

```Dockerfile
ARG BASE_IMAGE="sydr/ubuntu22.04-sydr-fuzz"
FROM $BASE_IMAGE

ARG SYDR_ARCHIVE="./sydr.zip"

WORKDIR /

RUN git clone https://github.com/golang/image.git
RUN git clone --depth=1 https://github.com/dvyukov/go-fuzz-corpus.git

WORKDIR /image

RUN git checkout c574db581976698ac047466629eeeb7b17bb49dd

RUN go get github.com/dvyukov/go-fuzz/go-fuzz-dep

COPY fuzz.go ./

# Move target and additional libs to main project.
RUN cp -r /root/.go/src/image/png . && \
    cp -r /root/.go/src/image/jpeg . && \
    cp -r /root/.go/src/image/gif . && \
    cp -r /root/.go/src/internal/byteorder . && \
    cp -r /root/.go/src/image/internal/imageutil .

RUN mkdir cmd/webp && \
    mkdir cmd/tiff && \
    mkdir cmd/png && \
    mkdir cmd/jpeg && \
    mkdir cmd/gif

COPY sydr_webp.go cmd/webp/main.go
COPY sydr_tiff.go cmd/tiff/main.go
COPY sydr_png.go cmd/png/main.go
COPY sydr_jpeg.go cmd/jpeg/main.go
COPY sydr_gif.go cmd/gif/main.go

# Copy LibAFL-DiFuzz target template.
COPY directed_target /directed_target

WORKDIR /directed_target

# Build image for LibAFL-DiFuzz.
ADD ${SYDR_ARCHIVE} ./
RUN unzip -o ${SYDR_ARCHIVE} && rm ${SYDR_ARCHIVE}
RUN OUT_DIR=/ cargo make all

WORKDIR /
```

First, the golang/image project is cloned from GitHub, and then a specific version is checkout for analysis. Next, the necessary files are copied into the Docker image. We need to pay attention to the fact that a special archive, _${SYDR_ARCHIVE}_, is required. This archive contains the binary files and libraries needed for LibAFL-DiFuzz to work. By default, its path is set to _./sydr.zip_, but you can specify a different path at build time. The command `OUT_DIR=/ cargo make all` builds the _difuzz_, _target_, _debug_ and _coverage_ targets from _Makefile.toml_. Let’s build the image using the command:

```bash
$ sudo docker build --build-arg SYDR_ARCHIVE="difuzz.zip" -t oss-sydr-fuzz-libafl-image-go -f ./Dockerfile_libafl .
```


### Building for LibAFL-DiFuzz

Let’s look at the contents of the file [Makefile.toml](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/image-go/directed_target/Makefile.toml). This file defines the build targets and their dependencies, and for each target, you can specify a script that performs a particular action. In our case, the first step is to run a static analysis of the program:

```toml
[tasks.difuzz_unix]
script_runner = "@shell"
script = '''
# Fix additional packages import paths.
cd ${EXAMPLE_DIR}
sed -i 's|"internal/byteorder"|"golang.org/x/image/byteorder"|' gif/writer.go
sed -i 's|"image/internal/imageutil"|"golang.org/x/image/imageutil"|' jpeg/reader.go

cd ${OUT_DIR_ABS}
${DIFUZZ_DIR_ABS}/difuzz-go -r webp.main -c ${PROJECT_DIR}/config_webp.toml -p ${EXAMPLE_DIR}/cmd/webp/main.go -e ${OUT_DIR_ABS}/ets_webp.toml ${DIFUZZ_ARGS}
${DIFUZZ_DIR_ABS}/difuzz-go -r tiff.main -c ${PROJECT_DIR}/config_tiff.toml -p ${EXAMPLE_DIR}/cmd/tiff/main.go -e ${OUT_DIR_ABS}/ets_tiff.toml ${DIFUZZ_ARGS}
${DIFUZZ_DIR_ABS}/difuzz-go -r png.main  -c ${PROJECT_DIR}/config_png.toml  -p ${EXAMPLE_DIR}/cmd/png/main.go  -e ${OUT_DIR_ABS}/ets_png.toml  ${DIFUZZ_ARGS}
${DIFUZZ_DIR_ABS}/difuzz-go -r jpeg.main -c ${PROJECT_DIR}/config_jpeg.toml -p ${EXAMPLE_DIR}/cmd/jpeg/main.go -e ${OUT_DIR_ABS}/ets_jpeg.toml ${DIFUZZ_ARGS}
${DIFUZZ_DIR_ABS}/difuzz-go -r gif.main  -c ${PROJECT_DIR}/config_gif.toml  -p ${EXAMPLE_DIR}/cmd/gif/main.go  -e ${OUT_DIR_ABS}/ets_gif.toml  ${DIFUZZ_ARGS}
'''
```

Initially, we correct the import paths in some files for proper compilation. There is no need to build a binary file for the analysis stage; it is sufficient for the _DiFuzz-Go_ tool to perform static analysis by providing the path to the file with the fuzzing _main_ function as the _-p- argument.

Let's run _difuzz_ task and then we'll see the following DiFuzz-Go tool log:

IMG HERE

As a result of the analysis, the output will include the file _ets_webp.toml_ and other _ets_*.toml_ files, as well as call graphs and CFGs of the program's target functions along with their dominator trees in _.DOT_ format. The _ets_*.toml_ files are used for project instrumentation.

Now we perform the build of the fuzzing target with the instrumentation required for the _LibAFL-DiFuzz_ fuzzer:

```toml
[tasks.target_unix]
script_runner = "@shell"
script = '''
${GOINSTR_DIFUZZ} -a insert -i ${EXAMPLE_DIR} -o / -e ${OUT_DIR_ABS}/ets_webp.toml -l info -j 8
${GOINSTR_SANCOV} -a insert -i ${EXAMPLE_DIR} -o / -l info -j 8
cd ${EXAMPLE_DIR_INSTR}/cmd/webp
CGO_LDFLAGS="-L${LIBFORKSERVER_DIR_ABS}" go build -o ${OUT_DIR_ABS}/difuzz_target_image_webp
${GOINSTR_DIFUZZ} -a remove -i ${EXAMPLE_DIR} -o / -e ${OUT_DIR_ABS}/ets_webp.toml -keep-ets -l info

...
'''
dependencies = ["difuzz"]
```

Here we instrument the entire project source code using two instrumentors: _goinstr_difuzz_ and _goinstr_sancov_. For _goinstr_difuzz_, the input requires the path to the project root (containing the _go.mod_ file) via _-i_, the option _-a insert_, the output directory where the entire instrumented project will be copied (the project directory name will have `-instr` appended), _-e_ - the path to _ets.toml_, and finally, the log mode _-l info_ and _-jN_ - the number of parallel threads. The instrumentor inserts calls to `difuzz.InstrumentHook(BBID)` into the project source code at the necessary locations. The _goinstr_sancov_ instrumentor is given similar options, except for _-e_ option. It is important to note that if you run _goinstr_sancov_ first and then _goinstr_difuzz_, the `sancov` instrumentation will not be set! Now we can proceed to build the target! We navigate to the directory with the file containing the _main_ function (but this is not mandatory, you can pass the path to _main.go_ directly to `go build`), and then execute the command `CGO_LDFLAGS="-L${LIBFORKSERVER_DIR_ABS}" go build -o ${OUT_DIR_ABS}/difuzz_target_image_webp`, passing the `-L` flag with the path to the `liblibforkserver.a` library in the _CGO_LDFLAGS_ environment variable.

By setting the _-l debug_ option in the instrumentors, we instrument our fuzzing target. We will see the following output, indicating that the instrumentation has been performed, as shown for one of the functions.

IMG HERE

Tasks for _debug_ and _coverage_ are much easier to make, they can be inspected in _Makefile.toml_ file.

## Fuzzing

To run hybrid directed fuzzing via Sydr-Fuzz for two wrappers, you need to create two configuration files: _parse-libafl.toml_ and _parse_elf-libafl.toml_. The files should include:
* the _exit-on-time_ parameter, which sets the time after which fuzzing stops if no new coverage is found (optional),
* a [sydr] table specifying Sydr arguments (_args_, _jobs_) and the command line to launch the target program (_target_),
* a [difuzz] table specifying the path to the LibAFL-DiFuzz fuzzer (_path_), its arguments (_args_), the command line to launch the target program (_target_), and the path to the binary built for Casr analysis (if crash analysis is needed) (_casr_bin_),
* and a [cov] table specifying the command line (_target_ field) to launch the target program for coverage collection (optional).

For example, for _webp_, the configuration file will look like this:

```toml
exit-on-time = 7200

[sydr]
target = "/sydr_image_webp @@"
args = "-s 90 --wait-jobs -j2"
jobs = 2

[difuzz]
path = "/directed_target/sydr/difuzz/libafl_difuzz"
target = "/difuzz_target_image_webp @@"
args = "-j4 --sync-limit 200 --sync-jobs 2 -l64 -i /go-fuzz-corpus/webp/corpus -e /ets_webp.toml"
casr_bin = "/sydr_image_webp"

[cov]
target = "/coverage_image_webp @@"
source = "/image"
```

...