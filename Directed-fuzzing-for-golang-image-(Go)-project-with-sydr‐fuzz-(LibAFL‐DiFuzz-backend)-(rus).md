## Введение

В этой статье рассматривается методика направленного фаззинга Go-кода с использованием интерфейса [Sydr-Fuzz](https://arxiv.org/abs/2211.11595), построенного на базе фаззера [LibAFL-DiFuzz](https://arxiv.org/abs/2412.19143). Инструмент Sydr-Fuzz обеспечивает удобный способ запуска гибридного фаззинга, комбинируя динамическое символьное выполнение на основе инструмента [Sydr](https://arxiv.org/abs/2011.09269) с современными фаззерами. Кроме того, Sydr-Fuzz поддерживает минимизацию корпуса, сбор покрытия в удобно читаемых форматах, обнаружение ошибок через проверку [предикатов безопасности](https://arxiv.org/abs/2111.05770) и анализ сбоев с помощью [Casr](https://github.com/ispras/casr).

Следующим шагом в развитии Sydr-Fuzz стала поддержка направленного фаззинга с использованием инструмента [LibAFL-DiFuzz](https://arxiv.org/abs/2412.19143). Этот подход позволяет сосредоточить анализ на выбранных точках кода, что делает его особенно полезным для детального исследования отдельных компонентов. [LibAFL-DiFuzz](https://arxiv.org/abs/2412.19143), построеный на модульной архитектуре [LibAFL](https://dl.acm.org/doi/pdf/10.1145/3548606.3560602), предоставляет возможность указывать одну или несколько целевых точек, определяющих направление анализа. Для корректной работы требуется этап статической предобработки программы, на котором строятся специальные метрики, используемые в процессе фаззинга. В ходе анализа LibAFL-DiFuzz отслеживает текущее состояние выполнения программы и управляет распределением энергии входов, увеличивая шансы достижения целевых точек.

Для демонстрации возможностей гибридного направленного фаззинга LibAFL-DiFuzz в рамках инструмента Sydr-Fuzz будем использовать библиотеку [image](https://github.com/golang/image), написанную на языке Go.

## Подготовка фаззинг-цели

Для подготовки фаззинг цели необходимо подготовить целевые точки, которые требуется достичь и проанализировать, а также одна или несколько оберток, позволяющих достичь этих точек с помощью фаззинга. Для image было написано целых 5 оберток, поэтому рассмотрим только одну: _FuzzWebp_, описанной в [файле-обертке](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/image-go/fuzz.go).

Далее необходимо подготовить специальный файл сборки цели [Makefile.toml](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/image-go/directed_target/Makefile.toml). Makefile.toml можно сгенерировать по шаблону при помощи скрипта _gen_target.py_, указав значения аргументов, специфичных для фаззинг цели. Чтобы посмотреть необходимые аргументы, можно выполнить следующую команду:

```bash
$ python3 gen_target.py -h
```

В полученном файле определены цели сборки для символьного исполнения Sydr (_debug_) (также она используется для анализа аварийных завершений), для фаззинга LibAFL-DiFuzz (_target_), а также дополнительные цели сборки для анализа покрытия (_coverage_). Конкретное описание файла Makefile.toml будет в секции **"Сборка для LibAFL-DiFuzz"**. А сейчас про целевые точки и сборку фаззинг цели.

Целевые точки указываются в файле _config.toml_ в следующем формате:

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

Фаззинг цель для удобства мы собираем в Docker-образ, в котором будет установлено необходимое окружение и будут собраны фаззинг цели. Рассмотрим файл [Dockerfile_libafl](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/image-go/Dockerfile_libafl):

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

Сначала клонируется проект golang/image с GitHub, затем фиксируем определенную версию для анализа. Затем копируем в Docker необходимые файлы. Далее обратим внимание, что необходим специальный архив _${SYDR_ARCHIVE}_. Это архив, содержащий бинарные файлы и библиотеки, необходимые для работы LibAFL-DiFuzz, путь до него установлен по умолчанию как _./sydr.zip_, но путь до него можно указать во время сборки докера. Команда `OUT_DIR=/ cargo make all` выполняет сборку целей _difuzz_, _target_, _debug_ и _coverage_ из _Makefile.toml_. Теперь соберём образ при помощи команды:

```bash
$ sudo docker build --build-arg SYDR_ARCHIVE="difuzz.zip" -t oss-sydr-fuzz-libafl-image-go -f ./Dockerfile_libafl .
```


### Сборка для LibAFL-DiFuzz

Рассмотрим содержимое файла [Makefile.toml](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/image-go/directed_target/Makefile.toml). В нем задаются цели сборки, а также зависимости между ними, а для каждой цели можно задать скрипт, выполняющий ту или иную семантику. В нашем случае первым делом выполняется статический анализ программы:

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

Изначально поправляем пути импортов для некоторых файлов для правильной компиляции. Бинарный файл собирать для этапа анализа не нужно, достаточно инструменту _DiFuzz-Go_ выполняеть статический анализ, дав в аргумент _-p_ путь до файла с _main_ функцией фаззинг-цели.

Запустим цель _difuzz_ и увидим следующий вывод от инструмента DiFuzz-Go:

<img width="854" height="163" alt="difuzz" src="https://github.com/user-attachments/assets/45e4e45d-90cc-456a-8d70-d27ecf5b7980" />

После анализа на выходе будут получены файлы _ets_webp.toml_ и другие _ets_*.toml_ файлы, а также графы вызовов и ГПУ целевых функций программы вместе с их деревьями доминаторов в формате _.DOT_. Файлы _ets_*.toml_ используются при инструментации проекта.

Теперь выполним сборку фаззинг цели с инструментацией, необходимой для фаззера _LibAFL-DiFuzz_:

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

Здесь мы инструментируем весь исходный код проекта с помощью двух инструментаторов: _goinstr_difuzz_ и _goinstr_sancov_. На вход для _goinstr_difuzz_ нужно дать путь до корня проекта (содержащего файл _go.mod_) через _-i_, опцию _-a insert_, выходную директорию, куда будет скопирован весь проект с инструментацией (к имени директории проекта будет добавлено `-instr`), _-e_ - путь до _ets.toml_, и, наконец, _-l info_ режим лога и _-jN_ - количество параллельных потоков. Инструментатор вставляет в исходный код проекта вызовы `difuzz.InstrumentHook(BBID)` в необходимых местах. Инструментатору _goinstr_sancov_ даются аналогичные опции, кроме _-e_. Важно отметить, если сначала запустить _goinstr_sancov_, а затем _goinstr_difuzz_, то инструментация `sancov` не сохранится! Теперь можно приступать к сборке цели! Переходим в директорию с файлом с _main_ функцией (но это необязательно, в `go build` можно передать сразу путь до _main.go_), а далее выполняем команду `CGO_LDFLAGS="-L${LIBFORKSERVER_DIR_ABS}" go build -o ${OUT_DIR_ABS}/difuzz_target_image_webp`, передав в переменной окружения _CGO_LDFLAGS_ флаг `-L` с путем до библиотеки `liblibforkserver.a`.

Выставив в инструментаторах опцию _-l debug_, проинструментируем нашу фаззинг цель. Увидим следующий вывод, означающий, что инструментация была выполнена на примере одной из функций.

<img width="653" height="541" alt="goinstr" src="https://github.com/user-attachments/assets/e0711a3b-ad07-4e2a-b301-689bbad668ae" />

Цели _debug_ и _coverage_ делаются проще, их можно посмотреть в том же _Makefile.toml_.


## Фаззинг

Чтобы запустить гибридный направленный фаззинг через Sydr-Fuzz для двух оберток необходимо составить конфигурационный файл _webp-libafl.toml_. Файлы должены содержать:
* параметр _exit-on-time_, задающий время до завершения фаззинга при отсутствии нового покрытия (опционально),
* таблицу [sydr] с указанием аргументов Sydr (_args_, _jobs_) и строки запуска целевой программы (_target_),
* таблицу [difuzz] с указанием пути до фаззера LibAFL-DiFuzz (_path_), его аргументов (_args_), строки запуска целевой программы (_target_) и  пути до бинарного файла программы (если необходимо выполнить анализ аварийных завершений), собранного для анализа инструментом Casr (_casr_bin_), в случае Go можно взять тот же бинарный файл, что и для [sydr],
* а также таблицу [cov] с указанием строки запуска целевой программы (_target_) для сбора покрытия (опционально).

Например, для _webp_ конфигурационный файл будет выглядеть так:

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

В данном конфиге важно обратить внимание на опцию фаззера `--panic-analysis go`. Эта опция включает обработку ошибок `panic()` в Go, то есть при включенной опции инпуты, приводящие к панике, будут считаться как crash.

Запускаем гибридный направленный фаззинг через Sydr-Fuzz, указав путь до конфигурационного файла _webp-libafl.toml_:

```bash
$ sydr-fuzz -c webp-libafl.toml run
```

Фаззинг начался, процессы LibAFL-DiFuzz запускаются и начинают отправлять статистику по текущему состоянию:

<img width="1344" height="666" alt="start" src="https://github.com/user-attachments/assets/7bff7016-3f61-49cf-a15f-f1caf44257d8" />

Примерно сразу начинает появляться информация о доостигнутых целевых точках, указанных в файле _config.toml_:

<img width="1308" height="360" alt="found" src="https://github.com/user-attachments/assets/0d16360a-bfde-40ec-aebc-1d985ae48699" />

В информации о достижении точки указывается время её достижения. Если целевые точки были достигнуты по несколько раз - это означает, что фаззер смог сгенерировать несколько инпутов, достигающих целевую точку.

Иногда в логах появляются следующие записи:

<img width="1340" height="181" alt="reload" src="https://github.com/user-attachments/assets/9a8fad17-77fe-45f9-b3b3-40ef341d7eef" />

Они означают, что LibAFL-DiFuzz смог (или не смог) импортировать N новых файлов, сгенерированных Sydr, в свой корпус.

Наконец, по завешении анализа выводится информация о минимальном времени достижения каждой точки, а также информация о времени поиска ошибок и по сортировке крешей:

<img width="1334" height="252" alt="final" src="https://github.com/user-attachments/assets/cb293e57-6204-4648-925e-71997245be34" />


## Анализ результатов

Результатом направленного фаззинга становится набор *objective-инпутов*. Каждый такой инпут характеризуется тем, что вызывает у целевой программы как минимум одно из следующих состояний:
* аварийное завершение (crash),
* достижение заданной точки в коде (target),
* зависание (timeout).

Постобработка результатов включает два этапа:
1.  **Минимизация:** Для группы инпутов, приводящих к одинаковым результатам (например, к одной и той же целевой точке), сохраняется только самый первый сгенерированный файл. Это позволяет точно измерять метрику TTE (Time To Exposure) на основе репрезентативной выборки. Минимизацию можно отключить через опцию конфигурации `xmin = false`, что полезно для сохранения полного набора данных.
2.  **Кластеризация:** Оставшиеся после минимизации инпуты группируются (кластеризуются) по достигнутым целевым точкам. Для каждой точки создается отдельная директория, название которой указывает на её локацию в коде. Важно, что если один инпут приводит к срабатыванию нескольких точек, он будет присутствовать в каждом из соответствующих кластеров. Структурно выходная директория с кластерами выглядит так:

<img width="605" height="315" alt="tree" src="https://github.com/user-attachments/assets/747010fd-a850-4e59-a5a2-5409a5cc5156" />

В результате гибридного направленного фаззинга были достигнуты все целевые точки. Были созданы директории _difuzz/crashes_TARGET_NAME:TARGET_LINE_, куда были скопированы входные файлы, достигающие эти точки. В данном случае 4 `target` и 1 `timeout` инпута осталось после минимизации.


## Сбор покрытия

В направленном фаззинге сбор покрытия производится не только по итоговому корпусу, но и по всем objective-файлам, оставшимся после минимизации. Это позволяет также увидеть покрытие кода, содержащего целевые точки (и ошибки).

Сбор покрытия через Sydr-fuzz запускается с помощью команды:

```bash
$ sydr-fuzz -c webp-libafl.toml cov-html
```

Получаем следующий лог:

<img width="1335" height="146" alt="cov" src="https://github.com/user-attachments/assets/b189c9dc-89f1-42b4-88c8-209b3497abd0" />

И в HTML-отчете можно убедиться, что целевая точка, например, /image/webp/decode.go:162 была достигнута (чем более зеленый цвет у строк, тем чаще они были покрыты разными инпутами):

<img width="949" height="447" alt="reached" src="https://github.com/user-attachments/assets/15ae4fc0-5d88-4b31-b03b-7e54da94ddfb" />


## Сортировка аварийных завершений

Анализ крешей, полученных в результате фаззинга, может быть выполнен с помощью инструмента Casr. Для этого нужно запустить следующую команду:

```bash
$ sydr-fuzz -c webp-libafl.toml casr
```

Здесь уже анализируются только те objective'ы, которые приводят к крешу программы. В результате запуска Casr получим отдельную кластерную иерархию в директории `webp-libafl-out/casr`. Запускать анализ имеет смысл, когда получилось найти не только инпуты, достигающие те или иные точки, но и инпуты-креши (после завершения фаззинга они начинаются на `crash_*`. Запустив анализ на image, получим следующий вывод:

IMG HERE

В итоге получили ?? кластера, всего ?? креша с типом ??.


## Заключение

В этой статье был представлен подход к гибридному направленному фаззингу Go-кода, объединяющий фаззер LibAFL-DiFuzz и символьный интерпретатор Sydr через инструмент Sydr-Fuzz. Подробно рассматривается этап подготовки целевой программы, продемонстрированный на примере проекта _image_. Показано, что с помощью Sydr-Fuzz можно автоматизировать ключевые этапы работы: непосредственно направленный фаззинг, последующую минимизацию и кластеризацию результатов, сбор покрытия и анализ аварийных завершений утилитой Casr.