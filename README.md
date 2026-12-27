# C-Host · Bedienungsanleitung

**Deutsch** · [English](README.en.md) · [Español](README.es.md) · [Italiano](README.it.md)

**Firmware 0.2.186** · [SilentServer](https://silentserver.eu/chost/)

Der C-Host eröffnet die Lobby für Carrera HYBRID und wertet die Runden aus. Du steuerst dein Auto mit der Carrera-App. Die Rennleitung bedienst du im Browser auf einem Handy, Tablet oder Computer.

[Einrichtung](#einrichtung) · [Erstes Rennen](#erstes-rennen) · [Rennarten und Wertung](#rennarten-und-wertung) · [Strecke und Sektoren](#strecke-und-sektoren) · [Autos und Boxenstopps](#autos-und-boxenstopps) · [Während des Laufs](#während-des-laufs) · [Zeitnahme und Onlinebetrieb](#zeitnahme-und-onlinebetrieb) · [Ergebnisse und Updates](#ergebnisse-und-updates) · [Hilfe](#hilfe)

## Einrichtung

**Der C-Host ist schon eingerichtet?** Verbinde dich mit demselben WLAN wie der C-Host. Öffne die beim Einrichten angezeigte Hostadresse im Browser und speichere sie als Lesezeichen. Oben siehst du die installierte Firmware und die Sprachauswahl.

1. Schließe für die erste Installation einen unterstützten ESP32 (zum Beispiel einen ESP32-C5 mit 8 MB Flash) mit einem USB-Datenkabel an den Computer an. Öffne den [Installer](https://silentserver.eu/chost/) in einem Browser mit Web Serial, etwa Chrome oder Edge. Melde dich bei SilentServer an und bestätige die Nutzungsbedingungen.
2. Wähle für ein neues Gerät **Neu einrichten**. Gib den USB-Anschluss im Browser frei, prüfe das erkannte Gerät und folge den Installationsschritten. Lass den C-Host bis zur Startbestätigung angeschlossen.
3. Wähle dein Heim- oder Vereinsnetz, gib das WLAN-Kennwort ein und öffne die angezeigte Adresse. Verbinde die Handys mit demselben lokalen Netz.
4. Wähle bei Bedarf unter **WLAN** den Punkt **Host-Kennwort verwalten**. Dieses Kennwort schützt die Bedienoberfläche. Unter **Vereinsdaten** kannst du der lokalen Lobby einen gut erkennbaren Namen geben.

Falls kein gespeichertes WLAN erreichbar ist, öffnet der C-Host ein eigenes Einrichtungsnetz. Verbinde dich in vertrauenswürdiger Umgebung mit `Carrera-Host-…` und öffne `http://192.168.4.1`. Richte das WLAN ein und wechsle anschließend wieder ins gewählte Netz.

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
| **Rennen · jeder startet einzeln** | Jeder Fahrer startet nach seiner eigenen Bestätigung und Fahrzeugverbindung und erhält ein eigenes Ergebnis. |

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

- **Fahrverhalten** · Wähle unter **Fahreinstellungen** Fahrmodus, Hilfen und Verbrauch. Mit **Eigene Fahreinstellungen erlauben** wählen Fahrer ihr Setup in der App. Ein geladenes Profil wird erst durch **Speichern** aktiv. Geänderte Fahrwerte trennen angemeldete Fahrer. Sie können direkt wieder beitreten.
- **Computergegner** · Öffne vor der Startfreigabe den Menüpunkt **NPC** auf dem C-Host, der die Lobby erstellt hat. Wähle das verbundene Handy, ein freies Fahrzeug und einen Gegner. Wiederhole die Zuweisung für weitere Autos. Das Handy steuert die Gegner und muss verbunden bleiben. [Wie viele Gegner mitfahren können, hängt vom Handy ab.](https://carrera-toys.com/pages/hybrid-overview) Du kannst die Zuordnung als Profil speichern.
- **Boxenstopps** · Für Computergegner brauchst du die Boxengasse, geeignete Fahrzeugfirmware und aktivierten Reifenverschleiß oder Kraftstoffverbrauch. Die [Carrera-App](https://carrera-toys.com/pages/hybrid-app) regelt den Stopp. Unter Gelb ist er gesperrt. Die externe Rennleitung kann den Verbrauch vorgeben, aber keinen einzelnen Stopp auslösen.

Scheidest du als einziger Mensch aus, bleib mit deinem Handy verbunden. Ein angemeldetes und gestartetes Auto mit gültiger Fahrzeugkennung kann im Zeitrennen mit null Runden im Ergebnis stehen. Fehlt seine Endmeldung, wartet der Host. Teste diesen Ablauf mit deinem Handy vor dem Turnier.

## Während des Laufs

Im **Race Monitor** setzt du **Gelbe Flagge**. Die Rennuhr läuft weiter. Mit **Gelbe Flagge aufheben** gibst du das Rennen sofort oder nach der optionalen Neustartampel wieder frei. Stelle die Ampel vor dem Rennen unter **Renneinstellungen** ein.

Unter **Audio** kannst du Stimme, Ansagen und Signaltöne testen. Tippe auf dem Gerät, das die Ansagen abspielen soll, auf **Ton einschalten**. Bei einer Browsersperre tippe auf **Ton freigeben**. Ein Hörtest allein aktiviert die laufenden Ansagen nicht.

## Zeitnahme und Onlinebetrieb

- **Lokale Zeitnahme** · Im Modus **Standalone** übernimmt der C-Host die Messung und Auswertung.
- **Bluetooth** · Die **Bluetooth-Zeitschleife** meldet Ziel- und Sektorüberfahrten an eine kompatible Zeitnahme. In diesem Modus läuft die Carrera-App im Training mit 999 Runden. Unter **Bluetooth** findest du den Gerätenamen.
- **Externe Zeitnahme** · Wähle **Externe Zeitnahme** und verbinde die zugelassene Zeitnahme über die angezeigte Hostadresse. Start und Steuerung setzen eine Rennleitungsberechtigung voraus. [Anleitung für Entwickler](https://github.com/DasSam441/Chost-Dev-Paket)
- **Mehrere Standorte** · Wähle unter **Online-Multiplayer** zuerst **Raum erstellen**, dann **Einladung kopieren**. Gib die vollständige Einladung vertraulich an die andere Rennleitung weiter. Sie fügt sie auf ihrem C-Host ein und wählt **Verbinden**. Die Handys bleiben am jeweiligen lokalen Host. Der RaceCode gilt nur lokal. Der eröffnende Host führt das Rennen und zeichnet es auf.

Vor einem Wechsel des Betriebsmodus beendest du den Lauf, leerst die Lobby, trennst einen bestehenden Online-Verbund und wartest, bis das Speichern abgeschlossen ist.

## Ergebnisse und Updates

Öffne unter **Läufe** einen abgeschlossenen Lauf. Prüfe Runden, Bestzeiten und Strafen. Mit **CSV herunterladen** kannst du die Daten weiterverarbeiten. **Als PDF speichern** öffnet den Druckdialog des Browsers. Wähle dort die PDF-Ausgabe. **Lokal löschen** entfernt nach Bestätigung die Datei auf dem C-Host. Eine bereits bei NanoTimer archivierte Kopie bleibt erhalten.

Starte **Update** erst bei freiem Host. Lass das Gerät während Installation und Neustart eingeschaltet. Prüfe danach die Firmwareversion in der Kopfzeile. Für Wartung per USB öffne den [Installer](https://silentserver.eu/chost/).

## Hilfe

| Problem | Das kannst du prüfen |
| --- | --- |
| Die Hostseite öffnet sich nicht | Lies die aktuelle IP-Adresse über die USB-Verwaltung aus und öffne sie im selben Netz. |
| Die App findet die Lobby nicht | Ist die Lobby offen? Dürfen die Geräte im WLAN miteinander kommunizieren? Prüfe die lokale Netzwerkfreigabe der App und versuche den RaceCode. |
| Der Start wartet | Prüfe die Freigabe, die Bereitschaft jedes Fahrers und die Verbindung zu jedem Auto, auch zu den Computergegnern. |
| NPC ist grau | Wähle vor dem Beitritt ein gemeinsames Rennen mit Startfreigabe. Verbinde ein Handy mit einem freien Fahrzeug. |
| Der Host speichert noch | Warte auf die Freigabe und tippe erneut auf Start. Ein gesperrter Klick wird nicht nachgeholt. |
| Das Host-Kennwort fehlt | Verbinde den C-Host über USB und bestätige das Zurücksetzen des Host-Kennworts in der Verwaltung. |
