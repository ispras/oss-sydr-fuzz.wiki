## Введение

_"Syrio says that every hurt is a lesson, and every lesson makes you better"_
 
― George R. R. Martin, A Song of Ice and Fire

Данная статья посвещена фаззингу проектов с открытым исходным кодом. Существует много зарекомендовавших себя фаззеров ([libFuzzer](https://llvm.org/docs/LibFuzzer.html), [AFLplusplus](https://aflplus.plus/), [Honggfuzz](https://honggfuzz.dev/), и.т.д.) и ещё больше хорошо написанных гайдов. Тем не менее, я бы хотел показать как применять гибридный подход к фаззингу (сочетание фаззинга и символьного выполнения) для тестирования программ с открытым исходным кодом. Для этих целей я буду использовать наш фаззер **sydr-fuzz**, который сочетает в себе мощь [Sydr](https://arxiv.org/abs/2011.09269) -  инструмент динамического символьного выполнения и [libFuzzer](https://llvm.org/docs/LibFuzzer.html) - эволюционный движок фаззинга, учитывающий обратную связь по покрытию кода, и работающий в том же процессе, что и анализируемая программа. Мы узнаем не только, как подготовить фаззинг-цели, проводить гибридный фаззинг, а также познакомимся с инструментом кластеризации и дедупликации аварийных завершений [casr](https://arxiv.org/abs/2112.13719), узнаем как получать отчёты о покрытии кода и применять  **Sydr** в режиме проверки  [предикатов безопасности](https://arxiv.org/abs/2111.05770) для поиска интересных ошибок, используя технологии символьного выполнения.

Задача поиска единого примера для демонстрации всего спектра технологий довольно сложная. Для этих целей отлично подходит проект [xlnt](https://github.com/tfussell/xlnt). Отлично, мы готовы начать наше славное путешествие по поиску багов!

## Подготовка фаззинг-цели

_"It is no easy thing to slay a dragon, but it can be done."_

― George R.R. Martin, A Song of Ice and Fire

Первое, что нам стоит сделать - это найти функцию или фрагмент кода для фаззинга. Для сложных проектов, таких как (suricata, postgresql, nginx, и т.д.) - это сложная задача. Для её выполнения необходимо хорошее понимание кода проекта и сборочной системы. К счастью, наш проект - это библиотека.

Так, что такое [xlnt](https://github.com/tfussell/xlnt)? Xlnt это современная C++ библиотека для работы с XLSX форматом. Давайте посмотрим на API. Может мы сможем найти какую-нибудь функцию, которая загружает .xlsx файл?

В [xlnt.hpp](https://github.com/tfussell/xlnt/blob/master/include/xlnt/xlnt.hpp) включён очень интересный заголовочный файл:

```c++
#include <xlnt/workbook/workbook.hpp>
```

В этом файле много интересных функций, которые работают с xlsx файлами. Мне понравилась вот эта [функция](https://github.com/tfussell/xlnt/blob/master/include/xlnt/workbook/workbook.hpp#L530):

```c++
/// <summary>
/// Interprets byte vector data as an XLSX file and sets the content of this
/// workbook to match that file.
/// </summary>
void load(const std::vector<std::uint8_t> &data);
```

Да, это определённо то, что нам нужно! Эта функция рассматривает байтовый вектор как XLSX файл. Другими словами функция разбирает xlsx файл и входные параметры функции хорошо подходят под интерфейс libFuzzer'а. Хорошо, у нас есть целевая функция, теперь нужен план действий:

* Создаём фаззинг-цель для libFuzzer'а. Если вы не знакомы с libFuzzer'ом, то советую посмотреть этот [гайд](https://github.com/google/fuzzing/blob/master/tutorial/libFuzzerTutorial.md).
* Создаём фаззинг-цель для Sydr и для сбора покрытия. Для этих целей, вам просто нужно добавить *main* функцию, которая читает содержимое входного файла и отправляет его в функцию *LLVMFuzzerTestOneInput*.
* Собираем исполняемые файлы для libFuzzer'а, Sydr'а и сбора покрытия по коду.
* Подготавливаем входной корпус.

Xlnt уже добавлен в [oss-sydr-fuzz](https://github.com/ispras/oss-sydr-fuzz/tree/master/projects/xlnt). Поэтому, вы можете просто склонировать этот репозиторий построить docker контейнер и следовать [инструкциям](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/xlnt/README.md).

Далее, я постараюсь описать основные моменты для подготовки проекта под фаззинг в oss-sydr-fuzz. Процесс фаззинга происходит в docker контейнере, что позволяет обеспечить удобство и воспроизводимость. Давайте посмотрим на `Dockerfile` для xlnt:

```DockerFile
FROM sweetvishnya/ubuntu20.04-sydr-fuzz

MAINTAINER Alexey Vishnyakov

# Clone target from GitHub.
RUN git clone https://github.com/tfussell/xlnt

WORKDIR xlnt

# Checkout specified commit. It could be updated later.
RUN git checkout d88c901faa539f9272a81ba0bab72def70ca18d7 && git submodule update --init --recursive

# Copy build script and targets.
COPY load_fuzzer.cc load_sydr.cc build.sh ./

# Build fuzz targets.
RUN ./build.sh

WORKDIR ..
# Prepare seed corpus.
RUN mkdir /corpus && find /xlnt -name "*.xlsx" | xargs -I {} cp {} /corpus
```

Мы используем базовый образ с установленным clang-14. Dockerfile содержит команды, которые клонируют репозиторий xlnt, фиксируют коммит для воспроизводимости, запускают скрипт сборки и подготавливают изначальный корпус. Обратим внимание на [build.sh](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/xlnt/build.sh) скрипт. Этот скрипт собирает три исполняемых файла для libFuzzer'а, Sydr'а и сбора покрытия по коду. Я не буду приводить всё содержимое скрипта из-за его размера (66 строк). Основная идея - пересобрать xlnt библиотеку с разными флагами (c санитайзерами+libFuzzer, без санитайзеров, с llvm-cov инструментацией):

```bash
# libFuzzer
cmake -D STATIC=ON -D TESTS=OFF \
    -DCMAKE_CXX_COMPILER=clang++ \
    -DCMAKE_CXX_FLAGS="-g -fsanitize=fuzzer-no-link,address,bounds,integer,undefined,null,float-divide-by-zero" \
    ..

# Sydr
cmake -DSTATIC=ON -D TESTS=OFF \
    -DCMAKE_CXX_COMPILER=clang++ \
    -DCMAKE_CXX_FLAGS=-g \
    ..

# Coverage
cmake -DSTATIC=ON -D TESTS=OFF \
    -DCMAKE_CXX_COMPILER=clang++ \
    -DCMAKE_CXX_FLAGS="-fprofile-instr-generate -fcoverage-mapping" \
    ..
```

Теперь мы готовы взглянуть на сам код фаззинг-цели:

```C++
#include <xlnt/xlnt.hpp>
#include <libstudxml/parser.hxx>

extern "C" int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size) {
    std::vector<uint8_t> v_data(data, data + size);
    xlnt::workbook excelWorkbook;
    try
    {
        excelWorkbook.load(v_data);
    }
    catch (const xlnt::exception& e)
    {
        return 0;
    }
    catch (const xml::parsing& e)
    {
        return 0;
    }
    return 0;
}
```
 Здесь мы выполняем два очевидных действия, создаём вектор  с данными и загружаем книгу(workbook). Очень важная вещь при фаззинге C++ кода - это обработка исключений. Некоторые исключения можно рассматривать как ошибки(unhandled exceptions), а некоторые нет. Определённо, не обработанные исключения от стандартной библиотеки можно рассматривать как ошибки. Также, исключения от библиотек, которые используюется вашей целью (внутренние библиотеки), тоже могут считаться ошибками. Такие исключения должны быть обработаны самой целевой функцией над которой происходит фаззинг. А вот внешние (документированные) исключения должны быть обработаны в `LLVMFuzzerTestOneInput`, как вы видите на примере xlnt. Также можете посмотреть на фаззинг-цель для [Sydr и покрытия](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/xlnt/load_sydr.cc).

Перед началом фаззинга стоит подготовить корпус входных данных. Обычно внутри проекта есть немного файлов с необходимым форматом данных. Мы уже видели комаду в `Dockerfile`, которая создаёт изначальный корпус:

```Dockerfile
# Prepare seed corpus.
RUN mkdir /corpus && find /xlnt -name "*.xlsx" | xargs -I {} cp {} /corpus
```
Ну чтож, мы уже подготовили контейнер для фаззинга, давайте начинать!