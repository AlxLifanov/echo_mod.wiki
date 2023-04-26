Эта wiki посвящена изучению межпроцессных коммуникаций в KasperskyOS. Существуют два метода реализации таких соединений - статический и динамический. Оба рассматриваются здесь, один продемонстрирован в виде примера [echo_mod](https://github.com/AlxLifanov/echo_mod), другой - в виде [echo_mod_dyn](https://github.com/AlxLifanov/echo_mod_dyn).

> ⚠️  В цели этой wiki не входит рассмотрение вопросов:
> - общей архитектуры KasperskyOS в целом и Community Edition в частности
> - порядок установки SDK на свой компьютер и подготовки рабочего места
> - устройство стандартного проекта для KasperskyOS
> - функционирование системы сборки CMake в приложении к KasperskyOS SDK
> - построение архитектуры программного решения, кибериммунной или нет
> - детали реализации политик безопасности в KasperskyOS
>
> Первые четыре пункта рассмотрены в [учебном курсе на Stepik.](https://stepik.org/73418?utm_source=github&utm_medium=echo_mod_wiki)
>
> Пятый пункт рассматривается в рамках [курсов по кибериммунитету.](https://t.me/learning_cyberimmunity)
>
> Шестой пункт будет рассматриваться в рамках учебного курса, запланированного к выпуску в 3Q2023.

Эта wiki содержит следующие разделы:

1. [Взаимосвязь структуры классов проекта и запускаемых процессов.](https://github.com/AlxLifanov/echo_mod/wiki/1.-%D0%A1%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D0%BA%D0%BB%D0%B0%D1%81%D1%81%D0%BE%D0%B2-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0-%D0%B8-%D0%B8%D1%85-%D1%8D%D0%BA%D0%B7%D0%B5%D0%BC%D0%BF%D0%BB%D1%8F%D1%80%D0%BE%D0%B2)
2. [Автоматическая генерация методов и структур, необходимых для работы IPC.](https://github.com/AlxLifanov/echo_mod/wiki/2.-%D0%90%D0%B2%D1%82%D0%BE%D0%BC%D0%B0%D1%82%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B0%D1%8F-%D0%B3%D0%B5%D0%BD%D0%B5%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D0%BC%D0%B5%D1%82%D0%BE%D0%B4%D0%BE%D0%B2-%D0%B8-%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80,-%D0%BD%D0%B5%D0%BE%D0%B1%D1%85%D0%BE%D0%B4%D0%B8%D0%BC%D1%8B%D1%85-%D0%B4%D0%BB%D1%8F-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D1%8B-IPC)
3. [Порядок реализации статического соединения клиента и сервера.](https://github.com/AlxLifanov/echo_mod/wiki/3.-%D0%A1%D1%82%D0%B0%D1%82%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%BE%D0%B5-%D1%81%D0%BE%D0%B5%D0%B4%D0%B8%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82%D0%B0-%D0%B8-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%B0)
4. [Порядок реализации динамического соединения клиента и сервера.](https://github.com/AlxLifanov/echo_mod/wiki/4.-%D0%94%D0%B8%D0%BD%D0%B0%D0%BC%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%BE%D0%B5-%D1%81%D0%BE%D0%B5%D0%B4%D0%B8%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82%D0%B0-%D0%B8-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%B0)
5. [Связь реализации коммуникаций с их контролем (т.е. с политиками безопасности).](https://github.com/AlxLifanov/echo_mod/wiki/5.-%D0%A1%D0%B2%D1%8F%D0%B7%D1%8C-%D1%81-%D0%BF%D0%BE%D0%BB%D0%B8%D1%82%D0%B8%D0%BA%D0%B0%D0%BC%D0%B8-%D0%B1%D0%B5%D0%B7%D0%BE%D0%BF%D0%B0%D1%81%D0%BD%D0%BE%D1%81%D1%82%D0%B8-%D1%80%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D1%8F)


Вопросы по KasperskyOS можно задавать [на форуме Kaspersky.](https://kas.pr/kosforum)
