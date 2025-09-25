## Введение

В этой статье рассматривается методика направленного фаззинга Rust-кода с использованием интерфейса [Sydr-Fuzz](https://arxiv.org/abs/2211.11595), построенного на базе фаззера [LibAFL-DiFuzz](https://arxiv.org/abs/2412.19143). Инструмент Sydr-Fuzz обеспечивает удобный способ запуска гибридного фаззинга, комбинируя динамическое символьное выполнение на основе инструмента [Sydr](https://arxiv.org/abs/2011.09269) с современными фаззерами. Кроме того, Sydr-Fuzz поддерживает минимизацию корпуса, сбор покрытия в удобно читаемых форматах, обнаружение ошибок через проверку [предикатов безопасности](https://arxiv.org/abs/2111.05770) и анализ сбоев с помощью [Casr](https://github.com/ispras/casr).

Следующим шагом в развитии Sydr-Fuzz стала поддержка направленного фаззинга с использованием инструмента [LibAFL-DiFuzz](https://arxiv.org/abs/2412.19143). Этот подход позволяет сосредоточить анализ на выбранных точках кода, что делает его особенно полезным для детального исследования отдельных компонентов. [LibAFL-DiFuzz](https://arxiv.org/abs/2412.19143), построеный на модульной архитектуре [LibAFL](https://dl.acm.org/doi/pdf/10.1145/3548606.3560602), предоставляет возможность указывать одну или несколько целевых точек, определяющих направление анализа. Для корректной работы требуется этап статической предобработки программы, на котором строятся специальные метрики, используемые в процессе фаззинга. В ходе анализа LibAFL-DiFuzz отслеживает текущее состояние выполнения программы и управляет распределением энергии входов, увеличивая шансы достижения целевых точек.

Для демонстрации возможностей гибридного направленного фаззинга LibAFL-DiFuzz в рамках инструмента Sydr-Fuzz будем использовать библиотеку [goblin](https://github.com/m4b/goblin), написанную на языке Rust.

## Подготовка фаззинг-цели

Для подготовки фаззинг цели необходимо подготовить целевые точки, которые требуется достичь и проанализировать, а также одна или несколько оберток, позволяющих достичь этих точек с помощью фаззинга. Для демонстрации возьмем функции _goblin::Object::parse_ и _goblin::elf::Elf::parse_ и обёртки, одну используемую в [этом гайде](https://github.com/ispras/oss-sydr-fuzz/wiki/Fuzzing-goblin-(Rust:crab:!)-project-with-Sydr-and-AFLplusplus-(rus)) и для [elf::Elf::parse](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/goblin/sydr_parse_elf.rs).

Далее необходимо подготовить специальный файл сборки цели [Makefile.toml](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/goblin/directed_target/Makefile.toml). Makefile.toml можно сгенерировать по шаблону при помощи скрипта _gen_target.py_, указав значения аргументов, специфичных для фаззинг цели. Чтобы посмотреть необходимые аргументы, можно выполнить следующую команду:

```bash
$ python3 gen_target.py -h
```

В полученном файле определены цели сборки для символьного исполнения Sydr (_debug_), для фаззинга LibAFL-DiFuzz (_target_), а также дополнительные цели сборки для анализа покрытия (_coverage_) и анализа аварийных завершений (_casr_). Конкретное описание файла Makefile.toml будет в секции **"Сборка для LibAFL-DiFuzz"**. А сейчас про целевые точки и сборку фаззинг цели.

Целевые точки указываются в файле _config.toml_ в следующем формате:

```toml
[[target]]
file = "/goblin/src/archive/mod.rs"
line = 130

[[target]]
file = "/goblin/src/archive/mod.rs"
line = 164

[[target]]
file = "/goblin/src/archive/mod.rs"
line = 342

[[target]]
file = "/goblin/src/pe/debug.rs"
line = 172
```

Фаззинг цель для удобства мы собираем в Docker-образ, в котором будет установлено необходимое окружение и будут собраны фаззинг цели. Рассмотрим файл [Dockerfile_libafl](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/goblin/Dockerfile_libafl):

```Dockerfile
ARG BASE_IMAGE="sydr/ubuntu22.04-sydr-fuzz"
FROM $BASE_IMAGE

ARG SYDR_ARCHIVE="./sydr.zip"

WORKDIR /

# Only for goblin.
RUN rustup override set nightly-2025-05-01

# Clone target from GitHub.
RUN git clone https://github.com/m4b/goblin.git

WORKDIR /goblin

# Checkout specified commit. It could be updated later.
RUN git checkout 59ec2f3c57c53aa828b6a4cb4730d1efe3e43a05

COPY build-config/Cargo.toml fuzz/

COPY sydr_*.rs fuzz/fuzz_targets/

# Copy LibAFL-DiFuzz target template.
COPY directed_target /directed_target

WORKDIR /directed_target

# Build goblin for LibAFL-DiFuzz.
ADD ${SYDR_ARCHIVE} ./
RUN unzip -o ${SYDR_ARCHIVE} && rm ${SYDR_ARCHIVE}
RUN OUT_DIR=/ cargo make all

WORKDIR /

# Create corpus.
RUN git clone https://github.com/JonathanSalwan/binary-samples /corpus && \
rm -rf /corpus/anti-disassembler && rm /corpus/MIT_LICENSE && rm /corpus/README.md

# Set SYDR_LLVM_COV env.
ENV SYDR_LLVM_COV=/usr/bin/llvm-cov-20
```

Сначала клонируется проект Goblin с GitHub, затем фиксируем определенную версию для анализа. Затем копируем в Docker необходимые файлы. Далее обратим внимание, что необходим специальный архив _${SYDR_ARCHIVE}_. Это архив, содержащий бинарные файлы и библиотеки, необходимые для работы LibAFL-DiFuzz, путь до него установлен по умолчанию как _./sydr.zip_, но путь до него можно указать во время сборки докера. Команда `OUT_DIR=/ cargo make all` выполняет сборку целей _difuzz_, _target_, _debug_, _coverage_ и _casr_ из _Makefile.toml_. Теперь соберём образ при помощи команды:

```bash
$ sudo docker build --build-arg SYDR_ARCHIVE="difuzz.zip" -t oss-sydr-fuzz-libafl-goblin -f ./Dockerfile_libafl .
```


### Сборка для LibAFL-DiFuzz

Рассмотрим содержимое файла [Makefile.toml](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/goblin/directed_target/Makefile.toml). В нем задаются цели сборки, а также зависимости между ними, а для каждой цели можно задать скрипт, выполняющий ту или иную семантику. В нашем случае первым делом выполняется статический анализ программы:

```toml
[tasks.difuzz_unix]
script_runner = "@shell"
script = '''
python3 ${DIFUZZ_DIR_ABS}/insert_forkserver.py -a insert -l rust -f ${EXAMPLE_DIR}/fuzz_targets/sydr_parse.rs
python3 ${DIFUZZ_DIR_ABS}/insert_forkserver.py -a insert -l rust -f ${EXAMPLE_DIR}/fuzz_targets/sydr_parse_elf.rs
python3 ${DIFUZZ_DIR_ABS}/insert_forkserver.py -a comment -l rust -f ${EXAMPLE_DIR}/fuzz_targets/sydr_parse.rs
python3 ${DIFUZZ_DIR_ABS}/insert_forkserver.py -a comment -l rust -f ${EXAMPLE_DIR}/fuzz_targets/sydr_parse_elf.rs

cd ${EXAMPLE_DIR}
export CARGO_TARGET_DIR="${EXAMPLE_DIR}/target"
cargo clean
export RUSTC=${RUST_DIR_ABS}/libafl_rustc
RUSTFLAGS="--emit=llvm-bc -C debuginfo=2 -C debug-assertions=yes -C opt-level=0 -C target-cpu=native" cargo build --bin sydr_parse
llvm-link-18 -o=${EXAMPLE_DIR}/target/debug/sydr_parse.bc ${EXAMPLE_DIR}/target/debug/deps/*.bc
${DIFUZZ_DIR_ABS}/difuzz-rust -r sydr_parse::main -c ${PROJECT_DIR}/config.toml -b ${EXAMPLE_DIR}/target/debug/sydr_parse.bc -e ${OUT_DIR_ABS}/ets_parse.toml ${DIFUZZ_ARGS}

cargo clean
RUSTFLAGS="--emit=llvm-bc -C debuginfo=2 -C debug-assertions=yes -C opt-level=0 -C target-cpu=native" cargo build --bin sydr_parse_elf
llvm-link-18 -o=${EXAMPLE_DIR}/target/debug/sydr_parse_elf.bc ${EXAMPLE_DIR}/target/debug/deps/*.bc
${DIFUZZ_DIR_ABS}/difuzz-rust -r sydr_parse_elf::main -c ${PROJECT_DIR}/config.toml -b ${EXAMPLE_DIR}/target/debug/sydr_parse_elf.bc -e ${OUT_DIR_ABS}/ets_parse_elf.toml ${DIFUZZ_ARGS}
'''
```

Изначально скрипт _insert_forkserver.py_ вставляет вызов функции инициализации фаззинга в код функции _main_, а далее комментирует его, так как пока что этот вызов нам не нужен на этапе статического анализа. Потом собираем бинарный файл фаззинг цели через _Cargo_ со специальными аргументами в _RUSTFLAGS_. Одна из опций - `--emit=llvm-bc` сохраняет LLVM-IR модули программы. Затем с помощью инструмента _llvm-link-18_ все эти модули мы объединяем в один общий модуль, необходимый для статического анализа. Далее инструменом _DiFuzz-Rust_ выполняется статический анализ (строкой ниже _llvm-link-18_).

Запустим цель _difuzz_ и увидим следующий вывод от инструмента DiFuzz-Rust:

<img width="1581" height="186" alt="Screenshot 2025-09-23 at 13 07 29" src="https://github.com/user-attachments/assets/49124d02-b936-44e7-91bc-2b9f4a47a4bf" />
<img width="1578" height="223" alt="Screenshot 2025-09-23 at 13 07 58" src="https://github.com/user-attachments/assets/9383d9b8-89aa-4ff6-8ea1-98eb81429bd6" />

После анализа на выходе будут получены файлы _ets_parse.toml_ и _ets_parse_elf.toml_, а также граф вызовов и ГПУ целевых функций программы вместе с их деревьями доминаторов в формате _.DOT_. Файлы _ets_parse_*.toml_ используются при повторной сборке программы инструментирующим компилятором libafl_rustc.

Теперь выполним сборку фаззинг цели с инструментацией, необходимой для фаззера _LibAFL-DiFuzz_:

```toml
[tasks.target_unix]
script_runner = "@shell"
script = '''
cd ${EXAMPLE_DIR}
export RUSTC=${RUST_DIR_ABS}/libafl_rustc
export LIBAFL_PROJECT_DIR="goblin"
${ETS_SHARED_MANAGER} -a remove -n parse
${ETS_SHARED_MANAGER} -a remove -n parse_elf
${ETS_SHARED_MANAGER} -a create -n parse
${ETS_SHARED_MANAGER} -a create -n parse_elf
${ETS_SHARED_MANAGER} -a parse -n parse -i ${OUT_DIR_ABS}/ets_parse.toml
${ETS_SHARED_MANAGER} -a parse -n parse_elf -i ${OUT_DIR_ABS}/ets_parse_elf.toml
python3 ${DIFUZZ_DIR_ABS}/insert_forkserver.py -a uncomment -l rust -f ${EXAMPLE_DIR}/fuzz_targets/sydr_parse.rs
python3 ${DIFUZZ_DIR_ABS}/insert_forkserver.py -a uncomment -l rust -f ${EXAMPLE_DIR}/fuzz_targets/sydr_parse_elf.rs

export CARGO_TARGET_DIR="${EXAMPLE_DIR}/target"
export LIBAFL_SHARED_NAME="parse"
cargo clean
cargo build --bin sydr_parse
mv ${EXAMPLE_DIR}/target/debug/sydr_parse ${OUT_DIR_ABS}/parse_libafl_target
export LIBAFL_SHARED_NAME="parse_elf"
cargo clean
cargo build --bin sydr_parse_elf
mv ${EXAMPLE_DIR}/target/debug/sydr_parse_elf ${OUT_DIR_ABS}/parse_elf_libafl_target

${ETS_SHARED_MANAGER} -a dump -n parse -o ${OUT_DIR_ABS}/ets_parse.toml
${ETS_SHARED_MANAGER} -a dump -n parse_elf -o ${OUT_DIR_ABS}/ets_parse_elf.toml
${ETS_SHARED_MANAGER} -a remove -n parse
${ETS_SHARED_MANAGER} -a remove -n parse_elf

python3 ${DIFUZZ_DIR_ABS}/insert_forkserver.py -a remove -l rust -f ${EXAMPLE_DIR}/fuzz_targets/sydr_parse.rs
python3 ${DIFUZZ_DIR_ABS}/insert_forkserver.py -a remove -l rust -f ${EXAMPLE_DIR}/fuzz_targets/sydr_parse_elf.rs
'''
dependencies = ["difuzz"]
```

Здесь мы указываем путь до нашего компилятора _libafl_rustc_, выставляем значение переменной `LIBAFL_PROJECT_DIR`, необходимой для инструментации, куда нужно указать имя директории/поддиректории проекта, которые будут проинструментированы. Специальный менеджер _ETS_SHARED_MANAGER_ обеспечивает параллельную компиляцию модулей, задействуя разделяемую память. С помощью него мы обрабатываем файл _ets.toml_, заполняя необходимую информацию, а также создаем окружение для компиляции цели. Скрипт insert_forkserver.py раскомментировывает вызов функции инициализации фаззинга. Теперь можно приступать к сборке цели! Указываем имя окружения в переменную _LIBAFL_SHARED_NAME_ и просто собираем цель через _Cargo_, НО только указав аргумент _--bin TARGET_BIN_ с именем бинарного файла цели. В конце удаляется окружение компиляции и удаляется вызов инициализации фаззера.

Выставив переменную окружения `LIBAFL_DEBUG_PASS=2`, скомпилируем нашу фаззинг цель. Увидим следующий вывод, означающий, что инструментация была выполнена на примере одной из функций.

<img width="621" height="344" alt="Screenshot 2025-09-23 at 13 13 59" src="https://github.com/user-attachments/assets/5e332d63-8e4c-4c76-b27d-770d312c13c7" />

Цели _debug_, _coverage_, _casr_ делаются проще, их можно посмотреть в том же _Makefile.toml_.


## Фаззинг

Чтобы запустить гибридный направленный фаззинг через Sydr-Fuzz для двух оберток необходимо составить два конфигурационных файла _parse-libafl.toml_ и _parse_elf-libafl.toml_. Файлы должены содержать:
* параметр _exit-on-time_, задающий время до завершения фаззинга при отсутствии нового покрытия (опционально),
* таблицу [sydr] с указанием аргументов Sydr (_args_, _jobs_) и строки запуска целевой программы (_target_),
* таблицу [difuzz] с указанием пути до фаззера LibAFL-DiFuzz (_path_), его аргументов (_args_), строки запуска целевой программы (_target_) и  пути до бинарного файла программы (если необходимо выполнить анализ аварийных завершений), собранного для анализа инструментом Casr (_casr_bin_),
* а также таблицу [cov] с указанием строки запуска целевой программы (_target_) для сбора покрытия (опционально).

Например, для _parse_ конфигурационный файл будет выглядеть так:

```toml
exit-on-time = 7200

[sydr]
args = "--wait-jobs -s 90 -j2"
target = "/sydr_parse @@"
jobs = 2

[difuzz]
path = "/directed_target/sydr/difuzz/libafl_difuzz"
target = "/parse_libafl_target @@"
args = "-j4 --sync-limit 200 --sync-jobs 2 --panic-analysis rust -l64 -i /corpus -e /ets_parse.toml"
casr_bin = "/casr_parse"

[cov]
target = "/cov_parse @@"
```

В данном конфиге важно обратить внимание на опцию фаззера `--panic-analysis rust`. Эта опция включает обработку ошибок panic! в Rust, то есть при включенной опции инпуты, приводящие к панике, будут считаться как crash.

Запускаем гибридный направленный фаззинг через Sydr-Fuzz, указав путь до конфигурационного файла _parse-libafl.toml_:

```bash
$ sydr-fuzz -c parse-libafl.toml run
```

Фаззинг начался, процессы LibAFL-DiFuzz запускаются и начинают отправлять статистику по текущему состоянию:

<img width="1587" height="476" alt="Screenshot 2025-09-23 at 12 16 51" src="https://github.com/user-attachments/assets/47f62d8d-f559-4777-ae0a-8ff85381cc8a" />

Примерно сразу начинает появляться информация о доостигнутых целевых точках, указанных в файле _config.toml_:

<img width="1181" height="357" alt="Screenshot 2025-09-23 at 12 17 38" src="https://github.com/user-attachments/assets/27582017-9758-4f1f-b287-6d36ee457452" />

В информации о достижении точки указывается время её достижения. Если целевые точки были достигнуты по несколько раз - это означает, что фаззер смог сгенерировать несколько инпутов, достигающих целевую точку.

Иногда в логах появляются следующие записи:

<img width="912" height="87" alt="Screenshot 2025-09-23 at 12 18 51" src="https://github.com/user-attachments/assets/2f76197a-ebff-4475-b410-dbd62ae42714" />

Они означают, что LibAFL-DiFuzz смог (или не смог) импортировать N новых файлов, сгенерированных Sydr, в свой корпус.

Наконец, по завешении анализа выводится информация о минимальном времени достижения каждой точки, а также информация о времени поиска ошибок и по сортировке крешей:

<img width="1452" height="292" alt="Screenshot 2025-09-23 at 12 19 40" src="https://github.com/user-attachments/assets/25158108-91f2-46a4-a63a-81d94659d440" />


## Анализ результатов

Результатом направленного фаззинга становится набор *objective-инпутов*. Каждый такой инпут характеризуется тем, что вызывает у целевой программы как минимум одно из следующих состояний:
* аварийное завершение (crash),
* достижение заданной точки в коде (target),
* зависание (timeout).

Постобработка результатов включает два этапа:
1.  **Минимизация:** Для группы инпутов, приводящих к одинаковым результатам (например, к одной и той же целевой точке), сохраняется только самый первый сгенерированный файл. Это позволяет точно измерять метрику TTE (Time To Exposure) на основе репрезентативной выборки. Минимизацию можно отключить через опцию конфигурации `xmin = false`, что полезно для сохранения полного набора данных.
2.  **Кластеризация:** Оставшиеся после минимизации инпуты группируются (кластеризуются) по достигнутым целевым точкам. Для каждой точки создается отдельная директория, название которой указывает на её локацию в коде. Важно, что если один инпут приводит к срабатыванию нескольких точек, он будет присутствовать в каждом из соответствующих кластеров. Структурно выходная директория с кластерами выглядит так:

<img width="520" height="533" alt="Screenshot 2025-09-23 at 16 41 15" src="https://github.com/user-attachments/assets/c21892a9-2f96-4cdb-bf57-448e8a1bbfac" />

В результате гибридного направленного фаззинга были достигнуты 8 целевых точек. Были созданы директории _difuzz/crashes_TARGET_NAME:TARGET_LINE_, куда были скопированы входные файлы, достигающие эти точки. Видно, что были найдены 3 `crash_*` входных файла (с аварийными завершениями) и 8 `target_*` файлов (просто достигающие целевую точку).


## Сбор покрытия

В направленном фаззинге сбор покрытия производится не только по итоговому корпусу, но и по всем objective-файлам, оставшимся после минимизации. Это позволяет также увидеть покрытие кода, содержащего целевые точки (и ошибки).

Сбор покрытия через Sydr-fuzz запускается с помощью команды:

```bash
$ sydr-fuzz -c parse-libafl.toml cov-html
```

Получаем следующий лог:

<img width="1589" height="155" alt="Screenshot 2025-09-23 at 12 28 32" src="https://github.com/user-attachments/assets/6e2b1c44-94a3-4515-8367-76688a61f4bb" />

И в HTML-отчете можно убедиться, что целевая точка, например, _/goblin/src/elf/mod.rs:365_ была достигнута:

<img width="1327" height="272" alt="Screenshot 2025-09-23 at 12 33 25" src="https://github.com/user-attachments/assets/6edcb747-ffaa-4d9a-98c5-686ef4ca5a0f" />


## Сортировка аварийных завершений

Анализ крешей, полученных в результате фаззинга, может быть выполнен с помощью инструмента Casr. Для этого нужно запустить следующую команду:

```bash
$ sydr-fuzz -c parse-libafl.toml casr
```

Здесь уже анализируются только те objective'ы, которые приводят к крешу программы. В результате запуска Casr получим отдельную кластерную иерархию в директории `parse-libafl-out/casr`. Запускать анализ имеет смысл, когда получилось найти не только инпуты, достигающие те или иные точки, но и инпуты-креши (после завершения фаззинга они начинаются на `crash_*`. Запустив анализ на goblin, получим следующий вывод:

<img width="965" height="275" alt="Screenshot 2025-09-23 at 16 49 01" src="https://github.com/user-attachments/assets/0500842d-2295-4ca3-a147-d4ca39ed20c8" />

В итоге получили 2 кластера, всего 3 креша с типом `RUST_PANIC`.


## Заключение

В этой статье был представлен подход к гибридному направленному фаззингу Rust-кода, объединяющий фаззер LibAFL-DiFuzz и символьный интерпретатор Sydr через инструмент Sydr-Fuzz. Подробно рассматривается этап подготовки целевой программы, продемонстрированный на примере проекта _goblin_. Показано, что с помощью Sydr-Fuzz можно автоматизировать ключевые этапы работы: непосредственно направленный фаззинг, последующую минимизацию и кластеризацию результатов, сбор покрытия и анализ аварийных завершений утилитой Casr.