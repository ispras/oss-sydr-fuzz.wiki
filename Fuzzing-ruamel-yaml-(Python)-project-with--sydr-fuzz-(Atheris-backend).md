## Introduction

In this article I'll share my experience in fuzzing Python projects. For this purpose I use our sydr-fuzz with [Atheris](https://github.com/google/atheris) backend. Sydr-fuzz was originally designed as a hybrid fuzzer that combines [Sydr](https://arxiv.org/abs/2011.09269) (DSE tool) and top world fuzzers like [AFLplusplus](https://github.com/AFLplusplus/AFLplusplus) and [libFuzzer](https://llvm.org/docs/LibFuzzer.html). Also sydr-fuzz supports some useful features like crash triage by [casr](https://github.com/ispras/casr), ability to check [security predicates](https://arxiv.org/abs/2111.05770) and some convenient subcommands for corpus minimization and code coverage collection. Atheris is a coverage-guided Python fuzzing engine. It supports fuzzing of Python code, but also native extensions written for CPython. Atheris is based off of libFuzzer. Atheris looks and works like libFuzzer, so we decided to support it in sydr-fuzz, why not? Though we don't have symbolic execution for Python code but we still could do fuzzing, crash triage, corpus minimization and coverage collection using sydr-fuzz interface.

## Preparing Fuzz Target

[Atheris](https://github.com/google/atheris) github page has a nice instruction about how to install and use it. We will fuzz [yaml project](https://github.com/google/atheris/tree/master/example_fuzzers/yaml_fuzzer) from it's examples. There is a [docker container](https://github.com/ispras/oss-sydr-fuzz/tree/master/projects/ruamel-yaml) already prepared for building with all needed fuzzing environment. I'll for my fuzzing experiments, but for now let's look more precisely at fuzz target and and build script.

```python
import atheris

with atheris.instrument_imports():
  from ruamel import yaml as ruamel_yaml
  import sys
  import warnings

# Suppress all warnings.
warnings.simplefilter("ignore")

ryaml = ruamel_yaml.YAML(typ="safe", pure=True)
ryaml.allow_duplicate_keys = True


@atheris.instrument_func
def TestOneInput(input_bytes):
  fdp = atheris.FuzzedDataProvider(input_bytes)
  data = fdp.ConsumeUnicode(sys.maxsize)

  try:
    iterator = ryaml.load_all(data)
    for _ in iterator:
      pass
  except ruamel_yaml.error.YAMLError:
    return

  except Exception:
    input_type = str(type(data))
    codepoints = [hex(ord(x)) for x in data]
    sys.stderr.write(
        "Input was {input_type}: {data}\nCodepoints: {codepoints}".format(
            input_type=input_type, data=data, codepoints=codepoints))
    raise


def main():
  atheris.Setup(sys.argv, TestOneInput)
  atheris.Fuzz()


if __name__ == "__main__":
  main()
```
First, we define which modules we want to instrument. There is also an ability to instrument everything: `atheris.instrument_all()`. It might be useful when you project has many dependencies. Then we need to implement `def TestOneInput(input_bytes):`, this is similar `int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size)` for C/C++. It is important to catch exceptions that are thrown by target function. But you need to catch only those exceptions, that are specified by developers or function throws them directly. For example, [IndexError](https://docs.python.org/3/library/exceptions.html#IndexError)  doesn't need to be catched if it is not specified in documentation. Atheris catches it as a crash. At last, we need to write some code to start fuzzing process:

```python
atheris.Setup(sys.argv, TestOneInput)
atheris.Fuzz()
```
As for build, we could just use `pip install .` from project directory and install instrumented project in our fuzzing environment. Ok, let's build [docker container](https://github.com/ispras/oss-sydr-fuzz/tree/master/projects/ruamel-yaml) and start fuzzing!

## Fuzzing
Before we begin, let's look at [yaml_fuzzer.toml](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/ruamel-yaml/yaml_fuzzer.toml):

```toml

exit-on-time = 3600

[atheris]
path = "/yaml_fuzzer.py"
args = "/corpus -dict=yaml.dict -jobs=1000 -workers=4"
```
It's pretty simple.

**exit-on-time** - is an optional parameter that takes time in seconds. If during this time (1 hour in our case) the coverage does not increase, fuzzing is automatically terminated.

I'll use 4 workers for fuzzing till 1000 crashes is found or exit-on-time is triggered. Let's start fuzzing with this command:

    # sydr-fuzz -c yaml_fuzzer.toml run

