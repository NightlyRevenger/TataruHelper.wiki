# FAQ — Español

[English](https://github.com/NightlyRevenger/TataruHelper/wiki/English) · [Русский](https://github.com/NightlyRevenger/TataruHelper/wiki/Russian) · [Українська](https://github.com/NightlyRevenger/TataruHelper/wiki/Ukrainian) · [Español](https://github.com/NightlyRevenger/TataruHelper/wiki/Spanish) · [Català](https://github.com/NightlyRevenger/TataruHelper/wiki/Catalan) · [Polski](https://github.com/NightlyRevenger/TataruHelper/wiki/Polish) · [Português (Brasil)](https://github.com/NightlyRevenger/TataruHelper/wiki/Portuguese,-Brazilian) · [한국어](https://github.com/NightlyRevenger/TataruHelper/wiki/Korean) · [简体中文](https://github.com/NightlyRevenger/TataruHelper/wiki/Chinese-Simplified) · [Italiano](https://github.com/NightlyRevenger/TataruHelper/wiki/Italian)

Si algo no funciona, repasa esta FAQ y la [guía](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD) (en inglés). Si no basta, pregunta en [Discord](https://discord.gg/bSrpbd9) o [abre un issue](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose) con el archivo de diagnóstico (**General → Collect diagnostics**).

### ¿Cómo funciona la aplicación? ¿Pueden banearme?

El principio es parecido al de ACT: la aplicación lee la memoria del juego en direcciones conocidas, el registro del chat para el chat y los cuadros de diálogo para la historia. No modifica el juego ni sus archivos, y no guarda tus datos. Hace de intermediaria entre el juego y el motor de traducción que elijas (Google Translate, DeepL, etc.). Las normas de Square Enix prohíben en general las herramientas de terceros, pero no se conoce que algo así se detecte ni se castigue: usarla se parece mucho a copiar una línea, traducirla en el navegador y pegar la respuesta. No podemos prometer nada; la usas bajo tu responsabilidad.

### ¿Qué puede traducir?

Todo lo que llega al registro del chat, los diálogos de la historia en los bocadillos y los subtítulos de las escenas.

### ¿Dónde la descargo y qué necesita?

Descarga [Setup.exe](https://github.com/NightlyRevenger/TataruHelper/releases/latest/download/Setup.exe). Necesita Windows 10 u 11 de 64 bits y el juego en DirectX 11 (cliente de 64 bits). No hay que instalar .NET. Funciona con el cliente global (EU/NA/JP), también con la prueba gratuita.

### ¿Funciona en Linux, macOS o consolas?

Linux: sí, cuando el juego se ejecuta bajo Wine; véase [TataruHelper en Linux](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md) (en inglés). macOS, el cliente de 32 bits, DirectX 9 y PlayStation: no.

### No puedo instalarla / el antivirus protesta.

SmartScreen avisa de cualquier programa que aún no conoce: pulsa **Más información** y luego **Ejecutar de todas formas**. Algunos antivirus reaccionan a que la aplicación lea la memoria de otro programa; añádela a las excepciones (está en `%LocalAppData%\TataruHelper`). Si aparece un error de KERNEL32.dll, instala todas las actualizaciones pendientes de Windows.

### «Couldn't find FFXIV process», pero el juego está abierto.

Comprueba por orden: que el juego se haya iniciado antes que Tataru Helper (o al menos esté en marcha); que Tataru Helper se ejecute como administrador (lo pide solo; no canceles); que el juego use DirectX 11 y no DirectX 9; que no haya overlays como Overwolf o RivaTuner inyectados en el juego; que en un portátil con dos tarjetas gráficas el juego y la aplicación usen la misma. Si sigue igual: restablece los permisos de carpetas con `secedit /configure /cfg %windir%\inf\defltbase.inf /db defltbase.sdb /verbose` en un símbolo del sistema como administrador y reinicia el equipo.

### El estado es correcto, pero no se traduce nada.

Véase [«When nothing is translated»](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD#when-nothing-is-translated) en la guía (en inglés): los tipos de mensaje de chat en el juego, el **FF Language**, las casillas de canales, otro motor.

### Un motor dejó de funcionar.

Los motores gratuitos se usan a través de sus interfaces web y un servicio puede rechazar peticiones durante un tiempo, sobre todo tras muchas seguidas. La aplicación pasa entonces sola al siguiente motor activado. Puedes esperar una hora, reiniciar la aplicación, usar una VPN o elegir otro motor en la página Translation. Los motores con tu propia clave (DeepL API, OpenAI y otros) no tienen este problema. Si un motor falla para todos, [avísanos](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose).

### ¿Dónde están los ajustes y el registro? ¿Cómo hago una copia?

Los ajustes y `Log.txt` están en `%AppData%\TataruHelper`; para copiar tus ajustes, copia de ahí `UserSettingsNew.json`. El programa está en `%LocalAppData%\TataruHelper`. En Linux están dentro del prefijo de Wine del juego: [véase aquí](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md#when-something-goes-wrong). **Collect diagnostics** empaqueta el registro por ti.

### ¿Cómo se actualiza la aplicación?

Sola: las versiones nuevas se descargan en segundo plano y se instalan al reiniciar el programa. **General → Tataru Updates** muestra la versión y puede comprobar al momento. No hace falta ejecutar `Setup.exe` otra vez.

### ¿Cómo cambio la fuente, los colores o los atajos?

La fuente, los colores y el comportamiento están en la página Appearance; los atajos en Hotkeys; los colores de los canales de chat en Translation. Todo está en la [guía](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD) (en inglés). Una combinación usada por el sistema u otro programa no se puede asignar, y cada una solo se puede usar una vez.

### Tengo dos tarjetas gráficas, Overwolf, RivaTuner u otro overlay.

Desactiva los overlays del juego. Con dos tarjetas gráficas, fuerza el uso de una para el juego en el panel de control de AMD/Nvidia.

### Bajan los FPS con la aplicación abierta.

En el juego, comprueba que «Limit frame rate when client is inactive» esté desactivado: System Configuration → Display Settings → Frame rate.

### La línea se traduce dos veces, tarde o nada.

Justo después de un parche del juego puede hacer falta actualizar la forma de leer el texto; sigue los anuncios en [Discord](https://discord.gg/bSrpbd9). Si no, mira «no se traduce nada» arriba y adjunta el archivo de diagnóstico al informar.

### ¿Cómo traduzco mi propio texto para hablar con extranjeros?

Añade una ventana de chat aparte, elige el canal Echo en su filtro y escribe en el juego `/e tu texto`.

### ¿Puedo poner la traducción en OBS?

Como fuente independiente todavía no; de momento captura toda la pantalla o la ventana del juego.

### ¿Cómo puedo ayudar?

Traduce la interfaz en [Crowdin](https://crowdin.com/project/tataru-helper), envía código con un [pull request](https://github.com/NightlyRevenger/TataruHelper/blob/master/CONTRIBUTING.md) o habla del proyecto a otros. Las preguntas y las ideas son bienvenidas en [Discord](https://discord.gg/bSrpbd9).
