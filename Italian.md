# FAQ — Italiano

[English](https://github.com/NightlyRevenger/TataruHelper/wiki/English) · [Русский](https://github.com/NightlyRevenger/TataruHelper/wiki/Russian) · [Українська](https://github.com/NightlyRevenger/TataruHelper/wiki/Ukrainian) · [Español](https://github.com/NightlyRevenger/TataruHelper/wiki/Spanish) · [Català](https://github.com/NightlyRevenger/TataruHelper/wiki/Catalan) · [Polski](https://github.com/NightlyRevenger/TataruHelper/wiki/Polish) · [Português (Brasil)](https://github.com/NightlyRevenger/TataruHelper/wiki/Portuguese,-Brazilian) · [한국어](https://github.com/NightlyRevenger/TataruHelper/wiki/Korean) · [简体中文](https://github.com/NightlyRevenger/TataruHelper/wiki/Chinese-Simplified) · [Italiano](https://github.com/NightlyRevenger/TataruHelper/wiki/Italian)

Se qualcosa non funziona, leggi questa FAQ e la [guida](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD) (in inglese). Se non basta, chiedi su [Discord](https://discord.gg/bSrpbd9) o [apri una issue](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose) con l'archivio di diagnostica (**General → Collect diagnostics**).

### Come funziona l'applicazione? Posso essere bannato?

Il principio è simile a quello di ACT: l'applicazione legge la memoria del gioco a indirizzi noti, il registro della chat per la chat e le finestre di dialogo per la storia. Non modifica il gioco né i suoi file e non conserva i tuoi dati. Fa da intermediaria tra il gioco e il motore di traduzione scelto (Google Translate, DeepL, ecc.). Le regole di Square Enix vietano in generale gli strumenti di terze parti, ma non risulta che qualcosa del genere venga rilevato o punito: usarla non è molto diverso dal copiare una riga, tradurla nel browser e incollare la risposta. Non possiamo però promettere nulla; la usi a tuo rischio.

### Cosa traduce?

Tutto ciò che arriva nel registro della chat, i dialoghi della storia nelle nuvolette e i sottotitoli delle scene.

### Dove la scarico e cosa serve?

Scarica [Setup.exe](https://github.com/NightlyRevenger/TataruHelper/releases/latest/download/Setup.exe). Servono Windows 10 o 11 a 64 bit e il gioco in DirectX 11 (client a 64 bit). Non occorre installare .NET. Funziona con il client globale (EU/NA/JP), anche con la prova gratuita.

### Funziona su Linux, macOS, console?

Linux: sì, quando il gioco gira sotto Wine; vedi [TataruHelper su Linux](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md) (in inglese). macOS, client a 32 bit, DirectX 9 e PlayStation: no.

### Non riesco a installarla / l'antivirus protesta.

SmartScreen avvisa per ogni programma che ancora non conosce: premi **Ulteriori informazioni**, poi **Esegui comunque**. Alcuni antivirus reagiscono alla lettura della memoria di un altro programma; aggiungi l'applicazione alle eccezioni (si trova in `%LocalAppData%\TataruHelper`). In caso di errore KERNEL32.dll, installa tutti gli aggiornamenti di Windows in sospeso.

### «Couldn't find FFXIV process», ma il gioco è in esecuzione.

Controlla in ordine: il gioco è stato avviato prima di Tataru Helper (o almeno è in esecuzione); Tataru Helper è eseguito come amministratore (lo chiede da solo; non annullare); il gioco usa DirectX 11, non DirectX 9; nessun overlay come Overwolf o RivaTuner è iniettato nel gioco; su un portatile con due schede video gioco e applicazione usano la stessa. Se ancora nulla: reimposta i permessi delle cartelle con `secedit /configure /cfg %windir%\inf\defltbase.inf /db defltbase.sdb /verbose` in un prompt dei comandi come amministratore e riavvia il computer.

### Lo stato è a posto, ma non viene tradotto nulla.

Vedi [«When nothing is translated»](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD#when-nothing-is-translated) nella guida (in inglese): i tipi di messaggio della chat nel gioco, il **FF Language**, le caselle dei canali, un altro motore.

### Un motore ha smesso di funzionare.

I motori gratuiti sono usati tramite le loro interfacce web e un servizio può rifiutare le richieste per un po', soprattutto dopo molte di seguito. L'applicazione passa allora da sola al motore successivo attivo. Puoi aspettare circa un'ora, riavviare l'applicazione, usare una VPN o scegliere un altro motore nella pagina Translation. I motori con chiave propria (DeepL API, OpenAI e altri) non hanno questo problema. Se un motore si rompe per tutti, [segnalacelo](https://github.com/NightlyRevenger/TataruHelper/issues/new/choose).

### Dove sono le impostazioni e il registro? Come faccio un backup?

Le impostazioni e `Log.txt` sono in `%AppData%\TataruHelper`; per salvare le impostazioni copia da lì `UserSettingsNew.json`. Il programma è in `%LocalAppData%\TataruHelper`. Su Linux sono nel prefisso Wine del gioco: [vedi qui](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Linux.md#when-something-goes-wrong). **Collect diagnostics** impacchetta il registro per te.

### Come si aggiorna l'applicazione?

Da sola: le nuove versioni si scaricano in background e si installano al riavvio del programma. **General → Tataru Updates** mostra la versione e può controllare subito. Non serve rilanciare `Setup.exe`.

### Come cambio carattere, colori o scorciatoie?

Carattere, colori e comportamento sono nella pagina Appearance; le scorciatoie in Hotkeys; i colori dei canali della chat in Translation. Tutto è nella [guida](https://github.com/NightlyRevenger/TataruHelper/blob/master/Documents/Guide.MD) (in inglese). Una combinazione usata dal sistema o da un altro programma non si può assegnare, e ognuna si può usare una sola volta.

### Ho due schede video, Overwolf, RivaTuner o un altro overlay.

Disattiva gli overlay del gioco. Con due schede video, forza l'uso di una per il gioco nel pannello di controllo AMD/Nvidia.

### Gli FPS calano con l'applicazione attiva.

Nel gioco controlla che «Limit frame rate when client is inactive» sia disattivato: System Configuration → Display Settings → Frame rate.

### La battuta viene tradotta due volte, in ritardo o per niente.

Subito dopo una patch del gioco il modo di leggere il testo può richiedere un aggiornamento; segui gli annunci su [Discord](https://discord.gg/bSrpbd9). Altrimenti vedi «non viene tradotto nulla» sopra e allega l'archivio di diagnostica alla segnalazione.

### Come traduco il mio testo per parlare con gli stranieri?

Aggiungi una finestra di chat separata, scegli il canale Echo nel suo filtro e scrivi nel gioco `/e il tuo testo`.

### Posso mettere la traduzione in OBS?

Come sorgente separata non ancora; per ora cattura l'intero schermo o la finestra del gioco.

### Come posso aiutare?

Traduci l'interfaccia su [Crowdin](https://crowdin.com/project/tataru-helper), invia codice con una [pull request](https://github.com/NightlyRevenger/TataruHelper/blob/master/CONTRIBUTING.md) o parla del progetto ad altri. Domande e idee sono benvenute su [Discord](https://discord.gg/bSrpbd9).
