## Введение

В этой статье мы рассмотрим подход к направленному фаззингу с помощью интерфейса [Sydr-Fuzz](https://arxiv.org/abs/2211.11595) на основе фаззера [LibAFL-DiFuzz](https://arxiv.org/abs/2412.19143). Sydr-Fuzz предоставляет удобный интерфейс для запуска гибридного фаззинга, задействуя возможности динамического символьного выполнения на базе инструмента [Sydr](https://arxiv.org/abs/2011.09269) в сочетании с современными фаззерами. Помимо фаззинга, Sydr-Fuzz предлагает набор возможностей для минимизации корпуса, сбора покрытия, поиска ошибок в программах посредством проверки [предикатов безопасности](https://arxiv.org/abs/2111.05770), а также анализа аварийных завершений при помощи [Casr](https://github.com/ispras/casr).

Новым этапом развития Sydr-Fuzz стала интеграция направленного фаззинга на базе инструмента [LibAFL-DiFuzz](https://arxiv.org/abs/2412.19143). Направленный фаззинг позволяет проводить анализ с фокусировкой на заданных точках кода и подходит для более узконаправленного анализа отдельных областей. LibAFL-DiFuzz основывается на модульной архитектуре библиотеки [LibAFL](https://dl.acm.org/doi/pdf/10.1145/3548606.3560602) и позволяет задавать "направление" анализа при помощи одной или сразу нескольких целевых точек в коде. Для осуществления направленного фаззинга инструменту необходим этап статической предобработки программы, позволяющий построить специальные метрики, использующиеся в дальнейшем в процессе анализа. Во время фаззинга LibAFL-DiFuzz отслеживает текущее состояние и занимается планированием энергии входных данных, повышая вероятность приближения к целевым точкам.

Для демонстрации возможностей гибридного направленного фаззинга с Sydr-Fuzz будем использовать библиотеку [xlnt](https://github.com/tfussell/xlnt).

## Подготовка фаззинг-цели

Первым делом подготовим фаззинг цель. Это понятие для направленного фаззинга несколько отличается от стандартного понимания фаззинг цели. Задача направленного фаззинга - обеспечить достижение заданных точек в коде - требует наличия некоторой общей точки входа в программу, из которой эти точки должны быть достижимы. Обычно в качестве точки входа берётся функция _main_, поскольку из неё можно добраться в любую точку программы. Однако в случае библиотеки необходимо написать обёртку на одну или несколько её функций, учитывая достижимость целевых точек.

Для нашего примера вполне подойдёт функция _load_ и обёртка, используемая в [этом гайде](https://github.com/ispras/oss-sydr-fuzz/wiki/Fuzzing-xlnt-project-with-sydr-fuzz-for-fun-and-profit-%28rus%29). Нам понадобится сборка с функцией _main_, что отражено в соответствующем [скрипте сборки](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/xlnt/directed_target/build_libafl_load.sh).

Помимо самой фаззинг обёртки и скрипта сборки, применение гибридного направленного фаззинга с помощью LibAFL-DiFuzz требует подготовки специального [Makefile.toml](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/xlnt/directed_target/Makefile.toml). Поддиректория _directed_target_ директории проекта уже содержит все необходимые файлы, однако Makefile.toml можно сгенерировать по шаблону при помощи скрипта _gen_target.py_, указав значения аргументов, специфичных для фаззинг цели:

* _-p/--project_: название проекта
* _-s/--script_: путь до скрипта сборки фаззинг цели
* _-r/--rep-clone_: bash-команда для клонирования репозитория проекта
* _-v/--version_: bash-команда для перехода на определённый коммит в проекте
* _-t/--target-dir_: путь до директории с исходным кодом проекта
* _-m/--main-path_: путь до файла с реализацией функции _main_ относительно _target-dir_ (или абсолютный путь)
* _-b/--bin-path_: путь до бинарного файла проекта, получающегося в результате сборки, относительно _target-dir_
* _-a/--bin-args_: аргументы для запуска бинарного файла (с "_@@_" вместо имени файла входных данных)
* _-c/--config-dir_ (опционально): директория для конфигурационных файлов
* _--mode_: режим сборки (_debug_/_release_)
* _--root_: название функции, которая является точкой входа в программу
* _-l/--lang_: язык целевой программы (_c/rust/go_)

К примеру, для генерации Makefile.toml для xlnt можно было бы запустить скрипт с помощью следующей команды:

    $ python3 gen_target.py -p xlnt -s directed_target/build_libafl_load.sh -r "git clone https://github.com/tfussell/xlnt" -v "git checkout 3a279fcaab3432bb851c7976d4591f9505c3462a" \
        -t xlnt -m /opt/StandaloneFuzzTargetMain.c -b build/load_libafl -a "@@" -c . --mode release --root main -l c

В полученном файле определены цели сборки для символьного исполнения Sydr (_debug_), для фаззинга LibAFL-DiFuzz (_target_), а также дополнительные цели сборки для анализа покрытия (_coverage_) и  анализа аварийных завершений (_casr_).

При применении обычного гибридного фаззинга xlnt было найдено несколько крешей - возьмём некоторые из них в качестве целевых точек. Для этого добавим их в виде списка в следующий конфигурационный файл _config.toml_:

```toml
[[target]]
file = "/xlnt/source/detail/cryptography/compound_document.cpp"
line = 975

[[target]]
file = "/xlnt/source/detail/cryptography/compound_document.cpp"
line = 723

[[target]]
file = "/xlnt/source/detail/cryptography/compound_document.cpp"
line = 126

[[target]]
file = "/xlnt/source/detail/serialization/xlsx_consumer.cpp"
line = 2031

[[target]]
file = "/xlnt/source/detail/serialization/zstream.cpp"
line = 269

[[target]]
file = "/xlnt/source/utils/path.cpp"
line = 185

[[target]]
file = "/xlnt/source/worksheet/worksheet.cpp"
line = 1086
```

Перейдём к сборке фаззинг цели. Всё необходимое окружение будет установлено в Docker образ, который будет собран по соответствующему _Dockerfile_libafl_:

```DockerFile
ARG BASE_IMAGE="sydr/ubuntu22.04-sydr-fuzz"
FROM $BASE_IMAGE

ARG SYDR_ARCHIVE="./sydr.zip"

WORKDIR /

# Clone target from GitHub.
RUN git clone https://github.com/tfussell/xlnt

WORKDIR /xlnt

# Checkout specified commit. It could be updated later.
RUN git checkout 3a279fcaab3432bb851c7976d4591f9505c3462a && git submodule update --init --recursive

# Copy build script and targets.
COPY save.cc load.cc ./

# Copy LibAFL-DiFuzz target template.
COPY directed_target /directed_target

WORKDIR /directed_target

# Build xlnt for LibAFL-DiFuzz.
ADD ${SYDR_ARCHIVE} ./
RUN unzip -o ${SYDR_ARCHIVE} && rm ${SYDR_ARCHIVE}
RUN OUT_DIR=/ cargo make all

# Prepare seed corpus.
RUN mkdir /corpus && find /xlnt -name "*.xlsx" | xargs -I {} cp {} /corpus
RUN cp -r /corpus /save_corpus
RUN for file in /save_corpus/*; do sed -i '1s/^/\x00\x05/' $file; done
```

Стоит обратить внимание, что для сборки докера понадобится архив _difuzz.zip_, содержащий бинарные файлы и библиотеки, необходимые для работы LibAFL-DiFuzz. Команда `OUT_DIR=/ cargo make all` выполняет сборку целей _debug_, _target_, _coverage_ и _casr_ из _Makefile.toml_. Соберём образ при помощи команды:

    sudo docker build --build-arg SYDR_ARCHIVE="difuzz.zip" -t oss-sydr-fuzz-libafl-xlnt -f ./Dockerfile_libafl .

### Сборка для LibAFL-DiFuzz

Сборка программы непосредственно для фаззера LibAFL-DiFuzz выполняется в несколько этапов. Сначала производится предварительная сборка с добавлением отладочной информации при помощи компиляторов wllvm/wllvm++. Далее - статический анализ полученного бинарного файла инструментом DiFuzz. Для запуска статического анализа программы необходимо указать путь до конфигурационного файла _config.toml_ и до бинарного файла программы, полученного в результате сборки wllvm/wllvm++, а также аргументы, специфичные для анализа. Эти этапы описаны целью _difuzz_ в файле _Makefile.toml_:

```toml
[tasks.difuzz_unix]
script_runner = "@shell"
script = '''
cd ${PROJECT_DIR}
export LLVM_COMPILER=clang
export CC=wllvm; export CXX=wllvm++
export CFLAGS="-g -fsanitize=address,integer,bounds,null,undefined,float-divide-by-zero"; export CXXFLAGS="$CFLAGS"
python3 ${DIFUZZ_DIR_ABS}/insert_forkserver.py -a insert -l c -f /opt/StandaloneFuzzTargetMain.c
python3 ${DIFUZZ_DIR_ABS}/insert_forkserver.py -a comment -l c -f /opt/StandaloneFuzzTargetMain.c
cd ${OUT_DIR_ABS}
${PROJECT_DIR}/build_libafl_load.sh
${DIFUZZ_DIR_ABS}/difuzz -c ${PROJECT_DIR}/config.toml -b ${EXAMPLE_DIR}/build/load_libafl -e ${OUT_DIR_ABS}/ets_load.toml ${DIFUZZ_ARGS}
${PROJECT_DIR}/build_libafl_save.sh
${DIFUZZ_DIR_ABS}/difuzz -c ${PROJECT_DIR}/config.toml -b ${EXAMPLE_DIR}/build/save_libafl -e ${OUT_DIR_ABS}/ets_save.toml ${DIFUZZ_ARGS}
'''
```

При запуске цели _difuzz_ увидим следующий вывод от инструмента DiFuzz:

<img width="1245" alt="difuzz1" src="https://github.com/user-attachments/assets/01dbf951-d690-4ee2-a15d-dab7dc1e49a6" />
<img width="1246" alt="image" src="https://github.com/user-attachments/assets/7e99ac05-86a4-44cc-b13f-3c25fad671a7" />

После этапа статического анализа создаётся вспомогательный конфигурационный файл _ets.toml_, а также сохраняются в формате DOT граф вызовов и ГПУ целевых функций программы вместе с их деревьями доминаторов. Файл _ets.toml_ используется при повторной сборке программы инструментирующими компиляторами libafl_cc/libafl_cxx. Для сборки необходимо добавить вызов функции инициализации фаззинга в код функции _main_ при помощи скрипта _insert_forkserver.py_, а также обработать _ets.toml_ при помощи специального менеджера _ETS_SHARED_MANAGER_ (обеспечивает параллельную компиляцию модулей, задействуя разделяемую память). Эти действия описаны целью _target_:

```toml
[tasks.target_unix]
script_runner = "@shell"
script = '''
cd ${PROJECT_DIR}
export CC=${LIBAFL_CC}
export CXX=${LIBAFL_CXX}
export CFLAGS="-g -fsanitize=address,integer,bounds,null,undefined,float-divide-by-zero"; export CXXFLAGS="$CFLAGS"
${ETS_SHARED_MANAGER} -a remove -n xlnt_load
${ETS_SHARED_MANAGER} -a create -n xlnt_load
${ETS_SHARED_MANAGER} -a parse -n xlnt_load -i ${OUT_DIR_ABS}/ets_load.toml
python3 ${DIFUZZ_DIR_ABS}/insert_forkserver.py -a uncomment -l c -f /opt/StandaloneFuzzTargetMain.c
export LIBAFL_SHARED_NAME="xlnt_load"
${PROJECT_DIR}/build_libafl_load.sh
mv ${EXAMPLE_DIR}/build/load_libafl ${OUT_DIR_ABS}/load_libafl
${ETS_SHARED_MANAGER} -a dump -n xlnt_load -o ${OUT_DIR_ABS}/ets_load.toml
${ETS_SHARED_MANAGER} -a remove -n xlnt_load
python3 ${DIFUZZ_DIR_ABS}/insert_forkserver.py -a remove -l c -f /opt/StandaloneFuzzTargetMain.c
'''
dependencies = ["difuzz"]
```

При компиляции увидим следующие логи (выставив значение переменной `LIBAFL_DEBUG_PASS=2`):

<img width="1239" alt="image" src="https://github.com/user-attachments/assets/8049ef14-ff54-4599-bc1c-cac63affbebc" />

После запуска этих целей, а также цели debug (и, при необходимости, coverage, casr) сборка программы для направленного фаззинга готова.

## Фаззинг

Для запуска гибридного направленного фаззинга через Sydr-Fuzz необходимо составить конфигурационный файл _load_libafl.toml_. Файл должен содержать:
* параметр _exit-on-time_, задающий время до завершения фаззинга при отсутствии нового покрытия,
* таблицу `[sydr]` с указанием аргументов Sydr (_args_, _jobs_) и строки запуска целевой программы (_target_),
* таблицу `[difuzz]` с указанием пути до фаззера LibAFL-DiFuzz (_path_), его аргументов (_args_), строки запуска целевой программы (_target_) и (при необходимости) пути до бинарного файла программы, собранного для анализа инструментом Casr (_casr_bin_),
* а также (при необходимости) таблицу `[cov]` с указанием строки запуска целевой программы (_target_) для сбора покрытия.

Получим следующий конфигурационный файл для обёртки _load_:

```toml
exit-on-time = 7200

[sydr]
args = "--wait-jobs -s 90 -j2"
target = "/load_sydr @@"
jobs = 2

[difuzz]
path = "/directed_target/sydr/difuzz/libafl_difuzz"
target = "/load_libafl @@"
args = "-j4 -l64 -i /corpus -e /ets_load.toml"
casr_bin = "/load_casr"

[cov]
target = "/load_cov @@"
```

Запустим гибридный направленный фаззинг через Sydr-Fuzz для обёртки load, указав путь до _load_libafl.toml_:

    sydr-fuzz -c ./load-libafl.toml run

В начале фаззинга можно увидеть, как запускаются процессы LibAFL-DiFuzz и начинают отправлять статистику по текущему состоянию:

<img width="1439" alt="image" src="https://github.com/user-attachments/assets/06858e71-0b6c-490d-9506-546cb0502102" />

Некоторое время спустя в логах появляется информация о достижении целевых точек, заданных в _config.toml_:

<img width="1439" alt="image" src="https://github.com/user-attachments/assets/95a16dac-e932-4e86-8785-34939bdd797e" />

Для каждой точки указывается время её достижения. Некоторые точки могут быть достигнуты по несколько раз - это нормально, так как при мутации инпутов может получаться множество файлов со схожими путями выполнения.

Также в процессе фаззинга можно увидеть подобные логи:

<img width="1433" alt="image" src="https://github.com/user-attachments/assets/834ed033-12d1-491f-bd96-cc104a432913" />

По ним можно увидеть количество файлов, которые были импортированы фаззером от Sydr. Эти файлы оказались полезны по одной из двух причин: либо они помогают в достижении целевых точек, либо открывают новое покрытие целевой программы.

По окончании анализа выводится общая статистика по всем процессам фаззера, а также список всех достигнутых целевых точек:

<img width="1439" alt="image" src="https://github.com/user-attachments/assets/33ba9e3a-36ae-49f5-bd61-7552275126fc" />

Здесь уже для каждой точки выводится минимальное время её достижения - по этим измерениям можно оценить метрику Time to Exposure (TTE).


## Анализ результатов

Результатами направленного фаззинга являются objective-инпуты, которые приводят по крайней мере к одному из трёх состояний:
* аварийное завершение программы (crash),
* достижение целевой точки (target),
* зависание программы (timeout).

По окончании фаззинга производится минимизация и сортировка результатов. При минимизации из всех файлов с одинаковыми характеристиками для достижения целевых точек сохраняется только один -- файл, который был сгенерирован первым. Это позволяет измерять метрику TTE по минимизированному набору objective'ов.
Опция конфига `xmin` позволяет отключать минимизацию путём установки в значение `false`. Это может быть полезно в случаях, когда требуется сохранить все objective-файлы.

Оставшиеся после минимизации файлы переименовываются в соответствии с их влиянием на целевую программу и сортируются по достигнутым целевым точкам. В результате сортировки в директории `load-libafl-out` формируются отдельные директории-кластеры для каждой из целевых точек. При этом если некоторый objective приводит к достижению сразу двух целевых точек, он будет добавлен в оба кластера. Название кластера содержит локацию целевой точки:

<img width="1431" alt="image" src="https://github.com/user-attachments/assets/1ceae068-9dcc-434d-bb78-a79362a9e105" />

Здесь мы видим, что в результате запуска гибридного направленного фаззинга было достигнуто 6 целевых точек. При этом, к примеру, для `compound_document.cpp:125` было найдено 2 креша, 1 objective, достигающий точки без креша, и 2 зависания.

## Сбор покрытия

Для направленного фаззинга сбор покрытия производится не только по файлам итогового корпуса, но и по всем objective-файлам, оставшимся после минимизации. Это позволяет также увидеть покрытие кода, содержащего целевые точки.

Воспользуемся следующей командой:

    $ sydr-fuzz -c load-libafl.toml cov-html

<img width="1431" alt="image" src="https://github.com/user-attachments/assets/087bd8f4-9941-47b5-b783-47892fb2ce81" />

<img width="1431" alt="image" src="https://github.com/user-attachments/assets/31ed3a3d-9f10-4689-92bf-ffa2fe4e7a75" />

<img width="1431" alt="image" src="https://github.com/user-attachments/assets/0ebbaba4-0394-493f-9c9e-95168a8a9c46" />

По полученному HTML-отчёту можно увидеть, к примеру, что точка `compound_document.cpp:125` была покрыта:

<img width="1243" alt="image" src="https://github.com/user-attachments/assets/f0e055fc-3b0e-49f5-8ff3-6909a1562148" />


## Сортировка аварийных завершений

При помощи следующей команды можно осуществить анализ полученных в результате фаззинга аварийных завершений программы с помощью Casr:

    $ sydr-fuzz -c load-libafl.toml casr

<img width="1431" alt="image" src="https://github.com/user-attachments/assets/482fe69f-6715-468f-a1bb-c52a5e963162" />

Здесь уже рассматриваются только те objective'ы, которые приводят к крешу программы. В результате запуска Casr получим отдельную кластерную иерархию в директории `load-libafl-out/casr` с шестью кластерами, один из которых содержит `PROBABLY_EXPLOITABLE` креш:

<img width="1429" alt="image" src="https://github.com/user-attachments/assets/e04a3d1e-a681-4c78-9d3a-4a3cea7ff948" />

Посмотрим отчёт для этого креша при помощи команды:

    $ casr-cli load-libafl-out/casr/cl1/crash-4b9fda7296ce518d-10.casrep

<img width="1430" alt="image" src="https://github.com/user-attachments/assets/34be9304-21a9-4fbb-be1a-3e751ce459b2" />

Мы видим часть ASAN-отчёта и несколько строк кода вокруг ошибки -- похоже на неверно вычисленный адрес для записи. Составление таких отчётов позволяет существенно упростить анализ результатов фаззинга и сэкономить время.

## Заключение

В этой статье был рассмотрен подход к гибридному направленному фаззингу на основе фаззера LibAFL-DiFuzz и символьного интерпретатора Sydr с помощью интерфейса Sydr-Fuzz. Направленный фаззинг требует специальной подготовки целевой программы, которую мы подробно рассмотрели на примере проекта xlnt. А вот сам фаззинг с последующей минимизацией и сортировкой результатов, сбор покрытия и анализ аварийных завершений с помощью Casr можно легко и удобно запустить с использованием Sydr-Fuzz.