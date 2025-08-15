## Введение

В этой статье мы рассмотрим подход к направленному фаззингу с помощью интерфейса [Sydr-Fuzz](https://arxiv.org/abs/2211.11595) на основе фаззера [LibAFL-DiFuzz](https://arxiv.org/abs/2412.19143). Sydr-Fuzz предоставляет удобный интерфейс для запуска гибридного фаззинга, задействуя возможности динамического символьного выполнения на базе инструмента [Sydr](https://arxiv.org/abs/2011.09269) в сочетании с современными фаззерами. Помимо фаззинга, Sydr-Fuzz предлагает набор возможностей для минимизации корпуса, сбора покрытия, поиска ошибок в программах посредством проверки [предикатов безопасности](https://arxiv.org/abs/2111.05770), а также анализа аварийных завершений при помощи [Casr](https://github.com/ispras/casr).

Новым этапом развития Sydr-Fuzz стала интеграция направленного фаззинга на базе инструмента [LibAFL-DiFuzz](https://arxiv.org/abs/2412.19143). Направленный фаззинг позволяет проводить анализ с фокусировкой на заданных точках кода и подходит для более узконаправленного анализа отдельных областей. LibAFL-DiFuzz основывается на модульной архитектуре библиотеки [LibAFL](https://dl.acm.org/doi/pdf/10.1145/3548606.3560602) и позволяет задавать "направление" анализа при помощи одной или сразу нескольких целевых точек в коде. Для осуществления направленного фаззинга инструменту необходим этап статической предобработки программы, позволяющий построить специальные метрики, использующиеся в дальнейшем в процессе анализа. Во время фаззинга LibAFL-DiFuzz отслеживает текущее состояние и занимается планированием энергии входных данных, повышая вероятность приближения к целевым точкам.

Для демонстрации возможностей гибридного направленного фаззинга с Sydr-Fuzz будем использовать библиотеку [xlnt](https://github.com/tfussell/xlnt).

## Подготовка фаззинг-цели

Первым делом подготовим фаззинг цель. Это понятие для направленного фаззинга несколько отличается от стандартного понимания фаззинг цели. Задача направленного фаззинга - обеспечить достижение заданных точек в коде - требует наличия некоторой общей точки входа в программу, из которой эти точки должны быть достижимы. Обычно в качестве точки входа берётся функция main(), поскольку из неё можно добраться в любую точку программы. Однако в случае библиотеки необходимо написать обёртку на одну или несколько её функций, учитывая достижимость целевых точек.

Для нашего примера вполне подойдёт функция load() и обёртка, используемая в [этом гайде](https://github.com/ispras/oss-sydr-fuzz/wiki/Fuzzing-xlnt-project-with-sydr-fuzz-for-fun-and-profit-%28rus%29). Нам понадобится сборка с функцией main(), что отражено в соответствующем [скрипте сборки](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/xlnt/directed_target/build_libafl_load.sh).

Помимо самой фаззинг обёртки и скрипта сборки, применение гибридного направленного фаззинга с помощью LibAFL-DiFuzz требует подготовки специального [Makefile.toml](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/xlnt/directed_target/Makefile.toml). Поддиректория directed_target директории проекта уже содержит все необходимые файлы, однако Makefile.toml можно сгенерировать по шаблону при помощи скрипта gen_target.py, указав значения аргументов, специфичных для фаззинг цели:

* -s/--script: путь до скрипта сборки фаззинг цели
* -r/--rep-clone: bash-команда для клонирования репозитория проекта
* -v/--version: bash-команда для перехода на определённый коммит в проекте
* -t/--target-dir: путь до директории с исходным кодом проекта
* -m/--main-path: путь до файла с реализацией функции main() относительно target-dir
* -b/--bin-path: путь до бинарного файла проекта, получающегося в результате сборки, относительно target-dir
* -a/--bin-args: аргументы для запуска бинарного файла (с "@@" вместо имени файла входных данных)

В полученном файле определены цели сборки для символьного исполнения Sydr (debug), для фаззинга LibAFL-DiFuzz (target), а также дополнительные цели сборки для анализа покрытия (coverage) и  анализа аварийных завершений (Casr).

При применении обычного гибридного фаззинга xlnt было найдено несколько крешей - возьмём некоторые из них в качестве целевых точек. Для этого добавим их в виде списка в следующий конфигурационный файл config.toml:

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

Перейдём к сборке фаззинг цели. Всё необходимое окружение будет установлено в Docker образ, который будет собран по соответствующему Dockerfile_libafl:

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

Соберём образ при помощи команды:

    sudo docker build --build-arg SYDR_ARCHIVE="difuzz.zip" -t oss-sydr-fuzz-libafl-xlnt -f ./Dockerfile_libafl .

Стоит обратить внимание, что для сборки докера понадобится архив difuzz.zip, содержащий бинарные файлы и библиотеки, необходимые для работы LibAFL-DiFuzz. Команда `OUT_DIR=/ cargo make all` выполняет сборку целей debug, target, coverage и casr из Makefile.toml.

Сборка программы непосредственно для фаззера LibAFL-DiFuzz выполняется в несколько этапов: предварительная сборка с добавлением отладочной информации, статический анализ полученного бинарного файла инструментом DiFuzz, повторная сборка  при помощи инструментирующих компиляторов libafl_cc/libafl_cxx. Первые 2 этапа содержатся в цели difuzz Makefile.toml, последний – в цели target.

Для запуска статического анализа программы посредством инструмента DiFuzz необходимо указать путь до конфигурационного файла config.toml и до бинарного файла программы, полученного в результате сборки wllvm/wllvm++, а также аргументы, специфичные для анализа. После этапа статического анализа создаётся вспомогательный конфигурационный файл ets.toml, а также сохраняются в формате DOT граф вызовов и ГПУ целевых функций программы вместе с их деревьями доминаторов. Файл ets.toml используется при повторной сборке программы инструментирующими компиляторами. Запустим отдельно цель difuzz:

И цель target:

После запуска этих целей, а также цели debug (и, при необходимости, coverage, casr) сборка программы для направленного фаззинга готова.