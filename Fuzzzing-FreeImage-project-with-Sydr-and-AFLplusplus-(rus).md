## Введение

_"Mistakes are also important to me. I don’t cross them out of my life, or memory. And I never blame others for them."_

― Geralt of Rivia.

В этой статье я расскажу, как использовать инструмент гибридного фаззинга **sydr-fuzz**, который совмещает в себе приемущества [Sydr](https://arxiv.org/abs/2011.09269) - инструмента динамического символьного выполнения и [AFLplusplus](https://github.com/AFLplusplus/AFLplusplus). Sydr-fuzz также поддерживает другой движок фаззинга: [libFuzzer](https://llvm.org/docs/LibFuzzer.html), вот [гайд](https://github.com/ispras/oss-sydr-fuzz/wiki/Fuzzing-xlnt-project-with-sydr-fuzz-for-fun-and-profit), посвященный фаззингу с помощью sydr-fuzz с движком libFuzzer'а. В этом гайде мы сосредоточимся на подготовке фаззинг-целей для  AFLplusplus и Sydr, гибридном фаззинге, сборе покрытия по коду. Также мы воспользуетмся нашим инструментом сортировки аварийных завершений [Casr](https://arxiv.org/abs/2112.13719), и применим **Sydr** для проверки [предикатов безопасности](https://arxiv.org/abs/2111.05770) с целью поиска интересных ошибок технологиями символьного выполнения.

Как и для предыдущего гайда, найти один проект с открытым исходным кодом для показа всех заявленных возможностей - задача не из лёгких. Мне удалось найти подходящий проект [FreeImage](https://sourceforge.net/projects/freeimage/). Давайте начнём наше путешествие в мир фаззинга вместе с Sydr и AFLplusplus! 

## Подготовка фаззинг цели

_"If I have to choose between one evil or another, I'd rather not choose at all"_

― Geralt of Rivia.

В [гайде](https://github.com/ispras/oss-sydr-fuzz/wiki/Fuzzing-xlnt-project-with-sydr-fuzz-for-fun-and-profit) по фаззингу проекта xlnt я раскрыл некоторые аспекты создания фаззинг целей и как добавить новый проект в [oss-sydr-fuzz](https://github.com/ispras/oss-sydr-fuzz/tree/master/projects/xlnt). Здесь я хочу напомнить основные моменты и объяснить разницу между фаззинг целями для libFuzzer и AFLplusplus.

Перед тем, как мы начнём фаззинг, нам необходимо выполнить следующие шаги:

* Создание фаззинг цели для AFLplusplus в persistent mode. Если вы не знакомые с AFLplusplus, то можете посмотреть на этот [гайд](https://github.com/AFLplusplus/AFLplusplus/blob/stable/instrumentation/README.persistent_mode.md). 
* Создание фаззинг цели для Sydr и сбора покрытия по коду. Для этих целей вам нужно просто добавить функцию *main*, которая читает входные данные из файла и отправляет их в функцию  *LLVMFuzzerTestOneInput*.
* Собрать три фаззинг цели для AFLplusplus, Sydr, и сбора покрытия по коду.
* Подготовка корпуса.

FreeImage уже добавлен в [oss-sydr-fuzz](https://github.com/ispras/oss-sydr-fuzz/tree/master/projects/freeimage). По этому можно просто склонировать этот репозиторий, собрать докер контейнер следуюя [инструкциям](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/freeimage/README.md). Для AFLplusplus в persistent mode мы должны обернуть *LLVMFuzzerTestOneInput* в функцию main с дополнительными макросами:

```c++
#include <stdint.h>
#include <unistd.h>
#include <string.h>

__AFL_FUZZ_INIT();

extern "C" int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size);

int
main()
{

#ifdef __AFL_HAVE_MANUAL_CONTROL
    __AFL_INIT();
#endif

    uint8_t *data = __AFL_FUZZ_TESTCASE_BUF;

    while (__AFL_LOOP(1000))
    {
        size_t size = __AFL_FUZZ_TESTCASE_LEN;

        LLVMFuzzerTestOneInput(data, size);
    }

    return 0;
}
```

Кроме того, мы используем _afl-clang-fast/afl-clang-fast++_ компилятор для сборки фаззинг целей AFLplusplus. В этом все отличия от подготовки для фаззинга с помощью libFuzzer. Хорошо давайте соберём docker контейнер для FreeImage и начнём фаззинг!


## Фаззинг

_"Sometimes there’s monsters, sometimes there’s money. Rarely both. That’s the life."_


― Geralt of Rivia.

Перед началом фаззинга с помощью sydr-fuzz мы должны написать простой конфигурационный файл в TOML формате. Ниже представлен такой файл _load_from_memory_tiff-afl++.toml_  для FreeImage:

```toml
exit-on-time = 3600

[sydr]
args = "-l debug"
target = "/load_from_memory_tiff_sydr @@"
jobs = 4

[aflplusplus]
target = "/load_from_memory_tiff_afl"
args = "-t 60000 -i /corpus_tiff"
jobs = 16

[cov]
target = "/load_from_memory_tiff_cov @@"
```

Давайте окинем взглядом этот файл:

**exit-on-time** - опционалый параметр, принимающий время в секундах. Если в течение этого времени ( 1 час в нашем случае) покрытие не увеличилось, то фаззинг завершается автоматически.


`[sydr]` таблица может содержать следующие параметры:

**args** - строка аргументов для запуска Sydr. Часть опций выставляется автоматически самим sydr-fuzz.

**target** - строка запуска фаззинг-цели. Вместо входного файла используем `@@`.

**jobs** - число экземпляров Sydr для одновременного запуска. Значение по умолчанию 1.

`[aflplusplus]` таблица содержит аргументы для AFLplusplus.

`[cov]` таблица содержит строку запуска для исполняемого файла, собранного с инструментацией llvm-cov.

Таким образом, мы запустим фаззинг, где AFLplusplus займёт 16 ядер, а Sydr 4. Процесс фаззинга закончится, если покрытие кода не будет приростать в течении 1 часа. Самая важная вещь, что для запуска параллельного фаззинга с движком AFLplusplus sydr-fuzz использует умный алгоритм. Этот алгоритм запускает узлы фаззинга с различными параметрами, которые выбираются на основе [рекомендаций](https://github.com/AFLplusplus/AFLplusplus/blob/stable/docs/fuzzing_in_depth.md#c-using-multiple-cores) от разработчиков   AFLplusplus. Так, пришло время собрать docker:

    $ sudo docker build -t oss-sydr-fuzz-freeimage .

И запустить контейнер:

    $ sudo docker run -v /etc/localtime:/etc/localtime:ro --privileged --network host --rm -it -v $PWD:/fuzz oss-sydr-fuzz-freeimage /bin/bash

Меняем директорию на `/fuzz:`

    # cd /fuzz

Запускаем фаззинг:

    # sydr-fuzz -c load_from_memory_tiff-afl++.toml run

![fuzz-start](https://user-images.githubusercontent.com/38811376/179510998-f7ead7a0-5672-4c94-b5f2-c17acbba2d32.png)

Наконец-то, мы запуститли _sydr-fuzz_. Сперва, _sydr-fuzz_ копирует изначальный корпус в директорию корпуса проекта и минимизирует его с помощью _afl-cmin_. После шага минимизации начинается фаззинг. Давайте подождём пока фаззинг завершится.

![fuzz-end](https://user-images.githubusercontent.com/38811376/179511085-55a2c282-ce55-4f48-8c3d-d3936122b1af.png)

Исходя из логов мы нашли 394 аварийных завершения. Фаззинг завершился по exit-on-time (Testing aborted programmatically). Sydr запустился 613 раз. Перед тем как мы начнём собирать покрытие по коды и проверять предикаты безопасности, давайте минимизируем результирующий корпус:

    $ sydr-fuzz  -c load_from_memory_tiff-afl++.toml cmin

![cmin-start](https://user-images.githubusercontent.com/38811376/179511380-bb4d6fd2-8370-4ed6-97e0-d823a160e57a.png)

Отлично, теперь у нас есть минимизированный корпус (2526 файлов).

![cmin-end](https://user-images.githubusercontent.com/38811376/179511406-f4bace74-af4c-4566-8888-fe2dfa10ddfe.png)

Теперь мы можем собрать покрытие и проверить предикаты безопасности.


## Сбор покрытия

_"Jaskier: Actually, I've always wanted to know, do witchers ever retire?_

_Geralt: Yeah, when they slow and get killed."_



― Geralt of Rivia.

Для сбора покрытия в формате lcov мы можем воспользоваться следующей командой:

    # sydr-fuzz -c load_from_memory_tiff-afl++.toml cov-export -- -format=lcov > load.lcov

![cov-export](https://user-images.githubusercontent.com/38811376/179512003-488404a7-18c2-4104-9eb5-8c208d417b62.png)

После получения .lcov файла двайте сгенерируем html отчёт:

    # genhtml -o load-html load.lcov

![source](https://user-images.githubusercontent.com/38811376/179245530-31d2a079-223f-4fe1-9a84-cb4137d6b3b3.png)

Прекрасно, теперь мы можем смотреть, какие части кода достигли с помощью фаззинга. Пришло время проверить предикаты безопасности!

## Предикаты безопасности

_"Toss a coin to your witcher_

_O' valley of plenty_

_O' valley of plenty_

_O'_

_Toss a coin to your witcher_

_O' valley of plenty"_

— Jaskier.

Идея, которая стоит за предикатами безопасности, была кратко описана в [гайде](https://github.com/ispras/oss-sydr-fuzz/wiki/Fuzzing-xlnt-project-with-sydr-fuzz-for-fun-and-profit) по фаззингу проекта xlnt. Сейчас давайте проверим предикаты безопасности. Так, результирующий корпус всё ещё достаточно большой, поэтому  предлагаю для экономии времени проверить предикаты на подмножестве этого корпуса (скажем 500 файлов), используя 32 задачи для Sydr.

    $ sydr-fuzz -c load_from_memory_tiff-afl++.toml security --jobs 32 --runs 500

![security-start](https://user-images.githubusercontent.com/38811376/179517326-a01f6306-e06d-4906-9f9f-dd8cebda875a.png)

Немного подождём...

![security-end](https://user-images.githubusercontent.com/38811376/179541120-dc579816-712b-4e22-be83-1adbd499c8e4.png)

После проверки предикатов безопасности мы имеем 398 аварийных завершений (4 новых) и 831 подтверждённое срабатывание на санитайзерах: _intoverflow/bounds/zerodiv/null: 811/20/0/0_. Подробный анализ одного подтверждённого срабатывания целочисленного переполнения, которое мы нашли в результате этой проверки можно посмотреть в этом [issue](https://sourceforge.net/p/freeimage/bugs/347).

Так, у нас всё ещё 398 аварийных заверешений. Давайте запустим Casr для сортировки.


## Сортировка аварийных завершений

_"Beware of an old man in a profession where men usually die young."_

― Geralt of Rivia.

Давайте запустим сортировку аварийных завершений с помощью этой команды:

    $ sydr-fuzz -c load_from_memory_tiff-afl++.toml casr

![casr](https://user-images.githubusercontent.com/38811376/179744377-4142b6fe-f315-441b-9852-e007e8456ed7.png)

Сперва создаются отчёты об аварийных завершениях (.casrep) для каждого крэша. Для этого мы используем фаззинг-цель от AFLplusplus с санитайзерами. Основной компонент отчёта для сортировки - это стек вызовов. Стек вызовов используюется при сравнении аварийных завершений. Следующим шагом идёт дедупликация отчётов с одинаковыми стеками вызовов. После запускается алгоритм кластеризации отчётов. Затем в полученные кластеры к имеющимся отчётам копируются входные данные, а в отчётах обновляется некоторая информация. На последнем этапе для каждого кластеризованного отчёта запускается `caesar`, который используется для получения отчёта на исполняемом файле без санитайзеров. Это может быть полезно в рамках анализа, посмотреть, как происходит аварийное завершение (если оно происходит), в отсутствии cанитайзеров.

![casr-tree](https://user-images.githubusercontent.com/38811376/179744632-5d0b204a-337e-4d13-8ff8-fdc6c723eff8.png)

Дедупликация уменьшила число аварийных завершений с 398 до 9. Затем, последующая кластеризация разложила эти аварийные завершения по 6 кластерам. Давайте посмотрим на какой-нибудь отчёт. Для этого используем `casr-cli`.

    $ casr-cli load_from_memory_tiff-afl++-out/casr/cl2/crash-17492804a7e9699fbbab8e2b92a691b56dde98e6.casrep

![casrep](https://user-images.githubusercontent.com/38811376/179754427-36572205-7d59-4c2c-9f03-7e909e1fec5e.png)

Случилась ошибка сегментации при вызове фунции _memcpy_. Из `caesar` отчёта я понял, что _src_tag_ значение  равно `NULL`, что является причиной аварийного завершения. Выглядит как реальный [баг](https://sourceforge.net/p/freeimage/bugs/349/), отличное попадание!

## Заключение

В этой статье мы узнали как использовать sydr-fuzz с AFLplusplus и применять известные  вещи, такие как: сбор покрытия, предикаты безопасности, сортировка аварийных завершений. Мы нашли нескольно интересных аварийных завершний в проекте [FreeImage](https://sourceforge.net/projects/freeimage/). Подводя итог, комбинирование символьных вычислителей с различными движками фаззинга является достаточно перспективным подходом для поиска новых ошибок. Надеюсь этот небольшой гайд был интересен и полезен вам:).

***

Андрей Федотов