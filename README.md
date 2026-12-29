# Wabbos TV

[TV-Programm öffnen](https://tv.wabbos.de) · [Aktuelle Android-APK](https://github.com/wabbo-hundeluft/Wabbos-TV/releases/latest)
 
[Quellcode für Android und Web herunterladen](Wabbos-TV-Source.zip) · Vor dem Bauen das Archiv entpacken.

Was läuft jetzt, was kommt um 20:15 Uhr und was möchte ich später sehen? Wabbos TV zeigt das Programm deiner Sender und speichert deinen persönlichen Schauplan auf dem Gerät.

<p align="center">
  <img src="Sender.png" width="30%" alt="Aktuelle Sendung und Tagesprogramm">
  <img src="Zeitlich.png" width="30%" alt="Programm zur gewählten Uhrzeit">
  <img src="Kalender.png" width="30%" alt="Kalender zur Tagesauswahl">
</p>

## Länder und Sprachen im Web

Wähle beim ersten Start oder in den Einstellungen dein Land und deine Sprache. Die Oberfläche unterstützt Deutsch, Englisch, Französisch, Spanisch und Italienisch. Die App behält die Originaltexte der Sender und zeigt Zeiten in der Zeitzone des Geräts. Senderauswahl, Favoriten und Schauplan bleiben je Land getrennt gespeichert. Die Android-Version 1.3 enthält weiterhin das deutsche Programm.

Die 34 Regionen verwenden [FreeEPG](https://www.free-epg.de/countries), für Südkorea und die Ukraine [EPGShare](https://epgshare01.online/epgshare01/) und für Bangladesch [BDIX-IPTV](https://github.com/saeidrahmanbd/BDIX-IPTV/tree/main/epg). Der Umfang variiert je Land und Quelle. Die Liste ist keine Zuschauerstatistik. Das deutsche Angebot hat zusätzlich einen Filter für öffentlich-rechtliche Sender.

## Webversion lokal starten

Python 3.11 oder neuer wird benötigt. Im Projektordner ausführen und [die lokale Vorschau](http://127.0.0.1:8765/) öffnen.

```sh
cd web
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
python3 server.py
```

Der Browser speichert deine Auswahl und den Schauplan lokal. Löschen der Websitedaten entfernt diese Einträge. Der Server ruft Programmdaten und Bildvorschläge ab. Eigene Quellen werden dazu an den Server übertragen. Verwende nur Links, die du diesem Server anvertrauen möchtest.

Die Backendtests laufen in der aktivierten Umgebung mit `python3 -m unittest discover tests`. Der Browser-Test `node tests/browser.cjs` benötigt Playwright, Chromium und den laufenden lokalen Dienst. Über `CHROME` lässt sich ein Chromium-Pfad angeben. Für Passenger liegt der Einstieg in `web/passenger_wsgi.py`. Nur `web/public` als Webroot verwenden. Der Webserver braucht Schreibzugriff auf den privaten Cache unter `web/.epg/`. Für die Live-Prüfung aller zusätzlichen Regionen im Ordner web `PYTHONPATH=. python3 tests/countries.py` ausführen. `node tests/international.cjs` prüft die Sprachauswahl und den Länderwechsel.

## Android

Deutschsprachige Android-App für Smartphones und Android TV ab Android 8 (API 26). Kotlin, Compose, Material 3, Room, WorkManager und Coil.

## Start

Das Projekt in Android Studio öffnen oder mit JDK 21 und Android SDK 36 bauen. ANDROID_HOME auf den SDK-Ordner setzen.

```sh
./gradlew assembleDebug testDebugUnitTest
```

Die Debug-APK liegt unter `app/build/outputs/apk/debug/`. Wähle beim ersten Start deine Sender aus. Erst mit „Programm laden“ ruft die App den [Deutschland-Feed von FreeEPG](https://www.free-epg.de/countries/de) ab und öffnet das ZDF, sofern verfügbar. Für den ersten Abruf ist Internet erforderlich. Die App zeigt einen Programmplan und spielt keine TV-Streams ab. Vor einer Weitergabe der App die Nutzungsrechte für Programm und Bildmaterial klären.

FreeEPG wird alle 24 Stunden zur Aktualisierung eingeplant. Android kann den Abruf verschieben. Am Listenanfang bis zum vollen Balken ziehen und loslassen aktualisiert die aktiven Quellen sofort. Bei Fehlern bleibt der letzte erfolgreiche Stand erhalten. Unter Einstellungen → Programm hinzufügen können weitere laufende HTTPS-Programmquellen im XMLTV-Format oder TVmaze ergänzt werden. Dafür sind sechs Stunden vorgesehen. Wer FreeEPG entfernt, kann es in der Quellenauswahl wieder hinzufügen.

Die [Datenquellenanalyse](DATENQUELLEN.md) erläutert Funktionen, Rechte, technische Grenzen und Anbieteranfragen.

## Bedienung

Die Zeitwalze tickt in Viertelstunden. Um 20:15 und 22:00 Uhr rastet sie kräftiger ein. Bei schnellen Bewegungen begrenzt die App die Tickfrequenz. Tabs, Datumswahl, Favoriten und Hauptaktionen nutzen die Haptik des Systems. Die Intensität hängt vom Gerät ab und die Android-Einstellung für Berührungsfeedback gilt auch hier.

Beim Antippen der 3D-Miniaturen oder Bestätigen mit OK reagieren die Symbole kurz auf die Auswahl. Der Uhrzeiger dreht sich, auf dem Fernseher bewegt sich eine Landschaft und die Filmklappe schließt sich. Flache Werkzeugsymbole bleiben ruhig.

- In beiden Tabs wechseln die oberen Pfeile den Tag. Tippen auf das Datum öffnet die Monatsansicht. „Sender“ berücksichtigt die Programmtage des gewählten Senders, „Zeitlich“ die aller aktiven Quellen. Beim Tabwechsel bleibt der Tag erhalten. Beim Tageswechsel bleibt die Ortszeit erhalten, soweit sie am gewählten Datum existiert. „Heute“ führt zurück zum aktuellen Tag.
- Oben stehen Datum, Lupe und Zahnrad in einer Zeile. Die Lupe erweitert sich nach links zur Suche, das Zahnrad bleibt rechts erreichbar. Das × im Suchfeld stellt die Datumsanzeige wieder her.
- Unten wechselt die Tab-Leiste zwischen „Sender“, „Zeitlich“ und „Gemerkt“. Im Sendermodus wechseln die Pfeile oder ein seitlicher Wisch auf der Senderpille den Sender. Das Logo öffnet die durchsuchbare Auswahl von unten.
- Die Suche oben filtert die aktuelle Liste nach Sendungstitel oder Sender. Mit dem Schließen-Symbol kehrst du zur bisherigen Listenposition zurück.
- Unter „Zeitlich“ kannst du die Filter unter der Suche seitlich verschieben. Die Filter sinken beim Berühren ein. Erst beim Loslassen wechselt die Auswahl. Film, Komödie, Politik, Sport und Doku nutzen die Kategorien der Programmquelle sowie Hinweise aus Titel und Beschreibung. Die Zuordnung kann unvollständig oder fehlerhaft sein. „Alles“ zeigt auch Sendungen ohne Kategorie. Beim Wechsel der Uhrzeit bleibt die Auswahl erhalten.
- Alle Sender sind erreichbar. Unter Einstellungen markiert Plus einen Favoriten, der Stern entfernt die Markierung. Die Pfeile sortieren die Favoriten an den Anfang der Liste. Bei der Einrichtung und in den Einstellungen kannst du die Auswahl auf 20 große Sender, auf öffentlich-rechtliche Sender oder auf deren Schnittmenge begrenzen. Unter „Eigene Senderauswahl“ kannst du mit einer Vorauswahl starten und einzelne Sender hinzufügen oder entfernen. Ausgeblendete Favoriten bleiben gespeichert. FreeEPG liefert die komprimierte Deutschland-Datei. Beim Einlesen überspringt die App Sendungen außerhalb der Auswahl. Die lokale Senderliste in `app/src/main/assets/stations.tsv` enthält nur Kennungen und Namen und kann vom aktuellen Angebot abweichen. Neue Sender sind zunächst keine Favoriten.
- Um 20:15 Uhr erhalten alle beginnenden Sendungen eine Highlight-Karte. Um 20:25 Uhr gilt das zusätzlich für Favoriten. Die Suche folgt derselben Regel. In der Detailansicht fragt die App immer nach einem Bild, auch bei anderen Sendern und Uhrzeiten. Sender ohne Favoritenstatus verwenden nur lokal verfügbare Logos oder ein Kürzel.
- Beim Scrollen in der Zeitansicht wird der Zeitregler zur Uhrzeit-Pille. Tippen oder OK öffnet ihn wieder. Der schwarze Punkt markiert die gewählte Zeit. Beim Ziehen rastet die Skala alle 15 Minuten ein. Schnelle Gesten laufen geschwindigkeitsabhängig bis zu sechs Stunden nach. Ein Antippen stoppt den Nachlauf. Links und rechts wählen einen Schritt, Gedrückthalten beschleunigt den Wechsel und pausiert kurz um 20:15 und 22:00. OK oder Antippen der Uhrzeit führt zu „Jetzt“ zurück.
- Von der Walze führt die Pfeiltaste nach oben zur Liste und nach unten zu den Tabs. Hoch führt von den Tabs wieder zur Walze.
- Tippe auf eine Sendung, um das Detailfenster zu öffnen. „Merken“ legt sie in deinem Schauplan ab. Mit „Gemerkt“ entfernst du sie wieder.
- Ein Doppeltipp merkt eine Sendung direkt. Tippe einmal auf das kleine Herz, um die Sendung wieder zu entfernen. Langes Drücken öffnet eine Vorschau mit der gleichen Aktion.
- „Gemerkt“ sortiert deinen Plan nach Tag und Uhrzeit. Gespeichert wird der Stand beim Merken. Spätere Änderungen der Sendezeit werden im Plan nicht nachgeführt. Sieben Tage nach Sendeende wird der Eintrag beim nächsten App-Start entfernt.

## Senderlogos

Die [Quellenliste](QUELLEN.md) dokumentiert 45 Sender. 12 SVGs von Simple Icons mit den zugehörigen Markenfarben und 23 SVGs von Wikimedia Commons sind in der APK. Für weitere 10 Sender laden Favoriten das SVG direkt von Wikimedia. Die Bildbibliothek Coil verwaltet den Cache. Ein Logo aus dem Programmplan kommt nur bei fehlender Zuordnung und nur für Favoriten infrage. Bei einem Ladefehler bleibt ein Kürzel sichtbar. Es gibt keine automatische Websuche nach Sendernamen.

## Daten und Bilder

Der Streaming-Parser liest Sender, Logos, Titel, Kategorien, Zeiten, Beschreibungen, Bilder und Besetzung. Zeitstempel ohne Zone werden als UTC gelesen. Fehlt das Ende, wird der nächste Start desselben Senders verwendet. Ohne beides entfällt der Eintrag. Neue Daten werden in Chargen geschrieben und nach vollständigem Import in einer Room-Transaktion aktiviert.

HTTPS-Bilder aus dem Feed haben Vorrang. Bei fehlendem oder nicht ladbarem Bild fragt die App zunächst die ARD Mediathek mit dem Sendungstitel ab. Danach sucht sie über Cinemeta nach einem passenden Querformat oder Poster bei MetaHub. Bei Bedarf folgen die [TVmaze-API](https://www.tvmaze.com/api) und die Titelsuche von IMDb. Für IMDb und Cinemeta muss der normalisierte Titel eindeutig passen. Bei TVmaze akzeptiert sie einen eindeutigen gleichnamigen Treffer oder bei mehreren Treffern einen eindeutigen deutschsprachigen. Das Bild kann ein Serienposter sein. Danach sucht die App mit dem Titel und gegebenenfalls dem Serientitel in der deutschen Wikipedia nach einer Artikelvorschau. Ohne Treffer bleibt das Senderkürzel oder Logo. Die ausgewählten und zeitlich aufbereiteten Programmdaten von [TVmaze](https://www.tvmaze.com/) unterliegen [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Bildrechte sind separat zu prüfen.

 Optional kann für private Builds ein TMDB-Lese-Token als `TMDB_TOKEN` in ~/.gradle/gradle.properties gesetzt werden. Dann wird für Sendungen ohne Bild mit Start um 20:15 oder 20:25 Uhr der Titel an TMDB übermittelt. Der erste Treffer kann unzutreffend sein. Das Token ist aus der APK auslesbar. Keine so konfigurierte APK veröffentlichen.

## Gerätewechsel und Updates

Unter Einstellungen → Sichern exportiert die App Senderauswahl, Reihenfolge, Favoriten, Programmquellen und Schauplan als JSON. Die Datei enthält Quellen im Klartext und gehört an einen geschützten Ort. Beim ersten Start oder in den Einstellungen kannst du eine eigene Sicherung auswählen. Die App ergänzt vorhandene Quellen und gemerkte Sendungen, übernimmt Auswahl und Reihenfolge und lädt das Programm neu.

Beim Start fragt die App höchstens einmal täglich das neueste GitHub-Release ab. Bei einer höheren Versionsnummer und passender APK erscheint am Zahnrad ein roter Punkt. Der Download öffnet sich über HTTPS im Browser. Android prüft bei der Installation, ob die Signatur zum vorhandenen Paket passt. Für Builds ohne Versionsprüfung `-PcheckReleases=false` verwenden.

## Lizenz

Der eigene Quellcode steht unter der MIT-Lizenz. Google Sans Flex steht unter der SIL Open Font License in app/src/main/assets/OFL.txt. Die Figcraft-Datei, Vorschauen, Marken, Bilder und Programmdaten sind von der Quellcodelizenz ausgenommen.
