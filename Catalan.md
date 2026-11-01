# FAQ — Català

[English](https://github.com/NightlyRevenger/TataruHelper/wiki/English) · [Русский](https://github.com/NightlyRevenger/TataruHelper/wiki/Russian) · [Українська](https://github.com/NightlyRevenger/TataruHelper/wiki/Ukrainian) · [Español](https://github.com/NightlyRevenger/TataruHelper/wiki/Spanish) · [Català](https://github.com/NightlyRevenger/TataruHelper/wiki/Catalan) · [Polski](https://github.com/NightlyRevenger/TataruHelper/wiki/Polish) · [Português (Brasil)](https://github.com/NightlyRevenger/TataruHelper/wiki/Portuguese,-Brazilian) · [한국어](https://github.com/NightlyRevenger/TataruHelper/wiki/Korean) · [简体中文](https://github.com/NightlyRevenger/TataruHelper/wiki/Chinese-Simplified) · [Italiano](https://github.com/NightlyRevenger/TataruHelper/wiki/Italian)

Si alguna cosa no funciona, repassa aquesta FAQ i la [guia](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD) (en anglès). Si no n'hi ha prou, pregunta a [Discord](https://discord.gg/bSrpbd9) o [obre un issue](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose) amb l'arxiu de diagnòstic (**General → Collect diagnostics**).

### Com funciona l'aplicació? Em poden bloquejar el compte?

El principi és semblant al d'ACT: l'aplicació llegeix la memòria del joc en adreces conegudes, el registre del xat per al xat i els quadres de diàleg per a la història. No modifica el joc ni els seus fitxers, i no desa les teves dades. Fa d'intermediària entre el joc i el motor de traducció que triïs (Google Translate, DeepL, etc.). Les normes de Square Enix prohibeixen en general les eines de tercers, però no es coneix que res així es detecti ni se sancioni: fer-la servir s'assembla molt a copiar una línia, traduir-la al navegador i enganxar la resposta. No podem prometre res; l'uses sota la teva responsabilitat.

### Què pot traduir?

Tot el que arriba al registre del xat, els diàlegs de la història als globus i els subtítols de les escenes.

### On la baixo i què necessita?

Baixa [Setup.exe](https://github.com/NightlyRevenger/TataruHelper/releases/latest/download/Setup.exe). Necessita Windows 10 o 11 de 64 bits i el joc en DirectX 11 (client de 64 bits). No cal instal·lar .NET. Funciona amb el client global (EU/NA/JP), també amb la prova gratuïta.

### Funciona a Linux, macOS o consoles?

Linux: sí, quan el joc s'executa sota Wine; vegeu [TataruHelper a Linux](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md) (en anglès). macOS, el client de 32 bits, DirectX 9 i PlayStation: no.

### No es pot instal·lar / l'antivirus protesta.

SmartScreen avisa de qualsevol programa que encara no coneix: prem **Més informació** i després **Executa igualment**. Alguns antivirus reaccionen al fet que l'aplicació llegeixi la memòria d'un altre programa; afegeix-la a les excepcions (és a `%LocalAppData%\TataruHelper`). Si surt un error de KERNEL32.dll, instal·la totes les actualitzacions pendents de Windows.

### «Couldn't find FFXIV process», però el joc està obert.

Comprova per ordre: que el joc s'hagi iniciat abans que Tataru Helper (o almenys estigui en marxa); que Tataru Helper s'executi com a administrador (ho demana sol; no cancel·lis); que el joc faci servir DirectX 11 i no DirectX 9; que no hi hagi overlays com Overwolf o RivaTuner injectats al joc; que en un portàtil amb dues targetes gràfiques el joc i l'aplicació usin la mateixa. Si continua igual: restableix els permisos de carpetes amb `secedit /configure /cfg %windir%\inf\defltbase.inf /db defltbase.sdb /verbose` en un símbol del sistema com a administrador i reinicia l'equip.

### L'estat és correcte, però no es tradueix res.

Vegeu [«When nothing is translated»](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD#when-nothing-is-translated) a la guia (en anglès): els tipus de missatge de xat al joc, el **FF Language**, les caselles de canals, un altre motor.

### Un motor ha deixat de funcionar.

Els motors gratuïts s'usen mitjançant les seves interfícies web i un servei pot rebutjar peticions durant un temps, sobretot després de moltes seguides. L'aplicació passa aleshores sola al motor activat següent. Pots esperar una hora, reiniciar l'aplicació, fer servir una VPN o triar un altre motor a la pàgina Translation. Els motors amb la teva pròpia clau (DeepL API, OpenAI i altres) no tenen aquest problema. Si un motor falla per a tothom, [avisa'ns](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose).

### On són els ajustos i el registre? Com en faig una còpia?

Els ajustos i `Log.txt` són a `%AppData%\TataruHelper`; per fer còpia dels ajustos, copia'n `UserSettingsNew.json`. El programa és a `%LocalAppData%\TataruHelper`. A Linux són dins del prefix de Wine del joc: [vegeu aquí](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md#when-something-goes-wrong). **Collect diagnostics** empaqueta el registre per tu.

### Com s'actualitza l'aplicació?

Sola: les versions noves es baixen en segon pla i s'instal·len en reiniciar el programa. **General → Tataru Updates** mostra la versió i pot comprovar a l'instant. No cal tornar a executar `Setup.exe`.

### Com canvio la lletra, els colors o les dreceres?

La lletra, els colors i el comportament són a la pàgina Appearance; les dreceres a Hotkeys; els colors dels canals de xat a Translation. Tot és a la [guia](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD) (en anglès). Una combinació usada pel sistema o per un altre programa no es pot assignar, i cadascuna només es pot usar una vegada.

### Tinc dues targetes gràfiques, Overwolf, RivaTuner o un altre overlay.

Desactiva els overlays del joc. Amb dues targetes gràfiques, força l'ús d'una per al joc al tauler de control d'AMD/Nvidia.

### Baixen els FPS amb l'aplicació oberta.

Al joc, comprova que «Limit frame rate when client is inactive» estigui desactivat: System Configuration → Display Settings → Frame rate.

### La línia es tradueix dues vegades, tard o gens.

Just després d'un pedaç del joc pot caldre actualitzar la manera de llegir el text; segueix els anuncis a [Discord](https://discord.gg/bSrpbd9). Si no, mira «no es tradueix res» més amunt i adjunta l'arxiu de diagnòstic en informar.

### Com tradueixo el meu propi text per parlar amb estrangers?

Afegeix una finestra de xat a part, tria el canal Echo al seu filtre i escriu al joc `/e el teu text`.

### Puc posar la traducció a OBS?

Com a font independent encara no; de moment captura tota la pantalla o la finestra del joc.

### Com puc ajudar?

Tradueix la interfície a [Crowdin](https://crowdin.com/project/tataru-helper), envia codi amb un [pull request](https://github.com/NightlyRevenger/TataruHelper/blob/master/CONTRIBUTING.md) o parla del projecte als altres. Les preguntes i les idees són benvingudes a [Discord](https://discord.gg/bSrpbd9).
