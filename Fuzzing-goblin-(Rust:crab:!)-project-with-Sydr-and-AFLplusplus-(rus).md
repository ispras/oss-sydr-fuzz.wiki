## Введение

Из этой статьи вы узнаете о том, как применять инструмент гибридного фаззинга **sydr-fuzz** для фаззинга проектов написанных на языке Rust :crab:. Sydr-fuzz совмещает в себе преимущества [Sydr](https://arxiv.org/abs/2011.09269) (инструмента динамического символьного выполнения) и [AFLplusplus](https://github.com/AFLplusplus/AFLplusplus). Sydr-fuzz также поддерживает другой движок фаззинга: [libFuzzer](https://llvm.org/docs/LibFuzzer.html).В этом гайде мы сосредоточимся на подготовке фаззинг-целей для  AFLplusplus,Sydr, libFuzzer, а также для сбора покрытия по исходному коду. Мы проведём гибридный фаззинг, собирём покрытие по исходному коду. Мы воспользуемся нашим инструментом сортировки аварийных завершений [сasr](https://github.com/ispras/casr), и применим **Sydr** для проверки [предикатов безопасности](https://arxiv.org/abs/2111.05770) с целью поиска интересных ошибок технологиями символьного выполнения. Конечно, мы уделим особое внимание тому, что наш проект написан на языке Rust :crab: во время нашего исследования!

## Подготовка фаззинг-целей

[Goblin](https://github.com/m4b/goblin) &ndash это отличная библиотека для парсинга различных исполняемых форматов файлов. перед тем, как я начну свой рассказ, уже существует подготовленный для сборки docker [контрейнер](https://github.com/ispras/oss-sydr-fuzz/tree/master/projects/goblin) с необходимым окружением для фаззинга: цели для AFl++, Sydr, libFuzzer и сбора покрытия. Далее, мы будем использовать этот контейнер с небольшими модификациями.

Нам повезло, в goblin уже есть фаззинг-цели под libFuzzer. Фаззинг rust крэйтов libFuzzer'ом часто производят с помощью [cargo fuzz](https://github.com/rust-fuzz/cargo-fuzz). Вы можете изучить как использовать cargo fuzz из следующих ресурсов: [Rust Fuzz Book](https://rust-fuzz.github.io/book/cargo-fuzz.html). Сборка фаззинг-целей для libFuzzer'а осуществляется с помощью простой команды: `cargo fuzz build -O`. И вот, настало время моего первого совета. При сборке фаззинг цели используйте следующий флаг: `RUSTFLAGS="-C panic=abort" cargo fuzz build -O`. Исходя из [документации](https://doc.rust-lang.org/book/ch09-01-unrecoverable-errors-with-panic.html), `panic=abort` позволит нам не тратить время на раскрутку стека на каждом аварийном завершении и позволит собрать более аккуратные и компактные стэктрейсы для дальнейшего анализа с помощью [casr](https://github.com/ispras/casr).

Хорошо, но мы собирались использовать AFL++ для фаззинга. Для этих целей есть [cargo afl](https://github.com/rust-fuzz/afl.rs). Вы также можете ознакомиться с его использованием из [Rust Fuzz Book](https://rust-fuzz.github.io/book/afl.html). Сейчас нам необходимо собрать фаззинг-цели для AFL++ основываясь на готовых целях для libFuzzer. Это просто. Вот пример фаззинг цели для [parse](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/goblin/fuzz-afl/fuzz_targets/afl_parse.rs) для AFL++.

```rust
#[macro_use]
extern crate afl;

fn main() {
    fuzz!(|data: &[u8]| {
        let _ = goblin::Object::parse(data);
    });
}
```
Как и для libFuzzer'а мы собираем цель с флагом `-C panic=abort` с помощью следующей команды: `RUSTFLAGS="-C panic=abort" cargo afl build --release`. 

Теперь передейдём к сборки цели для Sydr. Тут тоже всё легко. Вот пример цели [parse](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/goblin/sydr_parse.rs) для Sydr.

```rust
extern crate goblin;

use std::env;
use std::fs::File;
use std::io::Read;

fn main() -> std::io::Result<()> {
    let args: Vec<String> = env::args().collect();
    if args.len() >= 2 {
        let filename = &args[1];
        let mut f = File::open(filename).expect("no file found");
        let metadata = std::fs::metadata(filename).expect("unable to read metadata");
        let mut data = vec![0; metadata.len() as usize];
        f.read(&mut data).expect("buffer overflow");
        let _ = goblin::Object::parse(&data);
    }

    Ok(())
}
```
Нам просто нужно прочитать входной файл как вектор u8 и передать его функции `parse`. Собираем с помощью команды: `RUSTFLAGS="-C panic=abort" cargo build --release`. Также, хочу отметить, что мы собираем релизную сборку, но хотим, чтобы поверки целочисленного переполнения `overflow-checks` были включены. Это очень полезно для символьного выполнения, т.к. эти проверки представляют собой условные переходы, которые могут быть инвертированы в процессе исследования путей символьным вычислителем, что позволит обнаружить ошибку. Вот пример [Cargo.toml](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/goblin/build-config/Cargo.toml), но это также можно сделать и с помощью RUSTFLAGS.

```toml
[profile.release]
debug = true
panic = 'abort'
overflow-checks = true
```
И наконец, сборка цели для покрытия по исходному коду. Для этого мы будем использовать цель под Sydr и следующую команду сборки: `RUSTFLAGS="-C instrument-coverage" cargo build`.

Отлично, мы изучили, как подготовить все необходимые исполняемые файлы. Давайте собирём докер контейнер с окружением для фаззинга, используя следующие [инструкции](https://github.com/ispras/oss-sydr-fuzz/tree/master/projects/goblin). Перед тем, как мы начнём сборку давайте поменяем версию goblin на коммит по старше в [Dockerfile](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/goblin/Dockerfile#L31) (например: `git checkout 59ec2f3c57c53aa828b6a4cb4730d1efe3e43a05`). Goblin &ndash это хорошая библиотека, где новые найденные фаззингом аварийные завершения быстро исправляются, поэтому эти изменения помогут нам гарантированно что-то найти.

## Фаззинг
 
Мы собираемся начать гибридный фаззинг с помощью sydr-fuzz, используя Sydr & AFL++. Я немного поправил [parse-afl++.toml](https://github.com/ispras/oss-sydr-fuzz/blob/master/projects/goblin/parse.toml).

```toml
exit-on-time = 3600

[sydr]
target = "/sydr_parse @@"
jobs = 2

[aflplusplus]
target = "/afl_parse"
args = "-i /corpus"
jobs = 4

[cov]
target = "/cov_parse @@"
```
Давайте взглядем на эти изменения:

*exit-on-time* - опциональный параметр, принимающий время в секундах. Если в течение этого времени (1 час в нашем случае) покрытие не увеличилось, то фаззинг завершается автоматически.

Я указал два экземпляра Sydr и 4 экземпляра AFL++. Настало время начать фаззинг:

    # sydr-fuzz -c parse-afl++.toml run

После нескольких минут фаззинга, я заметил, что AFL++ и сам Sydr начали находить аварийные завершения. Давайте дождёмся конца фаззинга.
![sydr-crashes-found](https://user-images.githubusercontent.com/38811376/211544741-8c22f0cf-be80-46a1-ad86-8f56fbf59324.png)

После 17 часов фаззинг завершился и мы нашли 2 таймаута и 559 аварийных завершений!
![goblin-fuzz-end](https://user-images.githubusercontent.com/38811376/211545228-7ccc52c0-d1f7-4ebd-af36-0cdc24751587.png)

Я знаю, вам хочется скорее применить [casr](https://github.com/ispras/casr) для анализа аварийных завершений:).
_"Now don't be hasty, Master Meriadoc." (c) Treebeard_.

Давайте сперва минимизируем выходной корпус:

    # sydr-fuzz -c parse-afl++.toml cmin

![goblin-cmin](https://user-images.githubusercontent.com/38811376/211545931-18b7ea56-ee2f-4e89-99a8-4969f588b2a9.png)

`afl-cmin` сократил количество файлов в корпусе с 14994 до 1982. Отличный результат. Давайте собирём покрытие по исходному коду и применим предикаты безопасности перед анализом аварийных заверешений.

## Покрытие