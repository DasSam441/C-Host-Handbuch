# C-Host · Bedienungsanleitung

**Deutsch** · [English](README.en.md) · [Español](README.es.md) · [Italiano](README.it.md)

**Firmware 0.2.190** · [SilentServer](https://silentserver.eu/chost/)

Der C-Host eröffnet die Lobby für Carrera HYBRID und wertet die Runden aus. Du steuerst dein Auto mit der Carrera-App. Die Rennleitung bedienst du im Browser auf einem Handy, Tablet oder Computer.

[Einrichtung](#einrichtung) · [Erstes Rennen](#erstes-rennen) · [Rennarten und Wertung](#rennarten-und-wertung) · [Strecke und Sektoren](#strecke-und-sektoren) · [Autos und Boxenstopps](#autos-und-boxenstopps) · [Während des Laufs](#während-des-laufs) · [Zeitnahme und Onlinebetrieb](#zeitnahme-und-onlinebetrieb) · [Ergebnisse und Updates](#ergebnisse-und-updates) · [Hilfe](#hilfe)

## Einrichtung

**Der C-Host ist schon eingerichtet?** Verbinde dich mit demselben WLAN wie der C-Host. Öffne die beim Einrichten angezeigte Hostadresse im Browser und speichere sie als Lesezeichen. Oben siehst du die installierte Firmware und die Sprachauswahl.

1. Schließe für die erste Installation einen unterstützten ESP32 (zum Beispiel einen ESP32-C5 mit 8 MB Flash) mit einem USB-Datenkabel an den Computer an. Öffne den [Installer](https://silentserver.eu/chost/) in einem Browser mit Web Serial, etwa Chrome oder Edge. Melde dich bei SilentServer an und bestätige die Nutzungsbedingungen.
2. Wähle für ein neues Gerät **Neu einrichten**. Gib den USB-Anschluss im Browser frei, prüfe das erkannte Gerät und folge den Installationsschritten. Lass den C-Host bis zur Startbestätigung angeschlossen.
3. Wähle dein Heim- oder Vereinsnetz, gib das WLAN-Kennwort ein und öffne die angezeigte Adresse. Verbinde die Handys mit demselben lokalen Netz.
4. Wähle bei Bedarf unter **WLAN** den Punkt **Host-Kennwort verwalten**. Dieses Kennwort schützt die Bedienoberfläche. Unter **Vereinsdaten** kannst du der lokalen Lobby einen gut erkennbaren Namen geben.

Falls kein gespeichertes WLAN erreichbar ist, öffnet der C-Host ein eigenes Einrichtungsnetz. Verbinde dich in vertrauenswürdiger Umgebung mit `Carrera-Host-…` und öffne `http://192.168.4.1`.

Wähle dein WLAN aus der Liste oder trage den **Netzwerknamen** von Hand ein. Wenn die Suche fehlschlägt oder keine Netze findet, versucht es der Host einmal automatisch erneut. Mit **Erneut suchen** kannst du die Liste aktualisieren. Wählst du ein anderes Netz, löscht der Host das zuvor eingegebene Kennwort aus dem Formular.

Gib bei einem geschützten Netz das **WLAN-Kennwort** ein. Bei einem offenen Netz wählst du **Offenes Netzwerk ohne Kennwort**. Bei Auswahl aus der Liste erkennt der Host offene Netze automatisch. Das Host-Kennwort ist davon unabhängig. Tippe auf **Verbinden** und wechsle nach der Bestätigung wieder ins gewählte Netz.

Bei der Einrichtung über USB oder das Einrichtungsnetz speichert der Host den Zugang erst, wenn die Anmeldung geklappt hat und eine nutzbare IPv4-Adresse vorliegt. Bleibt die Adresse nach der Anmeldung acht Sekunden lang aus, fordert der Host sie einmal erneut an. Die Prüfung dauert insgesamt höchstens 30 Sekunden. Schlägt sie fehl, bleiben die bisherigen WLANs gespeichert.

Ist die WLAN-Liste weniger als 30 Sekunden alt, probiert der C-Host zuerst den Kanal mit dem stärksten passenden Signal. Das hilft bei mehreren Zugangspunkten mit demselben WLAN-Namen, etwa in einem Mesh. Der Host bleibt frei, sich mit einem anderen Zugangspunkt zu verbinden. Während einer stabilen Verbindung sucht er nicht laufend nach stärkeren Signalen.

Fehlt im Betrieb die IPv4-Adresse, obwohl der Host noch im WLAN angemeldet ist, fordert er nach acht Sekunden einmal eine neue Adresse an. Bleibt die Adresse aus, versucht er nach 20 Sekunden, sich erneut mit einem gespeicherten WLAN zu verbinden.

War IPv6 aktiv, fordert der C-Host es nach der WLAN-Wiederverbindung automatisch wieder an. Die lokale IPv4-Adresse bleibt parallel nutzbar. Ob eine globale IPv6-Adresse verfügbar ist, hängt vom Netz ab. Bei einer bestehenden Verbindung siehst du unter **Online-Multiplayer → Host-Diagnose → Netzweg**, ob die beiden Hosts IPv4 oder IPv6 verwenden.

## Erstes Rennen

Für einen Probelauf mit drei Runden brauchst du nur den C-Host, die App und mindestens ein fahrbereites Auto.

1. Lass die Lobby zunächst leer. Wähle unter **Betriebsmodus** die Option **Standalone**. Ein Wechsel startet den C-Host neu.
2. Wähle unter **Strecke** die **Modulstrecke**, trage den Code deiner Bahn ein und tippe auf **Speichern**. Für eine einzelne Ziellinie auf einem Teppich wählst du **Freie Strecke** mit einem Target pro Runde.
3. Wähle unter **Renneinstellungen** den Ablauf **Rennen mit Startfreigabe**, dann **Rundenrennen**. Stelle drei Runden ein und speichere.
4. Tippe auf **Lobby öffnen**, falls die Lobby geschlossen ist. Wähle in der Carrera-App „Rennen beitreten“ und den Lobbynamen oder nutze den angezeigten **RaceCode**. Jeder Fahrer wählt sein Auto und bestätigt die Bereitschaft.
5. Prüfe Fahrer und Fahrzeuge unter **Rennleitung**. Ändere bei Bedarf im **Race Monitor** mit ↑ und ↓ die Startplätze. Tippe dann auf **Start freigeben** in der Rennleitung. Alle beteiligten Fahrzeuge müssen startbereit sein.
6. Verfolge das Rennen im **Race Monitor**. Nach dem Ziel findest du die Auswertung unter **Läufe**.

> **Achtung** · **Lobby schließen** trennt die verbundenen Fahrer. Beende den Lauf, bevor du die Lobby für Änderungen leerst.

## Rennarten und Wertung

| Startablauf | Wann eignet er sich? |
| --- | --- |
| **Training · freier Start** | Fahrer können unabhängig beginnen. Die schnellste gültige Runde einschließlich ihrer eigenen Zeitstrafe zählt. |
| **Rennen mit Startfreigabe** | Alle starten gemeinsam. Wähle Runden oder volle Minuten. Hier kannst du auch Computergegner einsetzen. |
| **Rennen · Automatisch starten, wenn alle bereit sind** | Für gemeinsame Runden- und Zeitrennen ohne manuelle Startfreigabe. |
| **Rennen · jeder startet einzeln** | Jeder Fahrer startet nach seiner eigenen Bestätigung und Fahrzeugverbindung und erhält ein eigenes Ergebnis. |

Wähle bei leerer Lobby unter **Renneinstellungen → Startablauf** den Automatikstart und speichere. Warte mit „Bereit“, bis alle gewünschten Fahrer in der Lobby sind. Sobald alle Anwesenden bereit sind, beginnt die Startaufstellung. Ein einzelner Fahrer genügt. Wer die Lobby verlässt, zählt nicht mehr mit. Auf Modulstrecken und freien Strecken müssen alle beteiligten Fahrzeuge den Start bestätigen. Die Rennuhr startet bei Grün, ohne Ampel mit der letzten Fahrzeugbestätigung.

Im Rennen zählt zuerst die Rundenzahl. Die schnellste Einzelrunde allein entscheidet keinen Rennsieg. Die erste Überfahrt kann als Messbeginn dienen. Sieh im Monitor nach den gewerteten Runden.

Beim Zeitrennen kann eine vor Ablauf der Uhr begonnene Runde noch zählen. Warte dafür auf die Zielmeldungen. Beendet die externe Rennleitung den gemeinsamen Lauf sofort, zählen danach eintreffende Runden nicht mehr.

**Beispiel für einen Grand Prix** · Fahre Q1, Q2 und Q3 als getrennte **Zeitrennen** über eine oder zwei Minuten. Lass eine externe Zeitnahme pro Abschnitt die beste gültige Runde jedes Autos ermitteln und das Ausscheiden verwalten. Stelle die Teilnehmer vor jedem Lauf passend zusammen. Für das Finale treten alle wieder an. Die Startplätze ordnest du vor der Freigabe im Monitor. Einen automatischen Qualifikationsablauf oder einen Import der Startreihenfolge gibt es derzeit nicht.

## Strecke und Sektoren

Gib die Teile in Fahrtrichtung ein. `3db3da` bedeutet drei Rechtskurven, eine Gerade, drei Rechtskurven und Start-Ziel. Die Zahl vor einem Buchstaben gibt die Anzahl an. Alternativ kannst du die Modulnummern durch Kommas trennen oder unter **Streckenteil hinzufügen** auswählen.

| Code | Nummer | Streckenteil |
| --- | ---: | --- |
| `a` | 1 | Start-Ziel |
| `b` | 2 | Gerade |
| `c` | 3 | Linkskurve 60 Grad |
| `d` | 4 | Rechtskurve 60 Grad |
| `e` | 5 | Linke Haarnadel (180°) |
| `f` | 6 | Rechte Haarnadel (180°) |
| `g` | 14 | Boxengasseneinfahrt |
| `h` | 8 | Linkskurve lang 30 Grad |
| `i` | 9 | Rechtskurve lang 30 Grad |
| `j` | 10 | Schikane |
| `k` | 12 | Linkskurve kurz 30 Grad |
| `l` | 13 | Rechtskurve kurz 30 Grad |
| `m` | 15 | Boxengassenausfahrt |
| `n` | 17 | Reinigung |

Die Boxengasse besteht aus `gm` oder `14,15`. Kontrolliere die Vorschau. Tippe für eine Zwischenzeit auf das gewünschte Teil in der Grafik und speichere die Strecke mit den Messpunkten. Start-Ziel zählt automatisch.

Auf einer freien Strecke zählst du alle Markierungen einschließlich Start-Ziel. Mehrere Targets und die Mindestdistanz sind experimentell. Eine Mindestzeit von null deaktiviert den Zeitfilter. Bei einer zu frühen Überfahrt läuft die Messung bis zur nächsten gültigen Überfahrt weiter.

## Autos und Boxenstopps

- **Fahrverhalten** · Wähle unter **Fahreinstellungen** Fahrmodus, Hilfen und Verbrauch. Mit **Eigene Fahreinstellungen erlauben** wählen Fahrer ihr Setup in der App. Ein geladenes Profil wird erst durch **Speichern** aktiv. Geänderte Fahrwerte trennen angemeldete Fahrer. Sie können direkt wieder beitreten. Für eine Challenge mit einheitlichen Vorgaben schalte **Eigene Fahreinstellungen erlauben** aus und speichere die gewünschten Hilfen. Ab Werk ist der Schalter aus. Eine zugelassene externe Rennleitung kann ihn bei leerer Lobby ändern oder die Änderung für den nächsten Leerlauf vormerken. Der Wert bleibt nach dem Neustart gespeichert.
- **Computergegner** · Öffne vor der Startfreigabe den Menüpunkt **NPC** auf dem C-Host, der die Lobby erstellt hat. Wähle das verbundene Handy, ein freies Fahrzeug und einen Gegner. Wiederhole die Zuweisung für weitere Autos. Das Handy steuert die Gegner und muss verbunden bleiben. [Wie viele Gegner mitfahren können, hängt vom Handy ab.](https://carrera-toys.com/pages/hybrid-overview) Du kannst die Zuordnung als Profil speichern.
- **Boxenstopps** · Für Computergegner brauchst du die Boxengasse, geeignete Fahrzeugfirmware und aktivierten Reifenverschleiß oder Kraftstoffverbrauch. Die [Carrera-App](https://carrera-toys.com/pages/hybrid-app) regelt den Stopp. Unter Gelb ist er gesperrt. Die externe Rennleitung kann den Verbrauch vorgeben, aber keinen einzelnen Stopp auslösen.

Scheidest du als einziger Mensch aus, bleib mit deinem Handy verbunden. Ein angemeldetes und gestartetes Auto mit gültiger Fahrzeugkennung kann im Zeitrennen mit null Runden im Ergebnis stehen. Fehlt seine Endmeldung, wartet der Host. Teste diesen Ablauf mit deinem Handy vor dem Turnier.

## Während des Laufs

Im **Race Monitor** setzt du **Gelbe Flagge**. Die Rennuhr läuft weiter. Mit **Gelbe Flagge aufheben** gibst du das Rennen sofort oder nach der optionalen Neustartampel wieder frei. Stelle die Ampel vor dem Rennen unter **Renneinstellungen** ein.

Tippe im **Race Monitor** auf eine Fahrerzeile. Unter der Tabelle öffnet sich das **Cockpit** mit Position, Differenz der letzten Runde zur eigenen Bestzeit, Rennzeit, Runde und den Abständen nach vorn und hinten. Im Training vergleichen die Abstände die Bestzeiten. Ein Strich steht für einen fehlenden Wert. Mit **Kompakt** und **Vergrößern** wechselst du die Größe. Tippe auf einen anderen Fahrer, um zu wechseln. Die gleiche Zeile, das × oder die Esc-Taste schließen das Cockpit.

Unter **Audio** kannst du Stimme, Ansagen und Signaltöne testen. Tippe auf dem Gerät, das die Ansagen abspielen soll, auf **Ton einschalten**. Bei einer Browsersperre tippe auf **Ton freigeben**. Ein Hörtest allein aktiviert die laufenden Ansagen nicht.

Öffne unter **Audio** jeweils einen der sechs Bereiche. Unter **Audioprofile** wählst du **Standard**, **Training** oder **Rennen mit NPCs**. Du kannst zwischen den Profilen wechseln und sie einzeln anpassen. **Speichern** sichert alle Änderungen und die Profilauswahl in diesem Browser. Deine bisherigen Einstellungen findest du unter **Standard**.

- Unter **Stimme und Lautstärke** stellst du das Sprechtempo mit dem Regler oder mit − und + von 0,50× bis 1,50× in Schritten von 0,01 ein. Die verfügbaren Stimmen hängen vom Browser ab.
- Unter **Rennansagen und Startampel** schaltest du Start, Halbzeit, letzte Runde oder letzte Minute, Ziel, Siegerehrung sowie Gelb und Grün einzeln ein. Grün folgt auf die tatsächliche Freigabe. Die Siegerehrung nennt die offiziell gewerteten Plätze 1 bis 3 einmal. Den Ampelton regelst du separat.
- Unter **Rundenzeiten und Bestzeiten** wählst du jede Runde, persönliche Bestzeiten, Rennbestzeiten oder die Kombination aus eigenen Bestzeiten und Rennbestzeiten aller Fahrer. Auch NPCs zählen für die Rennbestzeit.
- Unter **Positionen und Abstände** wählst du für Position, Abstand nach vorn und Vorsprung nach hinten getrennt **Aus**, **Jede Runde** oder alle 5, 10, 15, 20, 25 oder 30 Runden. Im gemeinsamen Runden- oder Zeitrennen vergleicht der Browser die Zeiten beim Überqueren der Ziellinie in derselben Runde. Die Ansage des Vorsprungs kann deshalb später kommen. Positionswechsel und bestätigte Überrundungen haben eigene Schalter.
- Für Rundenzeiten, Positionswechsel, Überrundungen und die Ereignisse unter **Strafen und Streckenwarnungen** stellst du Signalton und Ansage für eigene und andere Autos getrennt ein. Zu den eigenen Autos zählen alle Fahrzeuge, die Menschen an diesem Host steuern. NPCs zählen immer zu den anderen Autos. Öffne bei aktiver Ansage **Ansagetext**, um etwa den Fahrer- oder Fahrzeugnamen auszuwählen.

### WLAN-Startampel

Über **WLAN-Startampel** verbindest du eine C5 Ampel mit Rückmeldung. Die angezeigten Zeiten messen die Rückmeldung über WLAN. Wann die Leuchte sichtbar umschaltet, lässt sich daran nicht ablesen.

**Eigene Ampel bauen** · [JSON-Befehle und Antworten](https://github.com/DasSam441/Chost-Dev-Paket/blob/main/WLAN-STARTAMPEL.md) · [ESP32-Beispiel](https://github.com/DasSam441/Chost-Dev-Paket/blob/main/ChostAmpel/ChostAmpel.ino)

Der C-Host und die C5 Ampel müssen im selben vertrauenswürdigen Heimnetz sein. Öffne am C-Host `/track-light`. Trage die dort angezeigte C-Host-Adresse auf der C5 Ampel unter **WLAN → C-Host · Startampel** ein. Speichere dann am C-Host die IPv4-Adresse der Ampel. Beide Geräte merken sich die Zuordnung. Ändert der Router eine Adresse, passe sie am jeweils anderen Gerät an. Ein leeres Adressfeld schaltet die Verbindung ab.

Öffne **Zeitnahme → WLAN-Startampel** und wähle bei leerer Lobby **Rot → Gelb → Grün testen**. Der Test endet mit Grün. Mit **Aus** schaltest du die Leiste aus. Die zugeordneten Leuchten folgen dem Profil auf der C5 Ampel. Bei mehreren Leuchten bezieht sich die Rückmeldung auf das erste angenommene Ziel. Die Freigabe kommt vom C-Host.

Mit **Schnelltest · 100 ms** sendet der C-Host nach der Verbindung einmal Rot, Gelb und Grün im Abstand von 100 ms. Die nächste Farbe wartet auf keine Rückmeldung. Ein Strich bedeutet, dass beim nächsten Farbwechsel noch keine Bestätigung vorlag. Die Zeiten im Rennen bleiben unverändert.

### WLAN-Unicast für mehrere Empfänger

Unter **Zeitnahme → WLAN-Unicast** (`/unicast`) kannst du bei leerer Lobby bis zu vier Ziele speichern. Gib pro Zeile eine IPv4-Adresse im selben privaten WLAN, den UDP-Port des Empfängers und ein Profil ein. Der Port ist mit `5017` vorbelegt. Lösche die IP-Adresse und speichere, um ein Ziel abzuschalten.

- **Nur Ampel** sendet die Farbe, die Startphase und den Status der gelben Flagge. Startgelb und eine gelbe Flagge lassen sich getrennt anzeigen.
- **Display mit Ampel und Renndaten** sendet zusätzlich den Rennstand, Fahrernamen, Fahrzeuge, Rundenzeiten und Live-Ereignisse. Verwende dafür ein vertrauenswürdiges Netz. Die Daten sind unverschlüsselt.

Jede Kombination aus IP-Adresse und Port darf nur einmal vorkommen, auch bei der WLAN-Startampel. Für deren Farbtest und Empfangsbestätigungen verwende weiterhin `/track-light`. Die neuen Ziele erhalten Änderungen und regelmäßig den aktuellen Zustand, auch ohne offenen Browser. Die Paketzähler zeigen Sendeversuche mit erfolgreicher Übergabe an das Netzwerk und Sendefehler. Eine Zustellbestätigung gibt es hier nicht.

## Zeitnahme und Onlinebetrieb

- **Lokale Zeitnahme** · Im Modus **Standalone** übernimmt der C-Host die Messung und Auswertung.
- **Bluetooth** · Die **Bluetooth-Zeitschleife** meldet Ziel- und Sektorüberfahrten an eine kompatible Zeitnahme. Standardmäßig läuft die Carrera-App im Training mit 999 Runden. Unter **Bluetooth** findest du den Gerätenamen.
- **Externe Zeitnahme** · Wähle **Externe Zeitnahme** und verbinde die zugelassene Zeitnahme über die angezeigte Hostadresse. Start und Steuerung setzen eine Rennleitungsberechtigung voraus. [Anleitung für Entwickler](https://github.com/DasSam441/Chost-Dev-Paket)
- **Mehrere Standorte** · Wähle unter **Online-Multiplayer** zuerst **Raum erstellen**, dann **Einladung kopieren**. Gib die vollständige Einladung vertraulich an die andere Rennleitung weiter. Sie fügt sie auf ihrem C-Host ein und wählt **Verbinden**. Die Handys bleiben am jeweiligen lokalen Host. Der RaceCode gilt nur lokal. Der eröffnende Host führt das Rennen und zeichnet es auf.

Vor einem Wechsel des Betriebsmodus beendest du den Lauf, leerst die Lobby, trennst einen bestehenden Online-Verbund und wartest, bis das Speichern abgeschlossen ist.

### SmartRace im lokalen WLAN

Experimentell. Ob die Original-App das Rennformat rechtzeitig für die automatische Lobby sendet, ist noch offen. Prüfe den Empfang vor dem ersten Rennen.

1. Wähle **Bluetooth-Zeitschleife** und öffne **Zeitnahme → SmartRace**. Schalte SmartRace bei leerer Lobby ein. Wähle in SmartRace unter Verbindung „Mini Race Challenge“ und starte die App neu. Falls nötig, ändere den Bluetooth-Namen des Hosts zu „MRC chost“. Ordne die Autos den Reglern zu.
2. Zeige die private Adresse am Host an und kopiere sie in die [Datenschnittstelle von SmartRace](https://www.smartrace.de/anleitung/datenschnittstelle/). Aktiviere „Event“. Dafür brauchst du den SmartRace Champions Club. Beide Geräte müssen im selben lokalen WLAN sein. Gib die Adresse nur deinem SmartRace-Gerät. Bei einer geänderten Host-IP kopierst du sie erneut.
3. Öffne am Host einmal die leere Lobby. Wähle **Automatische Lobby aus SmartRace** und **Automatische Lobby einschalten**. Bestätige das Format in SmartRace. Warte mit der START-Taste. Sobald die Vorgabe am Host vorliegt, sehen die Fahrer die passende Lobby in Carrera HYBRID.
4. Prüfe die Zahl der beigetretenen Fahrer. Auch wenn der erste schon bereit ist, können weitere Fahrer beitreten. Drücke erst START in SmartRace, wenn alle erwarteten Fahrer da sind und der Host Startbereitschaft und Bluetooth-Verbindung anzeigt. Ab der Startphase ist der Beitritt geschlossen. Bei Grün gibt der Host den Lauf frei. SmartRace kann unabhängig vom Host seine Ampel starten.
5. Bei einer Unterbrechung gilt Gelb. Die Carrera-Uhr läuft weiter. Eine vorher lokal gesetzte Flagge bleibt nach der Wiederaufnahme aktiv. Nach dem Ende und dem Verlassen der Sitzung wartet der Host automatisch auf die nächste Vorgabe. Für freies Training wähle **Automatische Lobby ausschalten**. Das trennt nach Bestätigung alle Fahrer. Ein Neustart, eine geschlossene Lobby oder der Verlust des WLANs beendet die Automatik. **SmartRace ausschalten** widerruft die Adresse.

**Wenn die Vorgabe zu spät kommt**, beende den Versuch in SmartRace. Bei zu frühem Countdown startet der Host auch dann nicht, wenn während der Ampel noch Fahrer bereit werden. Schalte die Automatik aus, wähle einmalig das passende Rundenziel, die Dauer in Sekunden oder Qualifying und wähle **Lauf vorbereiten**. Die manuelle Vorwahl gilt 15 Minuten für einen Lauf. SmartRace muss das passende Format vor Grün melden.

**SmartRace-Empfang prüfen** zeigt bei offener Lobby die letzten acht Meldungen seit dem Einschalten oder Neustart. Lass zum Test die Automatik aus und die Lobby leer. Starte und beende ein Testrennen nur in SmartRace. Prüfe, ob die Vorgabe (event.start) bereits beim Bestätigen und damit vor dem Countdown (starting) ankommt. „Nur empfangen“ ist bei diesem Test richtig. Prüfe die Bluetooth-Verbindung getrennt mit einer Durchfahrt im Training.

Kontrolliere bei einer Bluetooth-Warnung die Verbindung zur Zeitschleife. Nach einem verpassten Start oder einer um mehr als fünf Sekunden verspäteten Freigabe schließt du den Lauf und bereitest ihn erneut vor. Achte auf die richtige Uhrzeit auf beiden Geräten.

Im Training und Qualifying zählt beim Host die beste gültige Runde mit ihrer Strafzeit. Die erste Überfahrt setzt die Zeitbasis. Platzwechsel beginnen mit der ersten gewerteten Runde. SmartRace wertet Bluetooth-Durchfahrten selbst aus. Empfangszeiten, Strafen und Unterbrechungen können zu unterschiedlichen Ergebnissen führen. Zusätzliche SmartRace-Checkpoints sind derzeit nicht eingerichtet.

## Ergebnisse und Updates

Öffne unter **Läufe** einen abgeschlossenen Lauf. Prüfe Runden, Bestzeiten und Strafen. Mit **CSV herunterladen** kannst du die Daten weiterverarbeiten. **Als PDF speichern** öffnet den Druckdialog des Browsers. Wähle dort die PDF-Ausgabe. **Lokal löschen** entfernt nach Bestätigung die Datei auf dem C-Host. Eine bereits bei NanoTimer archivierte Kopie bleibt erhalten.

Auch wenn oben bereits **0.2.190** steht, kann ein Update bereitstehen. Die überarbeitete 0.2.190 mit der internen Folge 392 enthält die IPv6-Korrektur. Bei einem Wechsel von der ersten 0.2.190 bleibt die angezeigte Versionsnummer gleich. Um die Korrektur zu prüfen, öffne auf deinem C-Host den Pfad `/firmware`. Bei der überarbeiteten 0.2.190 steht im Feld `sequence` der Wert `392`.

Starte **Update** erst bei freiem Host. Lass das Gerät während Installation und Neustart eingeschaltet. Prüfe danach die Firmwareversion in der Kopfzeile. Für Wartung per USB öffne den [Installer](https://silentserver.eu/chost/).

## Hilfe

| Problem | Das kannst du prüfen |
| --- | --- |
| Die Hostseite öffnet sich nicht | Lies die aktuelle IP-Adresse über die USB-Verwaltung aus und öffne sie im selben Netz mit `http://` vor der Adresse. Funktioniert nur der Name mit `.local` nicht, kannst du die IP-Adresse direkt verwenden. Prüfe bei einem Mesh, ob Geräte an verschiedenen Zugangspunkten miteinander kommunizieren dürfen. |
| Die App findet die Lobby nicht | Ist die Lobby offen? Dürfen die Geräte im WLAN miteinander kommunizieren? Prüfe die lokale Netzwerkfreigabe der App und versuche den RaceCode. |
| Der Start wartet | Prüfe, ob alle Fahrer bereit und alle Autos verbunden sind. Bei „Rennen mit Startfreigabe“ muss die Rennleitung den Start freigeben. |
| NPC ist grau | Wähle vor dem Beitritt ein gemeinsames Rennen mit Startfreigabe. Verbinde ein Handy mit einem freien Fahrzeug. |
| Der Host speichert noch | Warte auf die Freigabe und tippe erneut auf Start. Ein gesperrter Klick wird nicht nachgeholt. |
| Das Host-Kennwort fehlt | Verbinde den C-Host über USB und bestätige das Zurücksetzen des Host-Kennworts in der Verwaltung. |
