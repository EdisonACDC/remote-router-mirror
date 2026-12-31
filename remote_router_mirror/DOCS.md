# Remote Router Mirror

[Italiano](#italiano) · [English](#english) · [Deutsch](#deutsch)

## Italiano

> **Si installa e si sblocca solo da [Remote Dongle Mirror](https://github.com/EdisonACDC/sonoff-dongle-panel), con una
> donazione di 5 euro.** Installata a mano resta bloccata, e intanto ha scaricato circa 200 MB e ne occupa circa 730. Dona su
> <https://ko-fi.com/edisonacdc>, poi in Remote Dongle Mirror premi **Ho già donato**, scegli Remote Router Mirror e chiedi il codice.

**Sperimentale. Provata dal vero solo su FRITZ!Box 7590 AX.**

La pagina del tuo modem o router dentro Home Assistant, anche da remoto e dal telefono. Un piccolo browser
(Chromium) gira nell'app e tu ne vedi le immagini.

> **Una modifica sbagliata può togliere internet e l'accesso da remoto.** Da fuori casa cambia solo ciò
> che conosci bene.
>
> **Senza internet non funziona da remoto:** se la linea di casa è caduta, da fuori non puoi usarla per
> ripararla.

### Usarla

1. In Remote Dongle Mirror, sotto le antenne, premi **Installa Remote Router Mirror** e conferma.
2. L'app si avvia e si apre. Non parte mai da sola: dopo un riavvio di Home Assistant è spenta, e la riaccendi da lì con
   **Avvia e apri**.
3. **← Antenne** riporta a Remote Dongle Mirror. Se il modem è aperto, prima lo chiede.
4. La prima volta controlla l'indirizzo trovato, per esempio `fritz.box` o `192.168.178.1`, e
   confermalo. Finché non lo fai la funzione è disattivata.
5. Premi **Apri il modem**. Da telefono: tocca per cliccare, trascina per scorrere, tieni premuto per
   selezionare una parola. Tocca un campo e poi **Scrivi** per la tastiera.

### Regole

- Si apre **solo** l'indirizzo privato confermato, sulle porte 80, 443 e quella che hai scritto. Internet,
  altri dispositivi, IPv6, file, Supervisor e Home Assistant sono bloccati, anche nei reindirizzamenti.
- Un nome porta sempre all'indirizzo confermato, anche se poi cambia. Se il modem cambia indirizzo, va
  confermato di nuovo.
- I certificati non validi sono accettati solo per il modem.
- Entrano solo gli amministratori, solo da Home Assistant, uno alla volta.
- Si chiude dopo 10 minuti senza usarla, o un minuto dopo aver perso il collegamento.
- Password, cookie e cronologia stanno solo in memoria e vengono cancellati a ogni chiusura e avvio.
- Non si possono scaricare o caricare file, quindi niente backup o firmware del modem.
- Con meno di 600 MB di RAM libera il browser non parte e l'app spiega perché.
- Il codice della donazione lo chiede solo a Remote Dongle Mirror, nella rete interna di Home Assistant, e lo controlla
  da sola senza inviare niente. Una volta sbloccata funziona anche se Remote Dongle Mirror è ferma.
- L'app salva solo l'indirizzo confermato e il codice, e solo l'indirizzo finisce nei backup di Home Assistant. Dopo un ripristino
  si sblocca di nuovo da sola, se Remote Dongle Mirror è accesa.
- Nessun privilegio speciale, nessun accesso alle API di Supervisor e Home Assistant, nessuna telemetria.

È stata utile? [Offrimi un caffè](https://ko-fi.com/edisonacdc).

## English

> **You install it and unlock it only from [Remote Dongle Mirror](https://github.com/EdisonACDC/sonoff-dongle-panel), with
> a donation of 5 euros.** Installed by hand it stays locked, and meanwhile it has downloaded about 200 MB and takes about 730. Donate
> at <https://ko-fi.com/edisonacdc>, then in Remote Dongle Mirror press **I already donated**, choose Remote Router Mirror and ask for the code.

**Experimental. Tried on real hardware only with FRITZ!Box 7590 AX.**

Your modem or router's page inside Home Assistant, also remotely and on a phone. A small browser (Chromium) runs
in the app and you see its pictures.

> **A wrong change can take away your internet and your remote access.** Away from home, change only what
> you know well.
>
> **Without internet it does not work remotely:** if your home line is down, you cannot use it from
> outside to repair it.

### Using it

1. In Remote Dongle Mirror, under the dongles, press **Install Remote Router Mirror** and confirm.
2. The app starts and opens. It never starts by itself: after a restart of Home Assistant it is off, and you turn it on
   again from there with **Start and open**.
3. **← Dongles** goes back to Remote Dongle Mirror. If the modem is open, it asks first.
4. The first time, check the address found, for example `fritz.box` or `192.168.178.1`, and confirm it.
   Until then the function is off.
5. Press **Open the modem**. On a phone: tap to click, drag to scroll, press and hold to select a word.
   Tap a field and then **Type** for the keyboard.

### Rules

- **Only** the confirmed private address opens, on ports 80, 443 and the one you entered. Internet, other
  devices, IPv6, files, Supervisor and Home Assistant are blocked, also in redirects.
- A name always leads to the confirmed address, even if it changes later. If the modem changes address,
  it must be confirmed again.
- Invalid certificates are accepted only for the modem.
- Only administrators enter, only from Home Assistant, one at a time.
- It closes after 10 minutes without use, or one minute after losing the connection.
- Passwords, cookies and history stay only in memory and are deleted at every close and start.
- Files cannot be downloaded or uploaded, so no backup or firmware of the modem.
- With less than 600 MB of available RAM the browser does not start and the app explains why.
- It asks for the donation code only to Remote Dongle Mirror, on Home Assistant's internal network, and checks it by
  itself without sending anything. Once unlocked it also works while Remote Dongle Mirror is stopped.
- The app only saves the confirmed address and the code, and only the address goes into Home Assistant's backups. After a
  restore it unlocks again by itself, if Remote Dongle Mirror is running.
- No special privilege, no access to the Supervisor and Home Assistant APIs, no telemetry.

Was it useful? [Buy me a coffee](https://ko-fi.com/edisonacdc).

## Deutsch

> **Sie wird nur in [Remote Dongle Mirror](https://github.com/EdisonACDC/sonoff-dongle-panel) installiert und
> freigeschaltet, mit einer Spende von 5 Euro.** Von Hand installiert bleibt sie gesperrt, hat aber schon etwa 200 MB geladen und
> belegt etwa 730. Spende auf <https://ko-fi.com/edisonacdc>, drücke dann in Remote Dongle Mirror **Ich habe schon
> gespendet**, wähle Remote Router Mirror und fordere den Code an.

**Experimentell. Nur mit der FRITZ!Box 7590 AX wirklich getestet.**

Die Seite deines Modems oder Routers in Home Assistant, auch aus der Ferne und auf dem Handy. Ein kleiner Browser
(Chromium) läuft in der App und du siehst seine Bilder.

> **Eine falsche Änderung kann das Internet und den Fernzugriff trennen.** Ändere unterwegs nur, was du
> gut kennst.
>
> **Ohne Internet funktioniert es nicht aus der Ferne:** Ist der Anschluss zu Hause ausgefallen, kannst du
> ihn damit nicht von außen reparieren.

### Benutzung

1. Drücke in Remote Dongle Mirror unter den Dongles **Remote Router Mirror installieren** und bestätige.
2. Die App startet und öffnet sich. Sie startet nie von selbst: Nach einem Neustart von Home Assistant ist sie aus, und du
   schaltest sie dort mit **Starten und öffnen** wieder ein.
3. **← Dongles** führt zurück zu Remote Dongle Mirror. Ist das Modem geöffnet, fragt die App vorher.
4. Prüfe beim ersten Mal die gefundene Adresse, zum Beispiel `fritz.box` oder `192.168.178.1`, und
   bestätige sie. Bis dahin ist die Funktion aus.
5. Drücke **Modem öffnen**. Auf dem Handy: tippen zum Klicken, ziehen zum Scrollen, gedrückt halten, um
   ein Wort auszuwählen. Tippe auf ein Feld und dann auf **Schreiben** für die Tastatur.

### Regeln

- Es öffnet sich **nur** die bestätigte private Adresse, auf den Ports 80, 443 und dem eingegebenen.
  Internet, andere Geräte, IPv6, Dateien, Supervisor und Home Assistant sind gesperrt, auch bei
  Weiterleitungen.
- Ein Name führt immer zur bestätigten Adresse, auch wenn er sich später ändert. Ändert das Modem seine
  Adresse, muss sie neu bestätigt werden.
- Ungültige Zertifikate werden nur für das Modem akzeptiert.
- Nur Administratoren, nur aus Home Assistant, einer nach dem anderen.
- Sie schließt sich nach 10 Minuten ohne Nutzung oder eine Minute nach Verlust der Verbindung.
- Passwörter, Cookies und Verlauf bleiben nur im Speicher und werden bei jedem Schließen und Starten
  gelöscht.
- Dateien können weder herunter- noch hochgeladen werden, also kein Backup und keine Firmware des Modems.
- Mit weniger als 600 MB verfügbarem RAM startet der Browser nicht und die App erklärt, warum.
- Den Spendencode fragt sie nur bei Remote Dongle Mirror ab, im internen Netz von Home Assistant, und prüft ihn selbst,
  ohne etwas zu senden. Einmal freigeschaltet funktioniert sie auch, wenn Remote Dongle Mirror gestoppt ist.
- Die App speichert nur die bestätigte Adresse und den Code, und nur die Adresse liegt in den Backups von Home Assistant.
  Nach einer Wiederherstellung schaltet sie sich selbst wieder frei, wenn Remote Dongle Mirror läuft.
- Keine besonderen Rechte, kein Zugriff auf die APIs von Supervisor und Home Assistant, keine Telemetrie.

War sie nützlich? [Spendiere mir einen Kaffee](https://ko-fi.com/edisonacdc).

## Software

Chromium (BSD) and the other libraries come from the Debian packages, each with its own license in
`/usr/share/doc`. Unofficial project, not affiliated with AVM or other modem makers.
