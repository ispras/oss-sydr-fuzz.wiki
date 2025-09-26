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

<img width="854" height="163" alt="difuzz" src="https://github.com/user-attachments/assets/45e4e45d-90cc-456a-8d70-d27ecf5b7980" />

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

<img width="653" height="541" alt="goinstr" src="https://github.com/user-attachments/assets/e0711a3b-ad07-4e2a-b301-689bbad668ae" />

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
args = "-j4 --sync-limit 200 --sync-jobs 2 --panic-analysis go -l64 -i /go-fuzz-corpus/webp/corpus -e /ets_webp.toml"
casr_bin = "/sydr_image_webp"

[cov]
target = "/coverage_image_webp @@"
source = "/image"
```

In this config, it is important to pay attention to the fuzzer option `--panic-analysis go`. This option enables the handling of `panic()` errors in Go, meaning that when this option is enabled, inputs that cause a panic will be treated as crashes.

Now we can run hybrid fuzzing with Sydr-Fuzz, specifying _webp-libafl.toml_ config file:

```bash
$ sydr-fuzz -c webp-libafl.toml run
```

Fuzzing has started, the LibAFL-DiFuzz processes are running and beginning to send statistics on their current status:

<img width="1344" height="666" alt="start" src="https://github.com/user-attachments/assets/7bff7016-3f61-49cf-a15f-f1caf44257d8" />

Almost immediately, information begins to appear about the reached target points specified in the config.toml file:

<img width="1308" height="360" alt="found" src="https://github.com/user-attachments/assets/0d16360a-bfde-40ec-aebc-1d985ae48699" />

The information about reaching a target point indicates the time it was achieved. If a target point is reached multiple times, it means the fuzzer was able to generate several inputs that hit that target.

Sometimes the logs contain the following entries:

<img width="1340" height="181" alt="reload" src="https://github.com/user-attachments/assets/9a8fad17-77fe-45f9-b3b3-40ef341d7eef" />

These entries indicate whether LibAFL-DiFuzz was able (or unable) to import N new files generated by Sydr into its corpus.

Finally, at the end of the analysis, information is displayed about the minimum time to reach the target, as well as data on error-finding time and crash sorting:

<img width="1334" height="252" alt="final" src="https://github.com/user-attachments/assets/cb293e57-6204-4648-925e-71997245be34" />


## Results analysis

The result of directed fuzzing is a set of **objective-inputs**. Each such input is characterized by causing at least one of the following states in the target program:
* a **crash**,
* reaching a specified **target** in the code,
* a **timeout**.

Post-processing of the results involves two stages:
1. **Minimization:** For a group of inputs that produce the same outcome (e.g., reaching the same target), only the first generated file is kept. This allows accurate measurement of the TTE (Time To Exposure) metric using a representative sample. Minimization can be disabled via the configuration option `xmin = false`, which is useful for keeping the full dataset.
2. **Clustering:** The inputs remaining after minimization are grouped (clustered) by the target points they reached. For each target, a separate directory is created, named according to its location in the code. If an input triggers multiple targets, it appears in all corresponding clusters. Structurally, the output directory with clusters looks like this:

<img width="605" height="315" alt="tree" src="https://github.com/user-attachments/assets/747010fd-a850-4e59-a5a2-5409a5cc5156" />

As a result of the hybrid directed fuzzing, all target points were reached. Directories were created in the format _difuzz/crashes_TARGET_NAME:TARGET_LINE_, where input files that hit these points were copied. In this case, 4 `target` inputs and 1 `timeout` input are left after minimization.


## Coverage collection

In directed fuzzing, coverage is collected not only for the final corpus but also for all objective files remaining after minimization. This allows you to see the code coverage for the target points (and crashes) as well.

Coverage collection via Sydr-Fuzz is launched using the command:

```bash
$ sydr-fuzz -c webp-libafl.toml cov-html
```

The resulting log shows the progress:

<img width="1335" height="146" alt="cov" src="https://github.com/user-attachments/assets/b189c9dc-89f1-42b4-88c8-209b3497abd0" />

In the HTML report, you can confirm that a target point, for example ??, was reached:

<img width="949" height="447" alt="reached" src="https://github.com/user-attachments/assets/15ae4fc0-5d88-4b31-b03b-7e54da94ddfb" />


## Crash reports analysis

Crash analysis of inputs generated during fuzzing can be performed using the **Casr** tool. To do this, run the following command:

```bash
$ sydr-fuzz -c webp-libafl.toml casr
```

At this stage, only objective inputs that cause crashes are analyzed. Casr produces a separate cluster hierarchy in the directory `webp-libafl-out/casr`. Running the analysis makes sense once there are not only inputs that reach target points, but also crash-inputs (these start with `crash_*` after fuzzing). Running the analysis on goblin produces the following output:

IMG HERE

In this case, ?? clusters were created, with a total of ?? crashes of type ??.


## Conclusion

This article presented an approach to hybrid directed fuzzing of Go code, combining the LibAFL-DiFuzz fuzzer and the Sydr symbolic executor via the Sydr-Fuzz tool. The workflow for preparing the target program was demonstrated using the _image_ project. It showed that Sydr-Fuzz can automate key stages of the process: directed fuzzing, minimization and clustering of results, coverage collection, and crash analysis using the Casr utility.