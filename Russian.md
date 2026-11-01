# FAQ — Русский

[English](https://github.com/NightlyRevenger/TataruHelper/wiki/English) · [Русский](https://github.com/NightlyRevenger/TataruHelper/wiki/Russian) · [Українська](https://github.com/NightlyRevenger/TataruHelper/wiki/Ukrainian) · [Español](https://github.com/NightlyRevenger/TataruHelper/wiki/Spanish) · [Català](https://github.com/NightlyRevenger/TataruHelper/wiki/Catalan) · [Polski](https://github.com/NightlyRevenger/TataruHelper/wiki/Polish) · [Português (Brasil)](https://github.com/NightlyRevenger/TataruHelper/wiki/Portuguese,-Brazilian) · [한국어](https://github.com/NightlyRevenger/TataruHelper/wiki/Korean) · [简体中文](https://github.com/NightlyRevenger/TataruHelper/wiki/Chinese-Simplified) · [Italiano](https://github.com/NightlyRevenger/TataruHelper/wiki/Italian)

Если что-то не работает, пройдите по этому FAQ и [руководству](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/GuideRU.MD). Если не помогло, спросите в [Discord](https://discord.gg/bSrpbd9) или [создайте issue](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose), приложив архив диагностики (**Основные настройки → Собрать диагностику**).

### Как работает программа? Могут ли забанить?

Принцип похож на ACT: программа читает память игры по известным адресам — журнал чата для чата и диалоговые окна для сюжета. Она не меняет игру и её файлы и не хранит ваши данные. Она посредник между игрой и выбранным вами сервисом перевода (Google Translate, DeepL и другие). Правила Square Enix вообще запрещают сторонние программы, но чтобы такое определяли или наказывали, не известно: пользоваться программой почти то же самое, что скопировать строку, перевести её в браузере и вставить ответ. Обещать мы ничего не можем — вы используете её на свой риск.

### Что она переводит?

Всё, что попадает в журнал чата, диалоги сюжета в облачках и субтитры катсцен.

### Где скачать и что нужно?

Скачайте [Setup.exe](https://github.com/NightlyRevenger/TataruHelper/releases/latest/download/Setup.exe). Нужны 64-разрядная Windows 10 или 11 и игра в режиме DirectX 11 (64-разрядный клиент). Ставить .NET не нужно. Работает с глобальным клиентом (EU/NA/JP), в том числе на пробной версии.

### Работает ли на Linux, macOS, консолях?

Linux — да, если игра запущена под Wine; см. [TataruHelper на Linux](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/LinuxRU.md). macOS, 32-разрядный клиент, DirectX 9 и PlayStation — нет.

### Не устанавливается / ругается антивирус.

SmartScreen в Windows предупреждает о любой ещё не известной ему программе: нажмите **Подробнее**, затем **Выполнить в любом случае**. Некоторые антивирусы реагируют на чтение памяти чужого процесса — добавьте программу в исключения (она лежит в `%LocalAppData%\TataruHelper`). При ошибке KERNEL32.dll установите все ожидающие обновления Windows.

### «Couldn't find FFXIV process», хотя игра запущена.

Проверьте по порядку: игра запущена раньше Tataru Helper (или хотя бы работает); Tataru Helper запущен от имени администратора (он просит сам — не отменяйте); игра идёт в DirectX 11, не в DirectX 9; в игру не внедрены оверлеи вроде Overwolf или RivaTuner; на ноутбуке с двумя видеокартами игра и программа используют одну и ту же. Если всё равно нет: сбросьте права папок командой `secedit /configure /cfg %windir%\inf\defltbase.inf /db defltbase.sdb /verbose` в командной строке от имени администратора и перезагрузите компьютер.

### Статус в порядке, но ничего не переводится.

Смотрите [«Если ничего не переводится»](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/GuideRU.MD#если-ничего-не-переводится) в руководстве: типы сообщений чата в игре, **Язык игры**, галочки каналов, другой сервис.

### Сервис перестал работать.

Бесплатные сервисы используются через их веб-интерфейсы, и сервис может на время отказывать, особенно после множества запросов подряд. Тогда программа сама переключается на следующий включённый сервис. Можно подождать около часа, перезапустить программу, включить VPN или выбрать другой сервис на странице «Перевод». Сервисы с вашим ключом (DeepL API, OpenAI и другие) такой проблемы не имеют. Если сервис сломался у всех, [сообщите нам](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose).

### Где настройки и журнал? Как сделать резервную копию?

Настройки и `Log.txt` лежат в `%AppData%\TataruHelper`; чтобы сохранить настройки, скопируйте оттуда `UserSettingsNew.json`. Сама программа — в `%LocalAppData%\TataruHelper`. На Linux они внутри префикса Wine игры: [см. здесь](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/LinuxRU.md). Кнопка **Собрать диагностику** упакует журнал за вас.

### Как обновляется программа?

Сама: новые версии скачиваются в фоне и ставятся при перезапуске. **Основные настройки → Обновления** показывает версию и может проверить сразу. Для этого не нужно снова запускать `Setup.exe`.

### Как изменить шрифт, цвета, горячие клавиши?

Шрифт, цвета и поведение — на странице «Внешний вид»; горячие клавиши — на странице «Горячие клавиши»; цвета каналов чата — на «Перевод». Всё описано в [руководстве](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/GuideRU.MD). Сочетание, занятое системой или другой программой, назначить нельзя, и одно сочетание нельзя использовать дважды.

### У меня две видеокарты, Overwolf, RivaTuner или другой оверлей.

Отключите игровые оверлеи. При двух видеокартах задайте игре одну в панели управления AMD/Nvidia.

### Падает FPS, когда работает программа.

В игре проверьте, что «Limit frame rate when client is inactive» выключено: System Configuration → Display Settings → Frame rate.

### Реплика переведена дважды, с опозданием или совсем не переведена.

Сразу после патча игры способ чтения текста может потребовать обновления; следите за объявлениями в [Discord](https://discord.gg/bSrpbd9). Иначе см. «ничего не переводится» выше и приложите архив диагностики к сообщению.

### Как переводить свой текст, чтобы общаться с иностранцами?

Добавьте отдельное окно чата, выберите в его фильтре канал Echo и пишите в игре `/e ваш текст`.

### Можно ли вывести перевод в OBS?

Отдельным источником пока нет; захватывайте весь экран или окно игры.

### Как помочь?

Переводите интерфейс в [Crowdin](https://crowdin.com/project/tataru-helper), присылайте код через [pull request](https://github.com/NightlyRevenger/TataruHelper/blob/master/CONTRIBUTING.md) или расскажите о проекте другим. Вопросы и идеи — в [Discord](https://discord.gg/bSrpbd9).
