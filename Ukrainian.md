# FAQ — Українська

[English](https://github.com/NightlyRevenger/TataruHelper/wiki/English) · [Русский](https://github.com/NightlyRevenger/TataruHelper/wiki/Russian) · [Українська](https://github.com/NightlyRevenger/TataruHelper/wiki/Ukrainian) · [Español](https://github.com/NightlyRevenger/TataruHelper/wiki/Spanish) · [Català](https://github.com/NightlyRevenger/TataruHelper/wiki/Catalan) · [Polski](https://github.com/NightlyRevenger/TataruHelper/wiki/Polish) · [Português (Brasil)](https://github.com/NightlyRevenger/TataruHelper/wiki/Portuguese,-Brazilian) · [한국어](https://github.com/NightlyRevenger/TataruHelper/wiki/Korean) · [简体中文](https://github.com/NightlyRevenger/TataruHelper/wiki/Chinese-Simplified) · [Italiano](https://github.com/NightlyRevenger/TataruHelper/wiki/Italian)

Якщо щось не працює, пройдіть цей FAQ і [посібник](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD) (англійською). Якщо не допомогло, запитайте в [Discord](https://discord.gg/bSrpbd9) або [створіть issue](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose), додавши архів діагностики (**General → Collect diagnostics**).

### Як працює програма? Чи можуть забанити?

Принцип схожий на ACT: програма читає пам’ять гри за відомими адресами — журнал чату для чату й діалогові вікна для сюжету. Вона не змінює гру та її файли й не зберігає ваші дані. Це посередник між грою та обраним вами сервісом перекладу (Google Translate, DeepL та інші). Правила Square Enix взагалі забороняють сторонні програми, але про виявлення чи покарання за таке не відомо: користуватися програмою майже те саме, що скопіювати рядок, перекласти в браузері й вставити відповідь. Обіцяти ми нічого не можемо — ви користуєтеся нею на власний ризик.

### Що вона перекладає?

Усе, що потрапляє в журнал чату, діалоги сюжету в хмаринках і субтитри відеосцен.

### Де завантажити і що потрібно?

Завантажте [Setup.exe](https://github.com/NightlyRevenger/TataruHelper/releases/latest/download/Setup.exe). Потрібні 64-розрядна Windows 10 або 11 і гра в режимі DirectX 11 (64-розрядний клієнт). Встановлювати .NET не треба. Працює з глобальним клієнтом (EU/NA/JP), зокрема на пробній версії.

### Чи працює на Linux, macOS, консолях?

Linux — так, якщо гру запущено під Wine; див. [TataruHelper на Linux](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md) (англійською). macOS, 32-розрядний клієнт, DirectX 9 і PlayStation — ні.

### Не встановлюється / лається антивірус.

SmartScreen у Windows попереджає про будь-яку ще невідому програму: натисніть **Докладніше**, потім **Усе одно виконати**. Деякі антивіруси реагують на читання пам’яті чужого процесу — додайте програму у винятки (вона лежить у `%LocalAppData%\TataruHelper`). У разі помилки KERNEL32.dll встановіть усі очікувані оновлення Windows.

### «Couldn't find FFXIV process», хоча гру запущено.

Перевірте по черзі: гру запущено раніше за Tataru Helper (або принаймні вона працює); Tataru Helper запущено від імені адміністратора (він просить сам — не скасовуйте); гра працює в DirectX 11, а не в DirectX 9; у гру не вбудовано оверлеї на кшталт Overwolf чи RivaTuner; на ноутбуці з двома відеокартами гра й програма використовують одну. Якщо все одно ні: скиньте права папок командою `secedit /configure /cfg %windir%\inf\defltbase.inf /db defltbase.sdb /verbose` у командному рядку від імені адміністратора й перезавантажте комп’ютер.

### Статус у порядку, але нічого не перекладається.

Див. [«When nothing is translated»](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD#when-nothing-is-translated) у посібнику (англійською): типи повідомлень чату в грі, **FF Language**, прапорці каналів, інший рушій.

### Сервіс перестав працювати.

Безкоштовні сервіси використовуються через їхні вебінтерфейси, і сервіс може тимчасово відмовляти, особливо після багатьох запитів поспіль. Тоді програма сама перемикається на наступний увімкнений сервіс. Можна зачекати близько години, перезапустити програму, увімкнути VPN або вибрати інший сервіс на сторінці Translation. Сервіси з вашим ключем (DeepL API, OpenAI та інші) цієї проблеми не мають. Якщо сервіс зламався в усіх, [повідомте нам](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose).

### Де налаштування та журнал? Як зробити резервну копію?

Налаштування та `Log.txt` лежать у `%AppData%\TataruHelper`; щоб зберегти налаштування, скопіюйте звідти `UserSettingsNew.json`. Сама програма — у `%LocalAppData%\TataruHelper`. На Linux вони всередині префікса Wine гри: [див. тут](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md#when-something-goes-wrong). Кнопка **Collect diagnostics** упакує журнал за вас.

### Як оновлюється програма?

Сама: нові версії завантажуються у фоні й встановлюються під час перезапуску. **General → Tataru Updates** показує версію й може перевірити одразу. Для цього не потрібно знову запускати `Setup.exe`.

### Як змінити шрифт, кольори, гарячі клавіші?

Шрифт, кольори й поведінка — на сторінці Appearance; гарячі клавіші — на Hotkeys; кольори каналів чату — на Translation. Усе описано в [посібнику](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD) (англійською). Поєднання, зайняте системою чи іншою програмою, призначити не можна, і одне поєднання не можна використати двічі.

### У мене дві відеокарти, Overwolf, RivaTuner чи інший оверлей.

Вимкніть ігрові оверлеї. За двох відеокарт задайте грі одну в панелі керування AMD/Nvidia.

### Падає FPS, коли працює програма.

У грі перевірте, що «Limit frame rate when client is inactive» вимкнено: System Configuration → Display Settings → Frame rate.

### Репліку перекладено двічі, із запізненням або зовсім не перекладено.

Одразу після патча гри спосіб читання тексту може потребувати оновлення; стежте за оголошеннями в [Discord](https://discord.gg/bSrpbd9). Інакше див. «нічого не перекладається» вище й додайте архів діагностики до повідомлення.

### Як перекладати власний текст, щоб спілкуватися з іноземцями?

Додайте окреме вікно чату, виберіть у його фільтрі канал Echo й пишіть у грі `/e ваш текст`.

### Чи можна вивести переклад в OBS?

Окремим джерелом поки що ні; захоплюйте весь екран або вікно гри.

### Як допомогти?

Перекладайте інтерфейс у [Crowdin](https://crowdin.com/project/tataru-helper), надсилайте код через [pull request](https://github.com/NightlyRevenger/TataruHelper/blob/master/CONTRIBUTING.md) або розкажіть про проєкт іншим. Питання та ідеї — у [Discord](https://discord.gg/bSrpbd9).
