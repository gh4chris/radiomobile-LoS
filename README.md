# Radio Mobile für Windows: Deutsche Anleitung

**Original-Tutorial:** [Radio Mobile Tutorial von pizon.org](https://pizon.org/radio-mobile-tutorial/index.html)

> **Deutsche Fassung des historischen Tutorials von 2016.** Alle Screenshots liegen in diesem Paket lokal vor. Die beschriebenen Programmversionen, Menüs und Downloadadressen können heute abweichen.

## Inhaltsverzeichnis

1. [Einführung](#1-einführung)
2. [Radio Mobile installieren](#2-radio-mobile-installieren)
3. [Höhendaten beschaffen](#3-höhendaten-beschaffen)
4. [Höhendaten installieren](#4-höhendaten-installieren)
5. [Eine Karte erstellen](#5-eine-karte-erstellen)
6. [Systeme und Netzwerke](#6-systeme-und-netzwerke)
7. [Antennendiagramme erstellen](#7-antennendiagramme-erstellen)
8. [Funkabdeckung darstellen](#8-funkabdeckung-darstellen)
9. [Punkt-zu-Punkt-Verbindung](#9-punkt-zu-punkt-verbindung)
10. [Nützliche Links](#10-nützliche-links)

## 1. Einführung

Radio Mobile ist ein kostenloses, leistungsfähiges Programm zur Darstellung von Funkabdeckung und zur Vorhersage der Leistungsfähigkeit von Funksystemen. Mithilfe frei verfügbarer Geländehöhendaten erstellt es virtuelle Karten in Graustufen, Röntgenoptik oder Regenbogenfarben. Auch 3D- und stereoskopische Ansichten sowie virtuelle Überflüge sind möglich. Hintergrundbilder lassen sich mit eingescannten Karten, Satellitenbildern und MapQuest-Karten kombinieren, um möglichst genaue Prognosekarten zu erstellen. Radio Mobile ist über die [offizielle Website](http://www.cplus.org/rmw/english1.html) erhältlich.

Als ich Radio Mobile zum ersten Mal benutzte, musste ich viel Zeit mit der Dokumentation verbringen, um seine Funktionen zu verstehen. Nachdem ich mich eingearbeitet hatte, wollte ich meine Erfahrungen weitergeben. Diese Anleitung führt dich durch Download, Installation, Beschaffung der Höhendaten und erste Funkabdeckungsberechnungen. Nach der Einarbeitung lässt sich die Software leicht bedienen. Als Betreiber eines drahtlosen Internetdienstes habe ich damit Funkabdeckung und Funkstrecken für Kunden geplant. Die Ergebnisse waren mit denen teurer kommerzieller Programme meiner Hardwarelieferanten vergleichbar.

Radio Mobile wird laufend weiterentwickelt. Fehlende Funktionen können daher möglicherweise später ergänzt werden. Ich bin lediglich Anwender, nicht Entwickler. Fragen zur Software selbst sollten an den Autor [Roger Coudé](mailto:ve2dbe@yahoo.ca) gehen.

### Wichtige Hinweise

Ich stehe in keiner Verbindung zum Entwickler. Einzelne Fragen kann ich möglicherweise beantworten, aber keinen technischen Support leisten. Die frühere [Yahoo-Diskussionsgruppe](http://groups.yahoo.com/group/Radio_Mobile_Deluxe) könnte hilfreich sein. Rückmeldungen zur Verbesserung dieser Anleitung sind willkommen, ebenso [Fragen und Kommentare](http://www.pizon.org/contact-form.php).

Quellen: [Radio Mobile](http://www.cplus.org/rmw/english1.html), [Yahoo-Gruppe](http://groups.yahoo.com/group/Radio_Mobile_Deluxe), [PE1MEW](http://radiomobile.pe1mew.nl/), [G3TVU](http://www.g3tvu.co.uk/Radio_Mobile.htm).

## 2. Radio Mobile installieren

Es gibt zwei Möglichkeiten: einen fertigen Installer von der Website des Autors dieser Anleitung verwenden oder einzelne komprimierte Dateien von der [Radio-Mobile-Website](http://www.cplus.org/rmw.asp) beziehungsweise vom [QSL.net-Spiegel](http://www.qsl.net/ve2dbe/english1.html) herunterladen.

### Installation mit Installer

Der Installer ist die einfachste Methode. Lade ihn aus dem [Dateibereich](http://www.pizon.org/files/index.html) herunter und starte ihn mit einem Doppelklick. Das Programm wird unter `C:\Program Files\Radio Mobile Deluxe <version>` installiert, wobei `<version>` die jeweilige Versionsnummer bezeichnet. Desktopverknüpfung, Startmenüeintrag und Deinstallationsprogramm werden angelegt.

### Installation aus Einzeldateien

Dafür brauchst du ein Programm zum Entpacken von ZIP-Dateien. Bei Windows ME und neueren Versionen ist eine entsprechende Funktion bereits vorhanden. Für Windows 95, 98 oder NT 4.0 muss zusätzliche Software installiert werden. [7-Zip](http://www.7-zip.org) ist kostenlos, quelloffen und kann zahlreiche Archivformate verarbeiten.

1. Erstelle `C:\Temp` für die Downloads und `C:\rmw` als Programmverzeichnis.
2. Lade sämtliche Dateien von der Downloadseite nach `C:\Temp`.
3. Entpacke sie mit 7-Zip nach `C:\rmw`.
4. Erstelle eine Desktopverknüpfung auf `C:\rmw\RMWDLX.exe`.
5. Starte das Programm über diese Verknüpfung.

Falls beim Start ein Fehler erscheint, müssen möglicherweise die Visual-Basic-Laufzeitbibliotheken installiert werden. Diese waren über die Downloadseite oder Microsoft erhältlich.

![Abbildung 1: radio-mobile-default.png](bilder/radio-mobile-default.png)

*Abbildung 1: radio-mobile-default.png.*


## 3. Höhendaten beschaffen

Bevor du mit Radio Mobile Karten berechnen kannst, benötigst du Geländehöhendaten für dein Untersuchungsgebiet. Unterstützte Formate sind unter anderem **SRTM**, **DTED** und **GTOPO30**. Viele dieser Daten sind kostenlos erhältlich.

### Automatisch bei Bedarf herunterladen

Standardmäßig lädt Radio Mobile fehlende Höhendaten aus dem Internet nach. Damit sie für spätere Kartenberechnungen nicht erneut geladen werden müssen, wähle **Options → Internet**. Im Dialog gibt es die Bereiche **SRTM, Toporama, Terraserver, LANDSAT und Web Update**.

Aktiviere in jedem Bereich **„Download from Internet if a file is not found on local path and keep a local copy“**. Dadurch bleiben heruntergeladene Daten lokal gespeichert. Das Speicherverzeichnis kann auch auf einem Netzlaufwerk liegen, damit mehrere Benutzer dieselben Daten nutzen können.

![Abbildung 2: Originalbild](bilder/internet-options.png)

*Abbildung 2: Originalbild.*


### Höhendaten manuell herunterladen

Eine manuelle Installation ist nützlich, wenn du Radio Mobile auf einem Laptop ohne Internet im Gelände einsetzen willst oder bereits eigene Höhendaten besitzt.

### GTOPO30

GTOPO30 ist ein vom [USGS](http://www.usgs.gov) entwickeltes digitales Höhenmodell mit einer Auflösung von **30 Bogensekunden**. Die ursprüngliche [Downloadseite](http://edc.usgs.gov/products/elevation/gtopo30/gtopo30.html) zeigte eine in Rasterfelder unterteilte Weltkarte. Wähle das Feld deiner Region, öffne die zugehörige Downloadseite und lade das Archiv im Format `.tar.gz` herunter. Wie du es mit 7-Zip entpackst, steht im nächsten Kapitel.

![Abbildung 3: GTOPO30-Startseite](bilder/gtopo30-main-page.png)

*Abbildung 3: GTOPO30-Startseite.*
  


![Abbildung 4: GTOPO30-Downloadseite](bilder/gtopo30-download-page.png)

*Abbildung 4: GTOPO30-Downloadseite.*


### DTED

Radio Mobile unterstützt auch DTED-Höhendaten. Seit höher aufgelöste SRTM-Daten verfügbar sind, wird DTED seltener eingesetzt, kann aber für Offlineprojekte nützlich sein. Die ursprüngliche [NGA-Downloadseite](http://geoengine.nga.mil/muse-cgi-bin/rast_roam.cgi) war komplizierter zu bedienen:

1. Breiten- und Längengrad eingeben.
2. Unter **Available Product Levels** die Option **DTED Level 0** wählen.
3. **Raster Roam** anklicken, um die Karte zu erzeugen.
4. Gegebenenfalls Bildgröße, Zoom und Kartenausschnitt anpassen.
5. Ganz unten **Raster Exporter** wählen und die erstellte Datei herunterladen.
6. Anschließend auf **Delete** klicken, um die erzeugte Datei vom Server zu entfernen.

![Abbildung 5: NGA Raster Roam](bilder/nga-raster-roam.png)

*Abbildung 5: NGA Raster Roam.*


## 4. Höhendaten installieren

### Kurzanleitung für 7-Zip

GTOPO30- und DTED-Dateien können als `.tar.gz` vorliegen. Ein solches Archiv wird auch *Tarball* genannt.

1. Starte [7-Zip](http://www.7-zip.org). 

![Abbildung 6: Hauptfenster](bilder/7-zip-main.png)

*Abbildung 6: Hauptfenster.*

2. Schalte mit **F9** oder **View → 2 Panel** auf die Zweifensteransicht. 

![Abbildung 7: Zweifensteransicht](bilder/7-zip-2-panels.png)

*Abbildung 7: Zweifensteransicht.*

3. Suche im linken Fenster die heruntergeladene Datei und öffne sie mit Doppelklick. Öffne den enthaltenen Tarball erneut mit Doppelklick. 

![Abbildung 8: Archivinhalt](bilder/7-zip-load-tarball.png)

*Abbildung 8: Archivinhalt.*

4. Bei einer Datei namens `w100n90.tar.gz` lege vor dem Entpacken mit **F7** beziehungsweise **Create Folder** einen Ordner `w100n90` an.
5. Wähle links **Edit → Select All**, danach **Extract**. 

![Abbildung 9: Entpackdialog](bilder/7-zip-extract.png)

*Abbildung 9: Entpackdialog.*

6. Nach dem Entpacken sollte die Ansicht wie in 

![Abbildung 10: Fertig entpackte Höhendaten](bilder/7-zip-finish.png)

*Abbildung 10: Fertig entpackte Höhendaten.*.

### DTED-Daten entpacken

Bei ZIP-Dateien von der NGA ist die Verzeichnisstruktur etwas anders und das Entpacken einfacher. Öffne die ZIP-Datei im linken Fenster von 7-Zip, markiere den Ordner `dted`, klicke auf **Extract** und gib den Zielpfad an. Wenn du nach `C:\Program Files\Radio Mobile Deluxe` entpackst, legt 7-Zip dort einen Unterordner `dted` an. So lässt sich Radio Mobile später leicht auf diese Daten einstellen.

### Radio Mobile konfigurieren

1. Öffne **Options → Elevation Data**. 

![Abbildung 11: Standardeinstellungen](bilder/radio-mobile-elevation-data-default.png)

*Abbildung 11: Standardeinstellungen.*

2. Wähle **Extract elevation data directly from database**.
3. Lege für jede gewünschte Datenebene den Datentyp und über **Browse** den Speicherpfad fest.
4. Radio Mobile unterstützt bis zu **fünf Höhendatenebenen**, nach Qualität geordnet. Auch gemeinsam genutzte Daten auf einem Netzlaufwerk sind möglich.
5. Bestätige mit **OK**.

Eine Konfiguration mit GTOPO30 als erster und DTED als zweiter Ebene zeigt 

![Abbildung 12: angepasste Einstellungen](bilder/radio-mobile-elevation-data.png)

*Abbildung 12: angepasste Einstellungen.*


## 5. Eine Karte erstellen

Nachdem die Höhendaten eingerichtet sind, kannst du Karten erzeugen. Öffne **File → Map Properties**. Entferne zunächst das Häkchen bei **Ignore missing files** und stelle sicher, dass SRTM als Datenquelle gewählt ist. Radio Mobile zeigt dann an, welche SRTM-Dateien fehlen, damit du sie nachladen kannst. Da die SRTM-Abdeckung Lücken hat, sind möglicherweise nicht alle Dateien erhältlich. Aktiviere **Ignore missing files** erst wieder, nachdem du möglichst viele Lücken geschlossen hast.

![Abbildung 13: Karteneigenschaften](bilder/map-properties.png)

*Abbildung 13: Karteneigenschaften.*


Lege den Kartenmittelpunkt, die Bildgröße in Pixeln sowie Breite und Höhe in Kilometern fest und klicke auf **Apply**. Nach wenigen Sekunden wird die Karte gezeichnet.

![Abbildung 14: GTOPO30-Beispielkarte](bilder/sample-gtopo30-map.png)

*Abbildung 14: GTOPO30-Beispielkarte.*
  


![Abbildung 15: SRTM-Beispielkarte](bilder/sample-srtm-map.png)

*Abbildung 15: SRTM-Beispielkarte.*


Die folgende Abbildung zeigt, was passieren kann, wenn du beim Entpacken der GTOPO30-Daten den Hinweis zu WinZip ignorierst:

![Abbildung 16: Fehlerhafte GTOPO30-Karte](bilder/bad-gtopo30.png)

*Abbildung 16: Fehlerhafte GTOPO30-Karte.*


Keine Panik, falls deine Karte so aussieht. Lies den Hinweis auf der [GTOPO30-Downloadseite](http://edc.usgs.gov/products/elevation/gtopo30/gtopo30.html) erneut, entpacke die Dateien nochmals und erstelle die Karte neu. Mit 7-Zip tritt dieses Problem nicht auf.

![Abbildung 17: WinZip-Einstellung zur TAR-Zeilenumwandlung](bilder/winzip-tar-conversion.png)

*Abbildung 17: WinZip-Einstellung zur TAR-Zeilenumwandlung.*
 Um das Problem mit WinZip zu vermeiden, deaktiviere die Option **TAR file smart CR/LF conversion** (das Häkchen entfernen).

Wenn alles richtig eingerichtet ist, solltest du Karten wie in den Screenshots erstellen können. Für dieselben Beispielkarten brauchst du natürlich die Geländedaten von Nord-Michigan.

Zusätzliche Bilder lassen sich über **Edit → Merge pictures...** mit den Radio-Mobile-Karten kombinieren.

![Abbildung 18: Bilder zusammenführen](bilder/merge-pictures.png)

*Abbildung 18: Bilder zusammenführen.*
  


![Abbildung 19: MapQuest Add](bilder/mapquest-add.png)

*Abbildung 19: MapQuest Add.*
  


![Abbildung 20: MapQuest Copy](bilder/mapquest-copy.png)

*Abbildung 20: MapQuest Copy.*
  


![Abbildung 21: MapQuest Multiply](bilder/mapquest-multiply.png)

*Abbildung 21: MapQuest Multiply.*


Das Erstellen von Karten ist nur eine Stärke von Radio Mobile. Seine Hauptaufgabe ist die Vorhersage von Reichweite, Abdeckung und Zuverlässigkeit von Funksystemen. Dafür werden im nächsten Kapitel Funknetze und Systeme eingerichtet.

## 6. Systeme und Netzwerke

Bevor Radio Mobile die Funkleistung darstellen kann, musst du Netzwerke und die darin verwendeten Funksysteme definieren. Je nach Anwendung reicht ein Netz mit einem System oder du benötigst mehrere Netze mit unterschiedlichen Systemen.

Für diese Anleitung verwenden wir ein Netz mit den lizenzfrei nutzbaren **802.11b-Frequenzen** und einigen Beispielsystemen, die später zur Erstellung der Funkkarten dienen.

Öffne **File → Networks Properties**. 

![Abbildung 22: Netzwerkeigenschaften](bilder/networks-properties.png)

*Abbildung 22: Netzwerkeigenschaften.*


Standardmäßig ist **Net 01** ausgewählt. Ändere den Netznamen auf `802.11b`. Trage als **Minimum frequency** den Wert `2412` (Kanal 1) und als **Maximum frequency** den Wert `2462` ein. **Achtung: Frequenzen in MHz eingeben, nicht in GHz!** Sonst werden die Berechnungen völlig falsch.

Klicke auf **Systems**. 

![Abbildung 23: Beispielsysteme](bilder/networks-properties-systems.png)

*Abbildung 23: Beispielsysteme.*


Die im Beispiel verwendete Datei [`radiosys.dat`](http://www.pizon.org/files/radiosys.dat.zip) kannst du herunterladen und in dein Radio-Mobile-Verzeichnis kopieren. Nach einem Neustart erscheinen drei Systeme und das Beispielnetz.

Die Beispielwerte beruhen auf Geräten von Young Design, Inc. aus Falls Church, Virginia, einem Anbieter lizenzfreier Funktechnik. Die Antennenhöhe für **CPE** und **Bridge** beträgt 20 Fuß (6,6 m), beim **Access Point** 49 Fuß (15 m). Die Kabeldämpfung wurde mit **Times Microwave LMR-400** berechnet. Als Antennen sind vorgesehen: Access Point mit 12-dBi-Rundstrahler, CPE mit 24-dBi-Gitterparabolantenne und Bridge mit 18-dBi-Patchantenne. Das sind ausschließlich Demonstrationswerte.

Ordne die Einheiten nun dem Netz zu: Klicke auf **Membership** und markiere die gewünschten Geräte. Für dieses Tutorial müssen **Access Point, CPE, Bridge1 und Bridge2** Mitglieder des Netzes sein.

![Abbildung 24 (Netzwerkkapitel): Netzmitgliedschaft](bilder/networks-properties-membership.png)

*Abbildung 24 (Netzwerkkapitel): Netzmitgliedschaft.*


## 7. Antennendiagramme erstellen

Radio Mobile enthält vier grundlegende Antennendiagramm-Dateien. In der Praxis möchtest du meist eigene Diagramme für die tatsächlich verwendeten Antennen erstellen. Das ist nicht schwierig, erfordert aber einige Hilfsmittel:

- Tabellenkalkulation wie Microsoft Excel, [OpenOffice.org](http://download.openoffice.org/2.0.4/index.html) oder [Gnumeric](http://www.gnome.org/projects/gnumeric/downloads.shtml). Die beiden letztgenannten Programme sind kostenlos und laufen unter Windows und Linux. Die Tabellen können auch in [Google Tabellen](http://docs.google.com) geöffnet werden, wobei die Grafik möglicherweise nicht angezeigt wird.
- Texteditor, beispielsweise Notepad oder [Crimson Editor](http://www.crimsoneditor.com).
- Eine der zwei Tabellen aus dem [Dateibereich der früheren Radio-Mobile-Yahoo-Gruppe](http://groups.yahoo.com/group/Radio_Mobile_Deluxe/files/).
- Antennendiagramm-Dateien oder technische Antennendaten. Viele Hersteller stellen Diagramme bereit, jedoch nicht im Radio-Mobile-Format. Die darin enthaltenen Daten kannst du dennoch verwenden.

### Eigenes Diagramm anlegen

1. Öffne die vorbereitete Tabelle in deiner Tabellenkalkulation.
2. Du siehst Spalten mit den Bezeichnungen **Angle, Gain, Azimuth, Att(dB)** und **Diag data**.
3. Trage die Dämpfungswerte deiner Antenne in **10°-Schritten** in die Spalte **Att(dB)** ein.
4. Kopiere anschließend die Werte aus **Spalte B, Gain (dB)** in eine neue Textdatei. Die ersten beiden Zeilen der Spalte nicht mitkopieren, sondern nur die Zahlenwerte.
5. Speichere die Textdatei mit der Endung **`.ant`** im Radio-Mobile-Verzeichnis.
6. Beim nächsten Start von Radio Mobile steht das neue Antennendiagramm zur Verfügung.

Damit ist Radio Mobile für die nächsten Schritte eingerichtet.

## 8. Funkabdeckung darstellen

Mit einem richtig eingerichteten Radio Mobile kannst du nun in wenigen Minuten Abdeckungskarten berechnen.

### Beispielkarte erzeugen

Öffne **File → Map Properties** und trage ein:

| Einstellung | Wert |
|---|---|
| Längengrad | `-84.48822` |
| Breitengrad | `45.62303` |
| Bildbreite | `1000` Pixel |
| Bildhöhe | `1000` Pixel |
| Kartenhöhe | `15` km |

Wähle mindestens eine Höhendatenquelle und klicke auf **Extract**.

![Abbildung 24 (Abdeckungskapitel): Beispiel-Karteneigenschaften](bilder/example-map-properties.png)

*Abbildung 24 (Abdeckungskapitel): Beispiel-Karteneigenschaften.*
  


![Abbildung 25: Beispielkarte](bilder/example-map.png)

*Abbildung 25: Beispielkarte.*


### Einheiten eintragen

Öffne **Edit → Unit Properties** (letzter Menüpunkt). Klicke auf **Enter LAT LON or QRA** und gib für den Access Point **84° 29′ 17,6″ W** und **45° 37′ 22,9″ N** ein. Klicke auf **Apply**. Benenne `Unit 01` in **Access Point** um.

Lege anschließend diese Einheiten an:

| Längengrad | Breitengrad | Name |
|---|---|---|
| 84° 29′ 37,4″ W | 45° 38′ 16,7″ N | CPE |
| 84° 27′ 5,3″ W | 45° 43′ 36,4″ N | Bridge1 |
| 84° 28′ 47,2″ W | 45° 37′ 43,2″ N | Bridge2 |

![Abbildung 26: Einheiteneigenschaften](bilder/units-properties.png)

*Abbildung 26: Einheiteneigenschaften.*


### Abdeckung berechnen

1. Öffne **Tools → Radio Coverage → Single Polar**. 

![Abbildung 27: Abdeckungsdialog](bilder/tools-radio-coverage-single-polar.png)

*Abbildung 27: Abdeckungsdialog.*

2. Stelle **Centre unit = Access Point**, **Mobile unit = CPE** und **Network = 802.11b** ein. Wenn die Einheiten nicht erscheinen, prüfe die Netzwerkauswahl.
3. Aktiviere unter **Plot** alle drei Optionen. **Rainbow coverage** zeigt verschiedene Signalstärken in unterschiedlichen Farben.
4. Stelle **Threshold** auf **dBm**, **From** auf `-73` und **To** auf `-43`.
5. Stelle sicher, dass die Antennendiagramm-Datei **`omni.ant`** ausgewählt ist.
6. Klicke auf **Apply** und bestätige die Umwandlung der Karte in Graustufen mit **Yes**.

Nach einigen Sekunden erscheint die Abdeckungskarte.

![Abbildung 28: Beispiel einer Funkabdeckung](bilder/example-plot.png)

*Abbildung 28: Beispiel einer Funkabdeckung.*


Wenn das Programm fragt, ob die Abdeckung behalten werden soll, wähle die zweite Option **Keep in New Image** und bestätige mit **OK**. So wird eine neue Karte erzeugt.

![Abbildung 29: Abdeckung in neuem Bild behalten](bilder/keep-in-new-picture.png)

*Abbildung 29: Abdeckung in neuem Bild behalten.*


Mit **View → Show Networks** kannst du die Standorte der Einheiten des gewählten Netzes in der Abdeckungskarte anzeigen. Das hilft bei Standortuntersuchungen. Für mehr Kartendetails wähle **Edit → Merge from Mapblast → Multiply**. Das Ergebnis kombiniert die Funkabdeckung mit einer Mapblast-Karte.

![Abbildung 30: Beispiel für Mapblast-Überlagerung](bilder/example-mapblast-merge.png)

*Abbildung 30: Beispiel für Mapblast-Überlagerung.*


Nach Erfahrung des Autors sind solche Karten bereits mit den allgemeinen Antennendiagrammen von Radio Mobile sehr genau. Im nächsten Kapitel wird die Berechnung einer Punkt-zu-Punkt-Verbindung behandelt.

## 9. Punkt-zu-Punkt-Verbindung

Eine Punkt-zu-Punkt-Verbindung (PtP) zu berechnen ist ähnlich einfach wie eine Abdeckungskarte zu erstellen, erfordert aber einige zusätzliche Schritte.

Erstelle zunächst eine Karte mit dem Mittelpunkt **84,46554° W / 45,67827° N**, **1000 × 1000 Pixeln** und **15 km Kartenhöhe**.

![Abbildung 31: Beispielkarte](bilder/example-map.png)

*Abbildung 31: Beispielkarte.*


Öffne **File → Unit Properties** und deaktiviere **CPE** und **Access Point**, indem du bei **Enabled** das Häkchen entfernst. Das ist nicht zwingend nötig, macht die Darstellung aber übersichtlicher. Auf der Karte sollten nun **Bridge1** und **Bridge2** erscheinen. Diese bilden die Endpunkte der Punkt-zu-Punkt-Strecke.

Öffne **Tools → Radio Link**, um das Streckenprofil anzuzeigen.

![Abbildung 32: Funkstreckenprofil](bilder/radio-link.png)

*Abbildung 32: Funkstreckenprofil.*


Hier siehst du das Höhenprofil der Funkstrecke sowie die **erste und zweite Fresnelzone**. Über das Menü **View** kannst du die Endpunkte vertauschen und untersuchen, wie sich das Gelände aus beiden Richtungen auf die Verbindung auswirkt. Das kann bei der Fehlersuche hilfreich sein.

### Profil nach RmPath exportieren

1. Öffne **Edit → Export to → RmPath**. 

![Abbildung 33: Export](bilder/export-path-profile.png)

*Abbildung 33: Export.*

2. Gib einen Namen für das Profil ein und klicke auf **Save**. 

![Abbildung 34: Speichern](bilder/save-profile.png)

*Abbildung 34: Speichern.*

3. Das Profil wird gespeichert und **RmPath** geöffnet. Dort erhältst du eine vergrößerte Ansicht der Fresnelzone. 

![Abbildung 35: RmPath](bilder/rmpath.png)

*Abbildung 35: RmPath.*


**Achtung:** Diese Darstellung berücksichtigt weder Baumbewuchs noch Gebäude. Sie zeigt die Funkstrecke anhand des Geländeprofils.

Dieses Tutorial soll einen schnellen Einstieg ermöglichen. Radio Mobile bietet viele weitere Funktionen. Am besten lernst du das Programm kennen, indem du einige GPS-Positionen aufnimmst und verschiedene Einstellungen ausprobierst. Hilfreich ist es auch, Netze, Systeme und Einheiten mit den Geräten einzurichten, die du tatsächlich einsetzen möchtest. Nach meiner Erfahrung liefert Radio Mobile in etwa **80 % der Fälle** zutreffende Ergebnisse.

Ich hoffe, die Anleitung war hilfreich. Verbesserungsvorschläge kannst du über das [Kontaktformular](http://www.pizon.org/contact-form.php) oder die frühere [Radio-Mobile-Yahoo-Gruppe](http://groups.yahoo.com/group/Radio_Mobile_Deluxe) einreichen.

## 10. Nützliche Links

1. [Offizielle Radio-Mobile-Website](http://www.cplus.org/rmw/english1.html)
2. [Radio Mobile Deluxe Yahoo-Diskussionsgruppe](http://groups.yahoo.com/group/Radio_Mobile_Deluxe)
3. [Radio-Mobile-Informationen bei PE1MEW](http://radiomobile.pe1mew.nl/)
4. [Radio-Mobile-Informationen bei G3TVU](http://www.g3tvu.co.uk/Radio_Mobile.htm)
5. [7-Zip](http://www.7-zip.org)
6. [Visual-Basic-Laufzeitbibliotheken](http://tinyurl.com/37lyd)
7. [United States Geological Survey](http://www.usgs.gov)
8. [WinZip](http://www.winzip.com)
9. [Apache OpenOffice herunterladen](https://www.openoffice.org/download/)
10. [Gnumeric](http://www.gnumeric.org)
11. [Google Tabellen](https://docs.google.com/spreadsheets/u/0/)
12. [Crimson Editor](http://www.crimsoneditor.com)
13. [Dateibereich der Radio-Mobile-Deluxe-Yahoo-Gruppe](http://groups.yahoo.com/group/Radio_Mobile_Deluxe/files/)

---

**Quelle:** [pizon.org: Radio Mobile Tutorial](https://pizon.org/radio-mobile-tutorial/index.html), Copyright 2016. Übersetzung auf Basis der vom Nutzer bereitgestellten HTML-Seiten. Historische Menübezeichnungen, Links und Zahlen wurden beibehalten; ihre aktuelle Gültigkeit wurde nicht geprüft.

---

## 11. Die besten Standorte für einen Funkrepeater finden

*Deutsche Übersetzung der französischen Anleitung „Chercher les meilleurs sites“ von Roger Coudé (VE2DBE). Das Beispiel zeigt, wie Radio Mobile einen geeigneten Repeaterstandort anhand mehrerer Versorgungsziele ermittelt.*

**Originalquelle:** [Chercher les meilleurs sites](https://www.ve2dbe.com/cherchersites.html) · [Hauptseite VE2DBE](https://www.ve2dbe.com/index.html)

### Ausgangssituation

Entlang einer Straße wird eine Veranstaltung geplant, bei der in regelmäßigen Abständen medizinische Hilfe verfügbar sein muss. Dafür soll ein **UHF-Funknetz mit einem Repeater** eingerichtet werden.

Die passenden Funkparameter werden in Radio Mobile eingegeben. Zunächst erscheint ein Standort auf einem Berggipfel als funktechnisch ideal. Weil jedoch keine Straße zum Gipfel führt, ist diese Lösung praktisch nicht umsetzbar.

**Die Frage lautet deshalb:** Wo kann der Repeater so aufgestellt werden, dass eine möglichst gute Funkversorgung entsteht und der Standort gleichzeitig erreichbar bleibt?

![Ausgangssituation entlang der Straße](bilder/standortsuche/sites1.jpg)

*Ausgangssituation: Entlang der Straße sollen mehrere Sicherheits- beziehungsweise Versorgungsstandorte über Funk erreicht werden.*

### Vorbereitung: UHF-Netz und Versorgungsstandorte

Die erforderlichen Einstellungen werden vorgenommen, um ein repeatergestütztes UHF-Funknetz zu modellieren. Die folgenden fünf Originalabbildungen zeigen die Konfiguration und die berücksichtigten Standorte.

![Vorbereitung des Funknetzes, Ansicht 1](bilder/standortsuche/sites6.gif)

![Vorbereitung des Funknetzes, Ansicht 2](bilder/standortsuche/sites7.gif)

![Vorbereitung des Funknetzes, Ansicht 3](bilder/standortsuche/sites8.gif)

![Vorbereitung des Funknetzes, Ansicht 4](bilder/standortsuche/sites9.gif)

![Vorbereitung des Funknetzes, Ansicht 5](bilder/standortsuche/sites10.gif)

### Schritt 1: Geländedarstellung erzeugen

Mit **„Nouvelle image“ (Neues Bild)** wird eine schattierte, plastisch wirkende Geländedarstellung erzeugt, die im Original als „Mondlandschaft“ bezeichnet wird.

![Schattierte Geländedarstellung](bilder/standortsuche/sites2.jpg)

### Schritt 2: Standortsuche starten

Über **„Chercher les meilleurs sites“ (Die besten Standorte suchen)** wird das gewünschte Funknetz ausgewählt.

![Auswahl des Funknetzes für die Standortsuche](bilder/standortsuche/sites5.gif)

### Schritt 3: Mögliche Repeaterpositionen untersuchen

Radio Mobile erzeugt Darstellungen, die zeigen, welche Repeaterpositionen aus Sicht der einzelnen Sicherheits- beziehungsweise Versorgungsstandorte geeignet sind.

![Mögliche Repeaterstandorte](bilder/standortsuche/sites3.jpg)

### Schritt 4: Gesamtabdeckung bewerten

Für **jede Position auf der Karte** wird die gesamte Funkversorgungsleistung bewertet. Dabei werden die zwölf zu versorgenden Standorte nacheinander berücksichtigt: zuerst Standort 1, dann Standort 2 und so weiter bis Standort 12.

Im Beispiel ist ein Kartenpixel markiert, von dem aus **7 der 12 Standorte** erreicht werden können. Die Abdeckungsquote beträgt damit rund **58 %**. Dieser Kartenpunkt erhält die entsprechende Farbe aus der Bewertungsskala.

![Farbhistogramm zur Bewertung der Standortabdeckung](bilder/standortsuche/histogram.gif)

### Schritt 5: Ergebnis als farbige Karte darstellen

Anschließend wird eine abschließende Karte mit einem farbigen Histogramm erzeugt. Die Farben machen sichtbar, wie gut sich die einzelnen möglichen Repeaterpositionen für die Versorgung der zwölf Standorte eignen.

![Ergebnis der Standortsuche mit farbiger Bewertung](bilder/standortsuche/sites4.jpg)

### Schritt 6: Repeater an den ausgewählten Standort verschieben

Der Repeater kann nun auf den ermittelten Kartenpunkt gesetzt werden. Die erneute Überprüfung bestätigt, dass **7 von 12 Standorten** erreicht werden, wie zuvor berechnet.

![Kontrolle der Abdeckung, erste Ansicht](bilder/standortsuche/pixel1.gif)

### Schritt 7: Praktisch erreichbaren Standort wählen

**Treffer!** Der Repeater lässt sich ganz in der Nähe der Straße aufstellen. Damit wird eine funktechnisch brauchbare Lösung gefunden, die anders als der ursprüngliche Berggipfel auch praktisch erreichbar ist.

![Repeaterstandort in Straßennähe](bilder/standortsuche/sites11.jpg)

![Kontrolle der Abdeckung, zweite Ansicht](bilder/standortsuche/pixel2.gif)

### Fazit der Standortsuche

Die Standortsuche berücksichtigt nicht nur die theoretisch beste Funkposition, sondern ermöglicht die Auswahl eines **praktisch zugänglichen Kompromisses**. Im Beispiel erreicht der ausgewählte Repeaterstandort sieben der zwölf gewünschten Versorgungsstellen. Die übrigen fünf sind mit dieser einen Repeaterposition nicht abgedeckt.

**Quelle dieses Zusatzkapitels:** [Roger Coudé / VE2DBE: Chercher les meilleurs sites](https://www.ve2dbe.com/cherchersites.html). Der Originaltext ist Französisch; alle 14 zugehörigen Originalabbildungen wurden aus der bereitgestellten gespeicherten Webseite übernommen und liegen lokal vor.
