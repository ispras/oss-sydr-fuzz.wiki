## Введение

_"Mistakes are also important to me. I don’t cross them out of my life, or memory. And I never blame others for them."_

― Geralt of Rivia.

В этой статье я расскажу как использовать инструмент гибридного фаззинга **sydr-fuzz**, который совмещает в себе приемущества [Sydr](https://arxiv.org/abs/2011.09269) - инструмента динамического символьного выполнения и [AFLplusplus](https://github.com/AFLplusplus/AFLplusplus). Sydr-fuzz также поддерживает другой движок фаззинга: [libFuzzer](https://llvm.org/docs/LibFuzzer.html), вот [гайд](https://github.com/ispras/oss-sydr-fuzz/wiki/Fuzzing-xlnt-project-with-sydr-fuzz-for-fun-and-profit), посвященный фаззингу с помощью sydr-fuzz с движком libFuzzer'а. В этом гайде мы сосредоточимся на подготовке фаззинг-целей для  AFLplusplus и Sydr, гибридном фаззинге, сборе покрытия по коду. Также мы воспользуетмся нашим инструментом сортировки аварийных завершений [Casr](https://arxiv.org/abs/2112.13719), и применим **Sydr** для проверки [предикатов безопасности](https://arxiv.org/abs/2111.05770) с целью поиска интересных ошибок технологиями символьного выполнения.

Как и для предыдущего гайда, найти один проект с открытым исходным кодом для показа всех заявленных возможностей - задача не из лёгких. Мне удалось найти подходящий проект [FreeImage](https://sourceforge.net/projects/freeimage/). Давайте начнём наше путешествие в мир фаззинга вместе с Sydr и AFLplusplus! 


