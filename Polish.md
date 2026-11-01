# FAQ — Polski

[English](https://github.com/NightlyRevenger/TataruHelper/wiki/English) · [Русский](https://github.com/NightlyRevenger/TataruHelper/wiki/Russian) · [Українська](https://github.com/NightlyRevenger/TataruHelper/wiki/Ukrainian) · [Español](https://github.com/NightlyRevenger/TataruHelper/wiki/Spanish) · [Català](https://github.com/NightlyRevenger/TataruHelper/wiki/Catalan) · [Polski](https://github.com/NightlyRevenger/TataruHelper/wiki/Polish) · [Português (Brasil)](https://github.com/NightlyRevenger/TataruHelper/wiki/Portuguese,-Brazilian) · [한국어](https://github.com/NightlyRevenger/TataruHelper/wiki/Korean) · [简体中文](https://github.com/NightlyRevenger/TataruHelper/wiki/Chinese-Simplified) · [Italiano](https://github.com/NightlyRevenger/TataruHelper/wiki/Italian)

Jeśli coś nie działa, przejrzyj ten FAQ i [przewodnik](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD) (po angielsku). Jeśli to nie pomoże, zapytaj na [Discordzie](https://discord.gg/bSrpbd9) lub [załóż issue](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose) z archiwum diagnostycznym (**General → Collect diagnostics**).

### Jak działa program? Czy mogę dostać bana?

Zasada jest podobna jak w ACT: program czyta pamięć gry pod znanymi adresami — dziennik czatu dla czatu i okna dialogowe dla fabuły. Nie zmienia gry ani jej plików i nie przechowuje twoich danych. Jest pośrednikiem między grą a wybranym silnikiem tłumaczenia (Google Translate, DeepL itd.). Regulamin Square Enix zabrania ogólnie narzędzi zewnętrznych, ale nie jest znany przypadek wykrycia ani ukarania za coś takiego: korzystanie z programu niewiele różni się od skopiowania linijki, przetłumaczenia jej w przeglądarce i wklejenia odpowiedzi. Niczego jednak nie obiecujemy — używasz go na własne ryzyko.

### Co potrafi tłumaczyć?

Wszystko, co trafia do dziennika czatu, dialogi fabularne w dymkach i napisy w przerywnikach.

### Gdzie to pobrać i czego wymaga?

Pobierz [Setup.exe](https://github.com/NightlyRevenger/TataruHelper/releases/latest/download/Setup.exe). Potrzebny jest 64-bitowy Windows 10 lub 11 i gra w DirectX 11 (klient 64-bitowy). Nie trzeba instalować .NET. Działa z klientem globalnym (EU/NA/JP), także w wersji próbnej.

### Czy działa na Linuksie, macOS, konsolach?

Linux: tak, gdy gra działa w Wine; zobacz [TataruHelper na Linuksie](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md) (po angielsku). macOS, klient 32-bitowy, DirectX 9 i PlayStation: nie.

### Nie mogę zainstalować / antywirus protestuje.

SmartScreen ostrzega przed każdym programem, którego jeszcze nie zna: wybierz **Więcej informacji**, potem **Uruchom mimo to**. Niektóre antywirusy reagują na odczyt pamięci innego programu; dodaj program do wyjątków (leży w `%LocalAppData%\TataruHelper`). Przy błędzie KERNEL32.dll zainstaluj wszystkie oczekujące aktualizacje Windows.

### „Couldn't find FFXIV process”, choć gra działa.

Sprawdź po kolei: gra została uruchomiona przed Tataru Helper (albo przynajmniej działa); Tataru Helper działa jako administrator (sam o to prosi — nie anuluj); gra używa DirectX 11, nie DirectX 9; w grę nie są wstrzyknięte nakładki jak Overwolf czy RivaTuner; w laptopie z dwiema kartami graficznymi gra i program używają tej samej. Nadal nic: zresetuj uprawnienia folderów poleceniem `secedit /configure /cfg %windir%\inf\defltbase.inf /db defltbase.sdb /verbose` w wierszu poleceń jako administrator i uruchom komputer ponownie.

### Status jest dobry, ale nic się nie tłumaczy.

Zobacz [„When nothing is translated”](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD#when-nothing-is-translated) w przewodniku (po angielsku): typy wiadomości czatu w grze, **FF Language**, pola wyboru kanałów, inny silnik.

### Silnik przestał działać.

Darmowe silniki są używane przez ich interfejsy WWW i usługa może przez pewien czas odmawiać żądań, zwłaszcza po wielu z rzędu. Program sam przełącza się wtedy na następny włączony silnik. Możesz poczekać około godziny, uruchomić program ponownie, użyć VPN albo wybrać inny silnik na stronie Translation. Silniki z własnym kluczem (DeepL API, OpenAI i inne) nie mają tego problemu. Jeśli silnik przestał działać u wszystkich, [daj nam znać](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose).

### Gdzie są ustawienia i dziennik? Jak zrobić kopię?

Ustawienia i `Log.txt` są w `%AppData%\TataruHelper`; aby zachować ustawienia, skopiuj stamtąd `UserSettingsNew.json`. Sam program jest w `%LocalAppData%\TataruHelper`. Na Linuksie są w prefiksie Wine gry: [zobacz tutaj](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md#when-something-goes-wrong). **Collect diagnostics** spakuje dziennik za ciebie.

### Jak program się aktualizuje?

Sam: nowe wersje pobierają się w tle i instalują przy ponownym uruchomieniu. **General → Tataru Updates** pokazuje wersję i może sprawdzić od razu. Nie trzeba w tym celu ponownie uruchamiać `Setup.exe`.

### Jak zmienić czcionkę, kolory, skróty klawiszowe?

Czcionka, kolory i zachowanie są na stronie Appearance; skróty na Hotkeys; kolory kanałów czatu na Translation. Wszystko opisano w [przewodniku](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD) (po angielsku). Kombinacji zajętej przez system lub inny program nie da się przypisać, a każdej można użyć tylko raz.

### Mam dwie karty graficzne, Overwolf, RivaTuner lub inną nakładkę.

Wyłącz nakładki w grze. Przy dwóch kartach graficznych wymuś dla gry jedną w panelu sterowania AMD/Nvidia.

### Spada FPS, gdy program działa.

W grze sprawdź, czy „Limit frame rate when client is inactive” jest wyłączone: System Configuration → Display Settings → Frame rate.

### Kwestia tłumaczy się dwa razy, z opóźnieniem lub wcale.

Zaraz po łatce do gry sposób odczytu tekstu może wymagać aktualizacji; śledź ogłoszenia na [Discordzie](https://discord.gg/bSrpbd9). W przeciwnym razie zobacz „nic się nie tłumaczy” wyżej i dołącz archiwum diagnostyczne do zgłoszenia.

### Jak przetłumaczyć własny tekst, by rozmawiać z obcokrajowcami?

Dodaj osobne okno czatu, wybierz w jego filtrze kanał Echo i pisz w grze `/e twój tekst`.

### Czy mogę dodać tłumaczenie do OBS?

Jako osobne źródło jeszcze nie; na razie przechwytuj cały ekran lub okno gry.

### Jak mogę pomóc?

Tłumacz interfejs w [Crowdin](https://crowdin.com/project/tataru-helper), wyślij kod przez [pull request](https://github.com/NightlyRevenger/TataruHelper/blob/master/CONTRIBUTING.md) albo opowiedz o projekcie innym. Pytania i pomysły są mile widziane na [Discordzie](https://discord.gg/bSrpbd9).
