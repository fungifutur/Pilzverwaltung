# Version 1.5.125 – Testauswertungen: Gruppen zusammenfassen, Datei hochladen, archivieren

- Auf «Testgruppen beendet» hat jede Testgruppe eine Checkbox. Ausgewählte Gruppen (auch mit verschiedenen Transferdaten/Substratmischungen und Pilzarten) lassen sich mit einem Namen zu einer **Auswertung** (`AUS-JJJJ-NNNN`) zusammenfassen. Die Gruppen verschwinden dann aus der Einzelliste und stehen in der Auswertung.
- Pro Auswertung: CSV-Export der Säcke bzw. Gruppen nur dieser Auswertung, Upload einer Auswertungsdatei (PDF, Word, Excel, CSV, Text, Markdown, PNG, JPG; max. 5 MB), Herunterladen/Entfernen der Datei, einzelne Gruppen entfernen, Auswertung auflösen.
- **Archivieren** (auch ohne Datei möglich): Die Auswertung wandert in «Archivierte Auswertungen» (mit Download und «Zurückholen»). Es gehen keine Daten verloren.
- Technik: neue Sammlung `testReports` im Datenbestand (nur Metadaten); die Dateien liegen getrennt in der Tabelle `app_test_report_files` (`/api/test-reports/file?id=…`, GET/POST/DELETE, nur mit Anmeldung, Download immer als Anhang). Hinweis: Die Dateien sind nicht Teil des JSON-Tagesbackups.
- Vorherige Version 1.5.124:

# Version 1.5.124 – Testgruppen: offene Säcke sichtbar, Gruppe beenden

- Eine Testgruppe galt nur als beendet, wenn alle Säcke «kontaminiert» oder «Test beendet» waren. Hatte ein Sack einen anderen Endstatus (verbraucht, aufgebraucht, verkauft, entsorgt, archiviert), blieb die Gruppe «laufend», obwohl der Sack in keiner Liste mehr stand. Diese Endstatus zählen jetzt auch als erledigt.
- Bei laufenden Testgruppen steht neu «Noch offen: Sack-ID (Status)» und ein Button «Offene Säcke als „Test beendet“ markieren», damit sich die Gruppe abschliessen lässt.
- Vorherige Version 1.5.123:

# Version 1.5.123 – Mindestbestände drucken, kleinere Gebinde zuerst

- Auf der Seite «Mindestbestände» gibt es den Button «Mindestbestände drucken» (A4 quer): gruppiert nach Bereich wie auf dem Bildschirm, alphabetisch nach Produkt/Pilzart. Spalten: Produkt, Master/Herkunft, Variante, SKU, Mindest, Bestand, Reserve, Verkaufbar und eine leere Spalte «Gezählt». Unter dem Mindestbestand liegende Zeilen sind rot hinterlegt (⚠).
- Innerhalb desselben Produkts steht das kleinere Gebinde vor dem grösseren (z. B. 1 kg vor 2.5 kg, 100 ml vor 500 ml vor 1 l). Die Grösse wird aus der Variante, sonst aus der SKU (z. B. `…_1000g`) gelesen; ohne erkennbare Grösse steht der Eintrag zuletzt. Diese Reihenfolge gilt auch in der Bildschirmansicht.
- Vorherige Version 1.5.122:

# Version 1.5.122 – Bestandsliste: Körnerbrut

- Die Bestandsliste (Menü Kulturen → «Bestandsliste drucken») enthält jetzt auch die Sparte Körnerbrut (nach Flüssigmyzel, vorangekreuzt).
- Vorherige Version 1.5.121:

# Version 1.5.121 – Bestandsliste drucken

- Neue Seite «Bestandsliste drucken» (Menü Kulturen): Kontrollliste zum Nachzählen für Dauerkulturen, Petrischalen, Flüssigmyzel, Spritzen, Master-Spritzen, Dübel und Holzstämme; optional Substratsäcke (nur Status «im Fruchtungsraum»).
- Pro Sparte nach Status gruppiert (am durchwachsen, durchwachsen, fertig durchwachsen, beimpft, im Fruchtungsraum, im Kühlschrank, lagernd, übrige), darin alphabetisch nach Pilzart und ID. Archivierte/verbrauchte Einträge fehlen.
- Spalten: Kästchen, ID, Pilzart, Master/Herkunft, Datum, Grösse, Soll, leere Spalte «Gezählt». Es werden keine Daten gespeichert.
- Vorherige Version 1.5.120:

# Version 1.5.120 – Etikett: Herkunft statt «Unbekannt»

- Auf Etiketten (z. B. Flüssigmyzel) stand «Unbekannt», wenn die Quelle der Master-Spritze «unbekannt» war, die Herkunft (z. B. `ME-CP008`) aber eingetragen war.
- `originalSourceText` überspringt jetzt «unbekannt»-Werte, folgt der Kette auch über Master-Spritzen (Waren) und nutzt als letzte Rückfallebene das Feld Herkunft.
- Vorherige Version 1.5.119:

# Version 1.5.119 – Bestellungen per Checkbox abschliessen, Markierung wiederherstellen

- In der Bestellübersicht gibt es neben «Lieferscheine erstellen / drucken» zwei neue Buttons: «Markierung wiederherstellen (N)» und «Als abgeschlossen markieren».
- «Markierung wiederherstellen» wählt die Bestellungen des letzten Lieferschein-Drucks wieder aus (pro Browser gespeichert, nur noch aktive Bestellungen).
- «Als abgeschlossen markieren» setzt die angehakten Bestellungen nach einer Rückfrage in WooCommerce auf «completed» (`POST /api/woo/complete-orders`, max. 100). WooCommerce verschickt dabei seine normale Mail. Danach werden die Reservationen ausgebucht und die Bestellungen wandern in «Abgeschlossen / archiviert».
- Fehler je Bestellung werden angezeigt; erfolgreiche Bestellungen verlieren das Häkchen.
- Vorherige Version 1.5.118:

# Version 1.5.118 – Lieferscheine aus den Bestellungen drucken

- In der Bestellübersicht hat jede Bestellung eine Checkbox. Oben gibt es «Alle auswählen», «Keine» und «Lieferscheine erstellen / drucken (N)».
- Die Lieferscheine (A4, Adressfenster, mehrere Seiten bei langen Bestellungen) sehen aus wie im WooCommerce-Plugin «Lieferschein Fensterdruck».
- Datenschutz: Die Adressen werden erst beim Drucken live aus WooCommerce geholt (`POST /api/woo/delivery-notes`, max. 100 Bestellungen) und nirgends gespeichert.
- Vorherige Version 1.5.117:

# Version 1.5.117 – Bestellungen: schlanke Ansicht zum Umschalten

- Auf der Seite **Bestellungen** gibt es neben «Bestellübersicht» den Knopf **«Ansicht: Ausführlich / Schlank»**. Die **ausführliche Ansicht bleibt der Normalfall**; deine Wahl wird auf dem Gerät gespeichert.
- **Schlank:** Alle Bestellungen sind aufgeklappt und zeigen darunter die bestellten Produkte (mit Menge, SKU, Lagerzuordnung, «Fehlt»-Hinweis). Die Gelbfärbung bei Wunschdatum oder Bemerkung bleibt, das Wunschdatum steht rechts oben. Kunden- und interne Bemerkung erscheinen als Text, aber ohne Eingabefelder, ohne Knöpfe für Datum, Bemerkung speichern oder «Produzieren».
- Nur die Darstellung ändert sich; Daten und Logik bleiben gleich.

Vorherige Version 1.5.116:

# Version 1.5.116 – QR-Schnellscanner auch auf iPhone/iPad und Firefox

- Der **QR Schnellscanner** funktionierte nur in Chrome auf Android, weil er den eingebauten QR-Erkenner des Browsers (`BarcodeDetector`) brauchte. Safari auf iPhone/iPad und Firefox haben ihn nicht («Dieser Browser unterstützt den direkten QR-Scanner nicht»).
- Neu: Fehlt der eingebaute Erkenner, wird die mitgelieferte Bibliothek **jsQR** (Apache-2.0, `public/vendor/jsQR.js`) verwendet. Sie liest die Kamerabilder selbst; der Ablauf bleibt gleich (Scan öffnet das Scan-Fenster des Datensatzes).
- Bessere Hinweise: Fehlt der Kamera-Zugriff (HTTP statt HTTPS oder Kamera nicht freigegeben), steht jetzt ein klarer Hinweis samt Verweis auf die Kamera-Freigabe in den Browser-/iOS-Einstellungen.
- Voraussetzung bleibt: Seite über **HTTPS** und die Kamera für die Seite erlauben.

Vorherige Version 1.5.115:

# Version 1.5.115 – iPhone/iPad: Kundenvorschläge und Eingabefelder

- **Kundenvorschläge mit eigener Liste:** Die bisherige Browser-Auswahl («datalist») arbeitet auf iPhone und iPad unzuverlässig. Jetzt erscheint unter dem Feld «Kunde» eine eigene, antippbare Liste (bei «Verkauf abbuchen» und im QR-Scan-Fenster). Sie filtert beim Tippen («z» zeigt «Zukunft AG», «Zürich Bio» …) und füllt das Feld beim Antippen.
- **Kein Hineinzoomen mehr:** Auf Touch-Geräten haben alle Eingabefelder 16 px Schrift. Bei kleinerer Schrift zoomt iOS beim Antippen in die Seite, was Fenster und Listen verschiebt.

Vorherige Version 1.5.114:

# Version 1.5.114 – Verkauf per QR-Scan, Kundenvorschläge

- **QR-Scan eines Dörrpilz-Lots:** Ganz oben im Scan-Fenster steht jetzt **«Verkauf abbuchen»** mit den Feldern **Kunde** und **Anzahl** und dem Knopf «Verkauf buchen». Darunter folgen wie bisher Infos, Status und Historie. Bei einem Lot ohne Bestand erscheint stattdessen ein Hinweis.
- **Kunde ist Pflicht** (auch bei «Verkauf abbuchen» im Dörrpilz-Lager), damit jeder Verkauf rückverfolgbar ist. Die Anzahl muss eine ganze Zahl und höchstens der Bestand sein.
- **Kundenvorschläge:** Im Feld «Kunde» erscheinen bereits erfasste Kunden (aus allen gebuchten Dörrpilz-Verkäufen, auch aus dem Lieferportal) als Auswahl. Schon mit einem Buchstaben, zum Beispiel «z», wird «Zukunft AG» vorgeschlagen.

Vorherige Version 1.5.113:

# Version 1.5.113 – Eingebaute Produkte einem Bereich zuweisen

- Im Menü **WooCommerce Sync** (Karte «Lokaler Produktkatalog / Bestandsart») gibt es unter der Tabelle neu den Abschnitt **«Eingebaute Produkte ohne Bereich»**. Er listet die alten Stammdaten-Produkte, die unter «Sonstige / nicht zugeordnet» stehen, weil ihre SKU zu keinem Muster passt (z. B. Risotto/Bramata, Jerky, Reishi-Stücke, Experimentiersets).
- Pro Produkt lässt sich ein **Bereich** wählen (Dörrpilze, Körnerbrut, Substratsäcke, …). Dabei wird ein Katalogeintrag mit derselben SKU angelegt, der die Stammdaten überschreibt; das Produkt wechselt in die gewählte Gruppe.
- Der **Auto-Sync bleibt aus**, bis du ihn bewusst einschaltest (Gruppe im WooCommerce-Sync), damit die Zuordnung nichts an WooCommerce meldet.

Vorherige Version 1.5.112:

# Version 1.5.112 – Etiketten: nur Lots mit Bestand

- Beim **Dörrpilz-Etiketten drucken** erscheinen in der Lot-Auswahl nur noch Lots mit Packungen im Bestand (Menge grösser 0, nicht «verkauft»/«aufgebraucht»). Leere Lots (z. B. «0 Pack.») sind nicht mehr wählbar.
- Substratsäcke: Ist im Datumsfilter ein Datum gewählt, zu dem es keine aktiven Säcke mehr gibt, springt der Filter auf «Alle Daten» zurück (statt eine leere Liste zu zeigen). Die Daten in der Auswahl entstehen ohnehin aus den aktuell sichtbaren Säcken; es wird nichts gelöscht.

Vorherige Version 1.5.111:

# Version 1.5.111 – Lieferportal: unbekannte SKUs sind keine Fehlmenge

- Meldet das Lieferportal eine SKU, die es in der Pilzverwaltung nicht gibt (weder im Katalog noch als Lot, z. B. Frischpilze), wird sie ignoriert: keine Warnung «zu wenig Bestand». Die Antwort listet sie unter `unknown`. Echte Fehlmengen bekannter Produkte bleiben eine Warnung.

Vorherige Version 1.5.110:

# Version 1.5.110 – Dörrpilz-Verkäufe zurückbuchen

- Im Reiter **«Dörrpilz-Verkäufe»** (Ansicht «Einzelverkäufe») hat jeder direkt gebuchte Verkauf einen Knopf **«Zurückbuchen»**. Die Packungen kommen ins Lot zurück; war das Lot auf «verkauft», ist es wieder «lagernd». Der Verkauf bleibt durchgestrichen mit «zurückgebucht am …» in der Liste (Nachweis) und zählt nicht mehr in Summen und in der Lot-Zusammenfassung.
- Verkäufe, die aus dem **Lieferportal** stammen, haben den Knopf **«Lieferschein zurückbuchen»**: Er bucht den ganzen Lieferschein zurück (alle Lots, Bestand wird auch an WooCommerce gemeldet). Danach kann dieselbe Lieferscheinnummer wieder ausgebucht werden. Den Lieferschein in bexio löschst du weiterhin selbst.
- Webshop-Bestellungen haben keinen Zurückbuchen-Knopf (sie folgen der Bestellung in WooCommerce).
- Die Excel-/CSV-Liste hat eine neue Spalte **Status**.

Vorherige Version 1.5.109:

# Version 1.5.109 – Lieferportal: Händler-SKU wird der Endkunden-SKU (_h) zugeordnet

- Meldet das bexio-Lieferportal die Händler-SKU (z. B. `Post_get_20g`), sucht die Pilzverwaltung zuerst `Post_get_20g_h` und danach die SKU genau wie gemeldet. Die Antwort enthält die verwendete SKU (`usedSku`).
- Zusätzlich: Test für die Lieferportal-Schnittstelle; Kundenname ohne doppelte Leerzeichen.

Vorherige Version 1.5.108:

# Version 1.5.108 – Schnittstelle für das bexio-Lieferportal (Ausbuchung Dörrpilze)

- Neue geschützte Schnittstelle `POST /api/portal/delivery`. Das bexio-Lieferportal meldet damit beim Erstellen eines Lieferscheins die verkauften Positionen (`reference` = Lieferscheinnummer, `customer`, `date`, `items` mit `sku` und `quantity`).
- Die Pilzverwaltung bucht die Packungen **über die SKU** aus: **ältestes Lot zuerst**; Mengen, die für Webshop-Bestellungen reserviert sind, bleiben unberührt. Einfache Stückbestände (Produktkatalog) werden direkt reduziert. Ein leeres Lot wird auf «verkauft» gesetzt.
- Jede Ausbuchung erscheint im Reiter **«Dörrpilz-Verkäufe»** mit Lot, Kunde und Lieferscheinnummer (Quelle «Direkt») und wird an WooCommerce gemeldet (Bestandsabgleich wie bei Bestellungen).
- **Doppelbuchungs-Schutz:** dieselbe Lieferscheinnummer bucht nur einmal aus (Wiederholung ergibt `duplicate: true`).
- **Zu wenig Bestand:** es wird so viel ausgebucht wie vorhanden; die Antwort enthält `shortages` (SKU und fehlende Menge) als Warnung. Unbekannte SKU: `booked: 0`.
- Schutz: eigener Schlüssel in der Render-Umgebungsvariable **`PORTAL_API_TOKEN`** (als `Authorization: Bearer …`). Ohne gesetzten Schlüssel antwortet die Schnittstelle mit 503. Das App-Passwort wird nicht verwendet.
- **SKU-Zuordnung Händler/Endkunde:** Meldet das Lieferportal die Händler-SKU (z. B. `Post_get_20g`), sucht die Pilzverwaltung zuerst `Post_get_20g_h` (Endkunden-SKU) und danach die SKU genau wie gemeldet. In der Antwort steht die verwendete SKU (`usedSku`).
- Neuer serverseitiger Speicher `portalSales` (vom Browser nicht überschreibbar).

Vorherige Version 1.5.107:

# Version 1.5.107 – Pilzart bei «Verkauf abbuchen»

- Lot-Auswahl bei «Verkauf abbuchen» zeigt hinter dem Bestand die Pilzart (`x.product`); Suche nutzt den Optionstext und findet sie damit ebenfalls.

Vorherige Version 1.5.106:

# Version 1.5.106 – Dörrpilz-Verkäufe (Rückverfolgbarkeit)

- Neuer Reiter **«Dörrpilz-Verkäufe»** (Menü Verkauf, unter «Dörrpilz-Lager») für die Lebensmittelkontrolle: alle verkauften Dörrpilz-Packungen mit **Datum, Lot, Produkt, SKU, Eimer, Abpackdatum, MHD, Anzahl und Empfänger**.
- Quellen: direkt gebuchte Verkäufe («Verkauf abbuchen», Kunde) und **Webshop-Bestellungen** (Bestellnummer; der Name nur, solange er noch gespeichert ist). Grundlage sind die abgebuchten Reservierungen der Bestellungen.
- Filter nach Zeitraum, Quelle und Suchbegriff; Ansicht **«Einzelverkäufe»** oder **«Zusammenfassung pro Lot»** (verkaufte Packungen, erster/letzter Verkauf, aktueller Bestand, Empfänger).
- Export als **CSV** und **Excel** (entspricht der gewählten Ansicht und Filtern).
- Hinweis: Verkäufe vor Einführung der Reservierungen und Lots, die nicht über die App ausgebucht wurden, sind nicht enthalten.

Vorherige Version 1.5.105:

# Version 1.5.105 – Dörrpilz-Lager aufgeräumt

- **Verkauf abbuchen:** Die Lot-Auswahl zeigt nur noch **aktive** Lots. Bisher erschienen auch archivierte/aufgebrauchte Lots mit Restbestand (z. B. ein altes «LOT-2026-0034 Bestand 16» neben «LOT-2026-0034-001»), die in der Tabelle «Abgepackte Lots» nicht zu sehen waren.
- **Abgepackte Lots:** Der Knopf **«Verkaufen»** ist entfernt (Ausbuchen nur noch über «Verkauf abbuchen» mit Kunde). Die Spalte «Auswahl» ist entfernt.
- Die Karte **«Massenbearbeitung Dörrpilz-Lots»** ist entfernt.
- Die **Eimer-Liste** steht jetzt ganz unten, nach den abgepackten Lots.

Vorherige Version 1.5.104:

# Version 1.5.104 – Testgruppen laufend / beendet

- Der Reiter **«Testgruppen-Auswertung»** heisst jetzt **«Testgruppen laufend»** und zeigt nur noch Gruppen mit mindestens einem aktiven Sack.
- Neuer Reiter **«Testgruppen beendet»** (unter Substrate): Sobald **alle** Säcke einer Testgruppe «kontaminiert» oder «Test beendet» sind, wandert die Gruppe automatisch dorthin, **gebündelt nach Pilzart** (mit Summen je Pilzart: Gruppen, Säcke, Konti, Ertrag brutto/bereinigt, Ø pro Sack). Filter nach Pilzart.
- **Export für Analysen:** «Säcke als CSV» und «Säcke als Excel» (eine Zeile pro Sack mit Pilzart, Testgruppe, Substrat, Daten, Status, Tagen bis Fruchtungsraum/1. Ernte, Ertrag und allen Ernten mit Gewicht und Datum) sowie «Gruppen-Zusammenfassung (CSV)» (eine Zeile pro Gruppe). Der Export folgt dem gewählten Pilzart-Filter. CSV: Semikolon, UTF-8 (öffnet in Excel direkt).
- Der Excel-Export schreibt Zahlen jetzt als Zahlen (auch im Protokoll-Export).

Vorherige Version 1.5.103:

# Version 1.5.103 – Test-Säcke: Datum nachtragen setzt auch den Status

- **Problem:** «Datum Fruchtungsraum setzen» änderte nur das Datum. Säcke mit Status «geerntet» oder «am/fertig durchwachsen» blieben in der Liste, auch wenn die geplanten Ernten schon erreicht waren.
- **Neu:** Die Massenaktion setzt den Status auf «im Fruchtungsraum»; sind die geplanten Ernten erreicht, wird der Test sofort automatisch auf «Test beendet» gesetzt (Sack verschwindet aus der Liste).
- Auch bei Status «geerntet» greift das automatische Beenden (z. B. nach «Geplante Ernten setzen»).
- Neue Massenaktion **«Test beenden»** und Knopf «Test beenden» auch bei Status «geerntet».

Vorherige Version 1.5.102:

# Version 1.5.102 – Test-Substratsäcke: geplante Ernten, Nachtragen, SKU-Korrektur

- **Geplante Ernten:** Beim Erzeugen von Substratsäcken «für Test markieren» gibt es das Feld **«Geplante Ernten»** (Standard 2). Sobald die geplante Anzahl Ernten eingetragen ist, wird der Test-Substratsack automatisch auf **«Test beendet»** gesetzt (Meldung + Archiv-Eintrag). In der Test-Tabelle steht «x von n geplant». Ohne Angabe (0) bleibt alles wie bisher.
- **Nachtragen bei bestehenden Test-Säcken** (Reiter «Substratsäcke im Test»): neue Massenaktionen **«Datum Fruchtungsraum setzen»** und **«Geplante Ernten setzen»**; beim Eintragen einer Ernte kann jetzt auch das **Datum** gewählt werden (nachträgliche Ernten). Im Bearbeiten-Dialog der Substratsäcke sind **Datum Fruchtungsraum** und **Geplante Ernten** ebenfalls änderbar.
- **SKU-Korrektur:** Wechselt die Quelle (Körnerbrut/Flüssigmyzel/Dübel/Spritze) im Formular automatisch, z. B. weil die zuvor gewählte Körnerbrut nach dem Erstellen verbraucht ist oder weil die Suche eine andere Quelle auswählt, wird die **SKU jetzt sofort mit angepasst** (bisher nur beim Flüssigmyzel für Körnerbrut).

Vorherige Version 1.5.101:

# Version 1.5.101 – Holzstämme im lokalen Produktkatalog

- Im **lokalen Produktkatalog** (Bereich-Auswahl) gibt es jetzt **«Holzstämme»** als Kategorie (fehlte bisher; die übrigen Produktarten waren vorhanden).
- Im Reiter **Holzstämme** erscheint eine Karte **«Holzstämme als einfacher Stückbestand»** für Produkte mit Bereich «Holzstämme» und Bestandsart «einfacher Stückbestand» (Zugang/Abgang buchen, Lagerplatz). Die Karte ist nur sichtbar, wenn es solche Produkte gibt.

Vorherige Version 1.5.100:

# Version 1.5.100 – Sync-Protokoll durchsuchbar

- Das Sync-Protokoll (WooCommerce-Bereich) zeigt jetzt die **200 neuesten Einträge** (bisher 30), mit **Suchfeld** (SKU oder Meldung) und Filter **«Nur Probleme»** / «Nur ok». Darüber steht die Trefferzahl.
- Die Meldung nach **«Ausstehende Woo-Syncs erneut senden»** nennt die Anzahl erfolgreicher, übersprungener und fehlgeschlagener SKUs und führt die fehlgeschlagenen mit Grund auf.

Vorherige Version 1.5.99:

# Version 1.5.99 – Papierkorb in WooCommerce

- **Problem:** Wird eine Bestellung in WooCommerce in den Papierkorb verschoben, schickt der Shop einen Webhook «Bestellung gelöscht» (`order.deleted`), der nur die Bestellnummer enthält. Die Pilzverwaltung hat ihn als «kein Bestell-Ereignis» verworfen, die Bestellung blieb offen.
- **Neu:** Dieser Webhook wird jetzt verarbeitet: Die Bestellung wird archiviert, ihre Reservierungen werden freigegeben und der Bestand geht an wartende Bestellungen. Die gespeicherten Bestelldaten (Positionen, Notiz) bleiben erhalten.
- **Einrichtung in WooCommerce:** Unter WooCommerce → Einstellungen → Erweitert → Webhooks einen Webhook mit Thema **«Bestellung gelöscht»** anlegen (gleiche Liefer-URL und gleiches Geheimnis wie bei den anderen Bestell-Webhooks).
- Ohne diesen Webhook erkennt weiterhin **«Mit WooCommerce abgleichen»** Bestellungen im Papierkorb.

Vorherige Version 1.5.98:

# Version 1.5.98 – Suche im Archiv

- Im Reiter **Archiv** gibt es oben ein Suchfeld. Es durchsucht Datum, Typ, ID, Aktion, Details und die Produktdaten des Eintrags (z. B. Sorte/Strain). Darunter steht, wie viele Einträge gefunden wurden.

Vorherige Version 1.5.97:

# Version 1.5.97 – Kurs bestätigt nach Abschluss

- **Problem:** Eine Bestellung mit Produkten und Kurs wird nach dem Abschluss im Shop automatisch auf «Kurs bestätigt» gesetzt. Die Pilzverwaltung hielt sie deshalb für noch offen (und reservierte die Produkte erneut).
- **Neu:** Hat eine solche Bestellung den Status «Kurs bestätigt» **und** ein Abschlussdatum, gelten die Produkte als versendet: Sie erscheinen unter «Abgeschlossen / archiviert», werden nicht mehr reserviert, und noch offene Reservierungen werden abgebucht. Der Kurs bleibt im Reiter **Kurse** sichtbar.
- Bereits gespeicherte Bestellungen erhalten das Abschlussdatum beim nächsten **«Mit WooCommerce abgleichen»**.
- Reine Kursbestellungen sind unverändert. Neuer Test.

Vorherige Version 1.5.96:

# Version 1.5.96 – Neuer Reiter «Protokoll»

- Im Menü steht unter **Aufgaben** neu der Reiter **Protokoll** (ohne Anbindung an WooCommerce) für Beobachtungen und Änderungen, z. B. «Veränderung am Klimagerät» oder «Igelstachelbart wächst schlecht».
- **Eintrag:** Datum, ein oder mehrere **Themen** (frei festlegbar unter «Themen verwalten», z. B. «Probleme Igelstachelbart-Fruchtung») und ein freier Text. Einträge lassen sich bearbeiten und löschen. Themen lassen sich umbenennen (gilt auch für bestehende Einträge) oder entfernen (Einträge behalten ihr Thema).
- **Anzeige:** nach Datum oder **gebündelt nach Thema**; Filter nach Zeitraum, Thema und Stichwort.
- **Export:** Knopf **«Als Excel exportieren (.xlsx)»** (exportiert genau die gefilterte Ansicht; nach Datum: Datum/Themen/Eintrag, gebündelt: Thema/Datum/Eintrag) und **«Tabelle kopieren»** zum direkten Einfügen in einen Chat oder in Excel.
- Technik: neue Sammlungen `protocolTopics` und `protocolEntries` im normalen Datenbestand (werden wie alle Browserdaten gespeichert und gesichert); die Excel-Datei wird ohne Zusatzbibliothek im Browser erzeugt.

Vorherige Version 1.5.95:

# Version 1.5.95 – Interne Bemerkungen bei Bestellungen abgesichert

- **Bemerkung speichern** (Reiter Bestellungen) ist robuster: Der Server prüft, dass die zurückgegebene Bemerkung genau dem Eingegebenen entspricht, sonst erscheint eine klare Fehlermeldung. Nach dem Speichern zeigt der Knopf kurz «✓ Gespeichert».
- Beim automatischen Neuzeichnen der Liste (z. B. wenn eine neue Bestellung eintrifft) bleiben **geöffnete Bestellungen offen** und **noch nicht gespeicherte Bemerkungen erhalten**.
- Unsichtbare NUL-Zeichen in Bemerkungen (konnte Postgres nicht speichern) werden entfernt. Neuer Test mit Umlauten, Emoji, Zeilenumbruch und Anführungszeichen.
- Hinweis: Die genaue Ursache des gemeldeten Fehlers konnte lokal nicht nachgestellt werden. Falls es weiter klemmt, bitte die Fehlermeldung (Meldungsfenster) notieren.

Vorherige Version 1.5.94:

# Version 1.5.94 – Standard-Substratmischung

- Im Reiter **Substrate** gibt es neu pro Mischung den Knopf **«Als Standard»**. Die Standard-Mischung ist beim Erzeugen von Substratsäcken bereits vorgewählt (man kann sie dort trotzdem ändern). Es gibt immer nur eine Standard-Mischung.
- Die Nummern der Mischungen (MIX-0001, MIX-0002 …) lassen sich bewusst **nicht tauschen**: Bestehende Substratsäcke und Testgruppen verweisen über diese Nummer auf ihre Mischung und würden sonst unbemerkt eine andere Mischung bekommen.
- **Fehler behoben:** Neue Mischungen bekamen die Nummer «Anzahl + 1». Nach dem Löschen einer Mischung konnte dadurch eine Nummer doppelt vergeben werden. Neu gilt: höchste bisher verwendete Nummer + 1 (auch Nummern, auf die noch Säcke zeigen).

Vorherige Version 1.5.93:

# Version 1.5.93 – Substrate im Durchwachsen in die Statistik, Stückbestand als eigener Reiter

- Die Karte **«Substrate im Durchwachsen»** ist aus dem Reiter «Substratsäcke & Ernte» in den Reiter **Statistik** (Einstellungen → Statistik) umgezogen, ganz oben.
- **«Substratsäcke als einfacher Stückbestand»** ist ein eigener Reiter im Menü **Verkauf → Substratsäcke (Stückbestand)**.
- **Fehler behoben:** Die Auswahl «Produkte anzeigen» im Reiter Verkäufe (zusammen oder getrennt nach Quelle) hatte dieselbe interne Bezeichnung wie die Menügruppe «Verkauf» und liess sich deshalb nicht auswerten. Sie wirkt jetzt.

Vorherige Version 1.5.92:

# Version 1.5.92 – Verkäufe: Vergleich nach Umsatz

- Beim **Vergleich nach Produktart** zeigen der **Balken** und der **Anteil** jetzt den **Umsatz (CHF)** statt der verkauften Menge. Die Menge steht weiterhin in der Tabelle. Der Umsatz ist nur bei WooCommerce-Bestellungen bekannt, direkt gebuchte Verkäufe haben keinen Preis.

Vorherige Version 1.5.91:

# Version 1.5.91 – Verkäufe: Vergleich nach Produktart

- Im Reiter **Verkäufe** gibt es neu die Karte **«Vergleich nach Produktart (SKU-Endung)»**: **_Sub** (Substratsäcke), **_Hol** (Holzstämme), **_Düb** (Dübel) und **_Flü** (Flüssigmyzel) direkt nebeneinander, dazu Körnerbrut (_Kör), Sonstige und Verkäufe ohne SKU. Pro Produktart stehen Menge, Anteil in %, ein Balken zum Vergleichen, Aufteilung Webshop/Direkt, Vorgänge und WooCommerce-Umsatz.
- Darunter die Tabelle **«Menge pro Monat und Produktart»**.
- Es gelten die Filter des Reiters (Zeitraum, Quelle, Bereich, Suche).

Vorherige Version 1.5.90:

# Version 1.5.90 – Verkäufe: alle SKUs anzeigen

- Im Reiter **Verkäufe** gibt es neu das Häkchen **«Alle SKUs zeigen, auch ohne Verkäufe»**. Dann steht in der Tabelle «Nach Produkt / SKU» jede SKU (aus der SKU-Liste und dem Produktkatalog, ohne ausgeblendete SKUs). SKUs ohne Verkauf erscheinen mit Menge 0 am Ende der Liste. Suche und Bereich gelten auch für diese Zeilen.

Vorherige Version 1.5.89:

# Version 1.5.89 – Verkäufe: richtiges Datum für WooCommerce-Bestellungen

- Im Reiter **Verkäufe** wurde bei WooCommerce-Bestellungen bisher das Datum genommen, an dem die Verwaltung die Bestellung archiviert hat (Abgleichzeitpunkt). Dadurch lagen viele Bestellungen auf wenigen Tagen. Neu gilt: **Abschlussdatum** der Bestellung (`date_completed`, wird bei neuen Abgleichen mitgespeichert), sonst das **letzte Änderungsdatum** in WooCommerce, sonst das Bestelldatum. Das Archivierungsdatum wird nur noch als letzte Möglichkeit verwendet.
- Bereits archivierte ältere Bestellungen haben noch kein Abschlussdatum. Für sie gilt das letzte Änderungsdatum in WooCommerce.

Vorherige Version 1.5.88:

# Version 1.5.88 – Gesamtmenge bei «Bestand pro Strain»

- Bei **Dübel, Holzstämme, Spritzen** (und ebenso bei Dauerkulturen, Petrischalen, Flüssigmyzel, Körnerbrut, Substratsäcke) zeigt der erste Knopf neu die **Gesamtmenge**: «**Alle zusammen: N**». Ein Klick darauf zeigt wie bisher alle Einträge ohne Strain-Filter.

Vorherige Version 1.5.87:

# Version 1.5.87 – Verkäufe: Webshop und Direkt zusammen oder getrennt

- Im Reiter **Verkäufe** wählst du bei **Quelle**: alle Quellen, nur Webshop (WooCommerce), nur Direkt oder nur Lager manuell.
- Neu bei **Produkte anzeigen**: **zusammen** (eine Zeile pro Produkt, Menge von Webshop und Direkt zusammengezählt, in der Spalte «Quelle» steht die Aufteilung) oder **getrennt nach Quelle** (Webshop und Direkt je eine eigene Zeile).
- Das gilt auch für Produkte, die vorher doppelt erschienen (z. B. Pilzholz einmal über WooCommerce und einmal direkt ausgebucht).

Vorherige Version 1.5.86:

# Version 1.5.86 – Substratsäcke im Test: Statusfilter

- Im Reiter **Substratsäcke im Test** gibt es neu das Feld **«Status filtern»**: alle Status, **noch nicht im Fruchtungsraum** (am oder fertig durchwachsen), am durchwachsen, fertig durchwachsen, im Fruchtungsraum oder geerntet.
- Der Statusfilter lässt sich mit der **Strain-Auswahl** kombinieren. Die Zahlen pro Strain und «Alle sichtbaren markieren» gelten für die gefilterten Säcke. So kannst du zuerst nach Status filtern und dann gezielt die noch nicht transferierten Säcke eines Strains auswählen.

Vorherige Version 1.5.85:

# Version 1.5.85 – Verkäufe ohne Kundennamen

- Im Reiter **Verkäufe** gibt es keine Auswertung nach Kunde mehr, keine Kundenspalte, keine Kundensuche und keine Kundenspalte im CSV-Export.
- Die «Verkaufen»-Knöpfe fragen nicht mehr nach einem Kunden. Bereits früher erfasste Kunden bleiben im Archiv, werden aber in der Statistik nicht angezeigt.

Vorherige Version 1.5.84:

# Version 1.5.84 – Statusquote Substratsäcke und einfacher Stückbestand für Substratsäcke

- **Statistik → Statusquoten:** neue Zeile **Substratsäcke** (Zielstatus «fertig durchwachsen», dazu kontaminiert und die Quoten). Test-Säcke zählen nicht mit.
- **Substratsäcke → «Substratsäcke als einfacher Stückbestand»:** Für jede Substrat-SKU kann man wählen, ob der Bestand wie bisher aus einzelnen Säcken (Chargen) kommt oder als **einfacher Stückbestand** geführt wird. Beim Umstellen wird der Startbestand aus den aktuell fertigen Säcken übernommen und protokolliert. Danach gibt es «+ Zugang» und «− Abgang». Bestellungen und WooCommerce rechnen mit der Stückzahl. Bisher ging das nur bei neu importierten SKUs, weil die bisherigen Substrat-SKUs nicht im Produktkatalog standen.

Vorherige Version 1.5.83:

# Version 1.5.83 – Substrate im Durchwachsen (Übersicht pro Pilzart)

- Im Reiter **Substratsäcke** gibt es neu die Karte **«Substrate im Durchwachsen»**: Für jede Pilzart steht, wie viele Substratsäcke aktuell den Status «am durchwachsen» haben, dazu «davon Test» und ein Total. Pilzarten ohne solche Säcke erscheinen nicht.

Vorherige Version 1.5.82:

# Version 1.5.82 – Neuer Reiter «Verkäufe» (Verkaufsstatistik)

- Neuer Menüpunkt **Einstellungen → Verkäufe**. Er zählt drei Quellen zusammen:
  - **Direkt:** alles, was über einen «Verkaufen»-Knopf (Lots, Körnerbrut, Flüssigmyzel, Holzstämme, Substratsäcke, Dübel/Spritzen/Sets …), «Verkauf buchen», die Massenbearbeitung oder einen Statuswechsel auf «verkauft» gebucht wurde (Archiv).
  - **WooCommerce:** Artikel aus **abgeschlossenen** Bestellungen (mit SKU, Menge und Umsatz). Offene Bestellungen zählen erst nach dem Abschluss.
  - **Lager manuell:** manuelle Abgänge im Lager.
- Filter: Zeitraum, Quelle, Bereich, Suche (Produkt, SKU, Kunde). Auswertungen: Übersicht, nach Produkt/SKU, nach Kunde, nach Monat und die Liste der einzelnen Verkäufe. **CSV-Export** aller gefilterten Verkäufe.
- Bei jedem Verkaufen-Knopf und bei der Massenbearbeitung «verkauft» wird neu ein **Kunde (optional)** gefragt und im Archiv gespeichert.
- Kundennamen aus WooCommerce werden aus Datenschutzgründen nach der eingestellten Frist (Standard 90 Tage) gelöscht. Danach steht bei diesen Bestellungen «(Name gelöscht)».
- Die Von/Bis-Felder dieses Reiters bleiben leer, bis man sie ausfüllt.

Vorherige Version 1.5.81:

# Version 1.5.81 – Risotto/Bramata: Wildpilze auf neuer Zeile

- Bei Wildpilzen steht «Wildpilzen aus dem Berner Oberland» auf einer eigenen Zeile (davor endet die Zeile mit «gedörrten»). Bei Zuchtpilzen bleibt es wie in 1.5.80.

Vorherige Version 1.5.80:

# Version 1.5.80 – Risotto/Bramata: Zeilenumbruch in der Beschreibung

- In der Zeile oben (bei den Logos) steht «aus unserem Betrieb in Steffisburg» (Zuchtpilze) bzw. «aus dem Berner Oberland» (Wildpilze) **auf einer eigenen Zeile**, direkt nach «Zuchtpilzen» bzw. «Wildpilzen».

Vorherige Version 1.5.79:

# Version 1.5.79 – Risotto/Bramata: Beschreibung gehört zur gedrehten oberen Hälfte

- Die Zeile «200g … mit 20g gedörrten … Pilzen …» steht jetzt **in der gedrehten oberen Hälfte**. Wenn man die Hälfte umdreht, ist die Reihenfolge: Logo und BIO-Siegel, dann Titel, dann diese Zeile. Darunter (aufrecht) folgen Rezept, Adresse, Hinweis und Zutaten.

Vorherige Version 1.5.78:

# Version 1.5.78 – Risotto/Bramata: obere Hälfte der Vorderseite gedreht

- Auf der Vorderseite von Risotto und Bramata ist die **obere Hälfte (Titel, Logo und BIO-Siegel) um 180° gedreht**, wie auf dem Original. Der Rest bleibt aufrecht.
- Das Gewicht der Pilze ist bei Wildpilzen **15 g**, bei Zuchtpilzen **20 g** (wird beim Wählen des Lots gesetzt, kann geändert werden).
- Der Hinweis zu Fremdkörpern steht mit *** wie auf dem Original.

Vorherige Version 1.5.77:

# Version 1.5.77 – Auswahllisten robuster

- Auswahllisten (Dropdowns) werden nur noch neu aufgebaut, wenn sich der Inhalt ändert **und** nur, wenn der angezeigte Inhalt nicht mehr stimmt oder leer ist. Eine leere Liste füllt sich dadurch immer wieder.
- Ein Fehler in den Dörrpilz-Bereichen (Etiketten, Abpacken) kann nicht mehr alle anderen Listen leeren. Tritt ein Anzeigefehler auf, erscheint unten eine Meldung «Anzeigefehler (…)» mit dem Text des Fehlers.

Vorherige Version 1.5.76:

# Version 1.5.76 – Fix: Auswahllisten (Dropdowns) blieben nicht offen

- Auswahllisten bei den Dörrpilzen und weiteren Stellen klappten sofort wieder zu, weil sie bei jedem Neuzeichnen (auch beim automatischen Abgleich alle paar Sekunden) neu aufgebaut wurden. Sie werden jetzt nur noch neu aufgebaut, wenn sich der Inhalt ändert.

Vorherige Version 1.5.75:

# Version 1.5.75 – Risotto und Bramata mit Dörrpilzen (Etiketten)

- Neu beim Abpacken: **Quelle Typ «Risotto / Bramata (mehrere Eimer)»**. Du wählst das Produkt (Risotto, Bramata Bio Suisse oder Bramata Knospe), **Zucht- oder Wildpilze** und einen oder mehrere Dörrpilz-Eimer (nur Eimer der gewählten Art werden angezeigt).
- Es entsteht **ein Lot**, das auf die gewählten Eimer zurückführt (wie bei den Mischpilzen, Etikett-Lot-Nr. = Lot ohne «LOT-»). **MHD = Abpackdatum + 1 Jahr.**
- **Vorderseite:** zugeschnittenes Papier, ein Druck = ein Papier (Anzahl = Anzahl Papiere). Papiergrösse einstellbar (Standard 105 × 148 mm). Titel, Logo mit Siegel (BIO oder Bio Suisse), Rezept, Adresse, Hinweis und Zutaten mit den gewählten Pilzarten.
- **Kleine Etiketten:** HERMA 64 (4 × 16 pro A4, 48,3 × 16,9 mm), «Mind. Haltbar bis» und «CH-BIO-006 | Lot Nr.».
- **Vorderseite und kleine Etiketten werden nie zusammen gedruckt** (das Papier muss im Drucker separat eingelegt werden). Für diese Lots gibt es nur zwei getrennte Knöpfe.

Vorherige Version 1.5.74:

# Version 1.5.74 – Igelstachelbart-Pulver aus Igelstachelbart-Eimer

- Igelstachelbart-Pulver hat **keinen eigenen Eimer** mehr. Beim Abpacken aus einem Igelstachelbart-Eimer (Dörrpilze) wählst du bei **«Abpack-Form»** «Igelstachelbart-Pulver (gemahlen, Heri_gem_50g)». Das Lot bekommt dann das Produkt «Igelstachelbart Pulver» und die Artikelnummer **Heri_gem_50g**, bleibt aber mit dem Eimer verknüpft (Rückverfolgung). Das Pulver-Etikett wird automatisch gewählt.
- Ein anderer Eimer als Igelstachelbart wird dafür abgelehnt.
- Der Eimer-Typ «Vitalpilze: Igelstachelbart Pulver» ist entfernt. Für Reishi geschnitten bleibt der Typ «Vitalpilze: Reishi geschnitten».

Vorherige Version 1.5.73:

# Version 1.5.73 – Vitalpilze: Reishi geschnitten und Igelstachelbart Pulver (Etiketten)

- Beim Anlegen eines Eimers gibt es neu die Typen **«Vitalpilze: Reishi geschnitten»** und **«Vitalpilze: Igelstachelbart Pulver»**. Das Produkt wird automatisch gesetzt.
- Die Etiketten sind fest auf diese beiden Produkte eingestellt und werden **immer automatisch** gewählt (auch bei Eimern, deren Produktname «Reishi» oder «Igelstachelbart» + «Pulver» enthält). Pilzart-Auswahl entfällt, Gewicht 50 g. Die normalen Igelstachelbart-Dörrpilze behalten ihr eigenes Etikett.
- Vorderseite: Position von Bio Suisse und Logo wie bei den Dörrpilzen, dazu Name, wissenschaftlicher Name und «50g … aus eigener Produktion in Steffisburg». Rückseite: «Trockenpilz- Pulver» mit Zubereitung (Igelstachelbart) bzw. Teezubereitung (Reishi), MHD, Lot und Adresse.
- Vitalpilz-Eimer erscheinen nicht in der Eimer-Auswahl für Mischpilze.
- MHD: Abpackdatum + 2 Jahre (auf dem Etikett änderbar).

Vorherige Version 1.5.72:

# Version 1.5.72 – Mischpilze: übersichtliche Eimer-Auswahl

Die Eimer-Auswahl für Mischpilze ist jetzt eine Liste mit Trennlinien zwischen den Eimern, Kästchen links und Gruppen «Zuchtpilze», «Wildpilze» und «Pilzart nicht in Liste» (nach Pilzart sortiert). Unter der Liste steht, wie viele Eimer und welche Pilzarten gewählt sind. Die ganze Zeile ist anklickbar.

Vorherige Version 1.5.71:

# Version 1.5.71 – Mischpilze Zucht und Wild (Dörrpilze Teil 2, Schritt 2)

- Bei «Abgepackte Dörrpilze generieren» gibt es neu die Quelle **«mehrere Eimer (Mischpilze)»**. Dort werden 2 oder mehr Eimer angehakt. Die Pilzart jedes Eimers wird aus der Pilzarten-Liste erkannt.
- Regeln: 2 bis 3 verschiedene Pilzarten, Zucht und Wild werden nie gemischt (sonst Fehlermeldung). Jede Pilzart muss in der Pilzarten-Liste stehen.
- Jede Charge bekommt ein eigenes Lot (LOT-2026-0001). Es merkt sich die Eimer und die Pilzarten und ist über die Rückverfolgung zu jedem Eimer zurückverfolgbar. Die Lot-Nummer auf dem Etikett ist die Lot-Nummer ohne «LOT-». MHD: Abpackdatum + 2 Jahre (auf dem Etikett änderbar).
- **Vorderseite:** «Dörrpilze gemischt», darunter die Pilzarten in Klammern, dann «20g gedörrte Zuchtpilze aus eigener Produktion in Steffisburg» oder «Wildpilze aus eigener Wildsammlung aus dem Berner Oberland». **Rückseite:** wie Zucht bzw. Wild bei den normalen Dörrpilzen.

Vorherige Version 1.5.70:

# Version 1.5.70 – Jerky-Etikette: Zeilen

Auf der Jerky-Vorderseite steht «Mind. haltbar bis: …» in einer eigenen Zeile, darunter «CH-BIO-006 | Lot Nr. …». Der Strich nach dem Datum ist weg.

Vorherige Version 1.5.69:

# Version 1.5.69 – Jerky-Etikette: Strich entfernt

Auf der Jerky-Vorderseite ist der senkrechte Strich nach «Gewürze» weg. «*enthält Soja» steht in einer eigenen Zeile.

Vorherige Version 1.5.68:

# Version 1.5.68 – Etiketten-Druck: letzte Reihe und Vegan-Zeichen

- **Fehler behoben:** Auf den Vorderseiten-Bögen (Dörrpilze und Jerky) war die unterste Reihe abgeschnitten und verschoben. Ursache: Die einzeln gedrehten Etiketten ragten unten über die Seite hinaus, der Browser hat sie beim Drucken umgebrochen. Jetzt wird der ganze Bogen als Ganzes gedreht. Die Reihenfolge der Etiketten bleibt gleich (bei teilweise gefüllten Bögen von oben links).
- Das Vegan-Zeichen auf der Jerky-Vorderseite stammt jetzt aus deiner Bilddatei statt aus einer Nachzeichnung.

Vorherige Version 1.5.67:

# Version 1.5.67 – Jerky-Etikette: Schriftgrössen

Vorderseite Jerky: Titel 36 pt, «net.: 50g, zum Rohessen» 16 pt, Zutaten 12 pt, «Mind. haltbar bis» und Rest 8 pt. Ist der Titel in der Druckschrift zu breit für die Etikette, verkleinert er sich automatisch.

Vorherige Version 1.5.66:

# Version 1.5.66 – Jerky Shrooms: Eimer und Etiketten (Dörrpilze Teil 2, Schritt 1)

- Beim Anlegen eines Eimers gibt es neu den **Eimer-Typ**: «Dörrpilze» oder «Jerky Shrooms». Die Eimer-ID wird gleich vergeben wie bei den Dörrpilzen (EIM-2026-0001). Bei Jerky ist das Produkt automatisch «Jerky Shrooms».
- Beim Abpacken aus einem Jerky-Eimer ist das MHD **18 Monate** ab Abpackdatum (Dörrpilze: 2 Jahre). Die Lot-Nummer auf dem Etikett ist der Eimer-Code wie bei den Dörrpilzen.
- Im Etiketten-Bereich (Button «Etiketten» beim Lot) erkennt die App Jerky-Lots selbst: Pilzart-Auswahl entfällt, Gewicht 50 g.
- **Vorderseite** (8 pro Bogen, HERMA 3427): Logo, Bio Suisse, Vegan, «Jerky Shrooms», Zutaten, MHD, Lot und Adresse.
- **Rückseite** (24 pro Bogen, 3 × 8, 70 × 35 mm): fester Text «Folgende Zuchtpilze können im Jerky verarbeitet sein …». Die Schrift verkleinert sich bei Bedarf automatisch, damit der ganze Text Platz hat.
- Gedruckt werden zuerst alle Bögen mit Vorderseiten, danach alle Bögen mit Rückseiten.

Vorherige Version 1.5.65:

# Version 1.5.65 – Kontrollblatt nur mit aktiven Warnungen

Auf dem Kontrollblatt stehen nur noch die aktiven Warnungen. Die Substratsäcke im Test sind nicht mehr dabei.

Vorherige Version 1.5.64:

# Version 1.5.64 – Kontrollblatt zum Ausdrucken

Im Reiter «Warnungen» gibt es den Knopf «Kontrollblatt drucken». Das Blatt (A4) listet alle offenen Warnungen mit Pilzart, Herkunft, Grund und den noch vorhandenen Körnerbruten und Dübeln zum Abhaken, dazu die Substratsäcke im Test. Unten ist Platz für Datum und Visum.

Vorherige Version 1.5.63:

# Version 1.5.63 – Kurse: Status «Kurs bestätigt» wird übernommen

Kursbuchungen mit dem eigenen Bestellstatus «Kurs bestätigt» (kurs-bestaetigt aus dem Child-Theme) wurden beim Abgleich nicht mehr geladen und verschwanden deshalb aus dem Reiter «Kurse». Jetzt werden neben «in Bearbeitung» und «wartend» auch Bestellungen mit «Kurs bestätigt» übernommen und als «bestätigt» angezeigt. Sie zählen wie bezahlte Bestellungen. Nach dem Deployen einmal «Mit WooCommerce abgleichen» drücken.

Vorherige Version 1.5.62:

# Version 1.5.62 – Dörrpilz-Etiketten: Rückseite in derselben Schrift

Die Rückseite der Dörrpilz-Etiketten hat jetzt dieselbe Schrift wie die Vorderseite (Monotype Corsiva). Die Grössen der Rückseite sind unverändert.

Vorherige Version 1.5.61:

# Version 1.5.61 – Dörrpilz-Etiketten: Schriftgrössen und Bio-Suisse-Logo

Vorderseite: Name 20 pt, wissenschaftlicher Name 14 pt, Text unten 15 pt (alles Monotype Corsiva). Die Rückseite ist unverändert. Bio-Suisse-Zeichen (aus deiner EPS-Datei) und Fungi-Futuri-Logo (aus deiner SVG-Datei) sind jetzt gestochen scharf.

Vorherige Version 1.5.60:

# Version 1.5.60 – Dörrpilz-Etiketten: richtiges Logo

Das Fungi-Futuri-Logo auf den Dörrpilz-Etiketten ist jetzt die Originalversion: Der Text «FUNGI FUTURI» steht rechts vom Pilzstiel (vorher links). Das Logo ist zudem etwas kleiner, damit es mehr Rand hat.

Vorherige Version 1.5.59:

# Version 1.5.59 – Spätester Versand: Lieferzeit «an Lager» / «bei Lieferrückstand»

«Spätester Versand: nicht verfügbar» kam bei Bestellungen mit Produkten, deren Lieferzeit nicht im einfachen Feld «lieferzeit», sondern in den Feldern «Lieferzeit an Lager» und «Lieferzeit bei Lieferrückstand» steht. Zweistellige Zahlen waren nie das Problem («12 – 14 Wochen» wird richtig als 14 Wochen gelesen).

- Pro Produkt (oder Variante, mit Feldern am Elternprodukt) wird jetzt je nach Lagerlage die Lieferzeit «an Lager» oder «bei Lieferrückstand» genommen; fehlt eines, gilt das andere.
- Die längste Lieferzeit aller Produkte ergibt zusammen mit dem Bestelldatum das späteste Versanddatum.
- Hat ein anderes Plugin (z. B. das Produktions-Tool) das Datum schon an der Bestellung gespeichert, wird es auch unter anderen Schlüsselnamen erkannt (Name mit «latest»/«spät» und «ship»/«versand»/«liefer»).
- Neue Datei lib/lieferzeit.js mit Tests (test/lieferzeit.test.js).

Vorherige Version 1.5.58:

**Version 1.5.58 – Handy: Ernte-Maske beim Test-Substratsack**

Scannst du einen Test-Substratsack, steht die Ernte-Eingabe (Gewicht und «Ernte speichern») jetzt ganz oben in der Maske, mit grossem Knopf und grünem Rahmen. Das Gewichtsfeld ist sofort aktiv (Zahlentastatur). Das Fenster nutzt auf dem Handy die volle Bildschirmhöhe und lässt unten Platz, damit nichts hinter der Tastatur oder der Browserleiste verschwindet. Bei normalen Substratsäcken bleibt die Reihenfolge wie bisher.

Vorherige Version 1.5.57:

**Version 1.5.57 – Warnungen berücksichtigen Dübel**

Dübel, die aus einer betroffenen Körnerbrut hergestellt wurden (auch über grössere Dübel-Gebinde hinweg), erscheinen jetzt im Stammbaum der Warnung: «Dübel daraus: x Chargen, im Lager y» mit den IDs und dem Hinweis «Dübel kontrollieren». Die Karte zeigt zusätzlich «y Dübel aus dieser Quelle noch im Lager – vor dem Verkauf prüfen». Wählst du einen solchen Dübel als Quelle für kleinere Gebinde, kommt das Popup «Zuerst kontrollieren». Für den Prozentsatz zählen weiterhin nur Körnerbruten und Substratsäcke.

Vorherige Version 1.5.56:

**Version 1.5.56 – Warn-Popup funktioniert auch mit dem Suchfeld**

Das Popup «Zuerst kontrollieren» kam nicht, wenn die Quelle über das Suchfeld («Suche ID / Name …») gewählt wurde, weil das Suchfeld die Auswahl ohne Klick wechselt. Jetzt erscheint es auch kurz nach dem Tippen. Zusätzlich fragt die App beim Speichern (neues Flüssigmyzel, neue Körnerbrut, neue Substratsäcke) nach, wenn die gewählte Quelle kritisch ist («Trotzdem daraus herstellen?»), egal wie die Quelle ausgewählt wurde.

Vorherige Version 1.5.55:

**Version 1.5.55 – Popup «Zuerst kontrollieren» auch bei QR-Scan**

Das Popup bei kritischer Quelle erscheint jetzt auch, wenn die Quelle nach einem QR-Scan («Herstellen») oder bei der Bestell-Produktion automatisch vorausgewählt wird, nicht nur bei der Auswahl von Hand. Zusätzlich gilt es für die Quelle bei Holzstämmen.

Vorherige Version 1.5.54:

**Version 1.5.54 – Popup «Zuerst kontrollieren» bei kritischer Quelle**

Wählst du beim Erstellen von Flüssigmyzel, Körnerbrut, Substratsäcken, Dübeln oder Spritzen eine Quelle, die zu einer offenen Kontaminations-Warnung gehört (die auffällige Quelle selbst, eine noch vorhandene Körnerbrut davon oder eine Masterspritze mit auffälligem Flüssigmyzel), erscheint ein Popup «Zuerst kontrollieren!» mit dem Grund. Ausgeblendete (kontrollierte) Warnungen lösen kein Popup aus. Das Popup blockiert nichts, es erinnert nur.

Vorherige Version 1.5.53:

**Version 1.5.53 – Dashboard: Kachel «Warnungen»**

Auf dem Dashboard gibt es bei den grossen Kacheln neu «Warnungen (Kontamination)» mit der Anzahl offener Warnungen. Ist eine Warnung offen, hat die Kachel einen roten Rand. Ein Klick öffnet die Seite Warnungen.

Vorherige Version 1.5.52:

**Version 1.5.52 – Warnungen zeigen Pilzart und Herkunft**

Jede Kontaminations-Warnung zeigt jetzt oben Pilzart, Herkunft (Masterkultur oder erfasste Herkunft), die Quelle aufwärts (z. B. Dauerkultur → Petrischale → Masterspritze) und das Herstelldatum der betroffenen Quelle.

Vorherige Version 1.5.51:

**Version 1.5.51 – Warnungen verschwinden, wenn die Quelle schon weg ist**

Eine Kontaminations-Warnung wird nicht mehr angezeigt, wenn die Quelle selbst (Flüssigmyzel, Petrischale, Masterspritze …) schon kontaminiert, verbraucht, aufgebraucht, archiviert oder gelöscht ist. Ist die Quelle noch im Einsatz, bleibt die Warnung stehen, auch wenn alle ihre Körnerbruten schon kontaminiert sind.

Vorherige Version 1.5.50:

**Version 1.5.50 – Warnungen bei Kontaminationen in der Herkunft**

Neuer Menüpunkt **Warnungen** (mit roter Zahl, wenn etwas offen ist).

- Ist ein hoher Anteil der **Körnerbruten** oder der **Substratsäcke** aus der gleichen Quelle kontaminiert (Standard: ab 30 %, mindestens 3 Körnerbruten bzw. 5 Säcke), erscheint die Warnung «Flüssigmyzel … kontrollieren» (bzw. Petrischale oder Masterspritze). Die Säcke werden über alle Körnerbruten der gleichen Quelle zusammengezählt (z. B. 3 Körnerbruten, 60 Säcke).
- Ein **Stammbaum** zeigt die Quelle, die daraus hergestellten Körnerbruten (mit Status und Anzahl kontaminierter Säcke) und markiert die noch vorhandenen Körnerbruten zur Kontrolle.
- **Masterspritzen:** Schon ein kontaminiertes (oder auffälliges) Flüssigmyzel daraus löst «Masterspritze kontrollieren» aus.
- Mit **«Kontrolliert – Warnung ausblenden»** (mit Notiz) verschwindet die Warnung. Sie kommt wieder, wenn danach weitere Kontaminationen dazukommen. Ausgeblendete Warnungen sind einklappbar sichtbar und lassen sich wieder anzeigen.
- Die Schwellen (Prozent, Mindestanzahlen) sind auf der Seite einstellbar.
- Gezählt werden Kontaminationen aus dem Archiv-Protokoll (auch teilweise, z. B. 7 von 20 Säcken).

Vorherige Version 1.5.49:

**Version 1.5.49 – Lot-Nr. auf Dörrpilz-Etiketten = Eimer-Code**

Auf den Dörrpilz-Etiketten steht als Lot-Nr. nur noch der Eimer-Code (z. B. «CH-BIO-006 ¦ Lot Nr. 2026-0099»), ohne Datum und ohne «EIM-». So bleibt es auf den Eimer rückverfolgbar. Bei unbekannter Quelle (kein Eimer) steht die Lot-Nummer ohne «LOT-». Die Lot-Nr. bleibt im Feld änderbar.

Vorherige Version 1.5.48:

**Version 1.5.48 – Dörrpilz-Vorderseite wie die HERMA-3427-Vorlage**

Die Vorderseite der Dörrpilz-Etiketten ist jetzt wie deine Vorlage um 90° gedreht (Text läuft von unten nach oben; oben Bio-Suisse- und Fungi-Futuri-Logo, darunter Name, wissenschaftlicher Name und Beschreibung). Das war in 1.5.47 noch quer.

Vorherige Version 1.5.47:

**Version 1.5.47 – Dörrpilz-Etiketten: Vorderseite, Rückseite, QR für Behälter**

Neu im Reiter Dörrpilze (Karte «Dörrpilz-Etiketten drucken», auch über den Knopf «Etiketten» bei jedem Lot):

- Lot wählen, Pilzart wählen (wird aus dem Eimer-Produkt vorgeschlagen), Mindesthaltbarkeit (aus dem Lot, änderbar), Gewicht pro Packung, Anzahl.
- Druck: A4, 8 Etiketten pro Bogen (2 × 4, 105 × 74,25 mm). Vorderseiten und Rückseiten in gleicher Anzahl; bei z. B. 10 Stück ein zweiter Bogen mit nur 2 Etiketten.
- Rückseiten-Vorlage nach Pilzart: Zuchtpilze, Wildpilze («Wildpilze aus dem Berner Oberland»), Flockenstieliger Hexenröhrling (zusätzlich «Für mindestens 20 min erhitzen»). Mindesthaltbarkeit und Lot-Nr. werden eingesetzt.
- Lot-Nr. auf dem Etikett: Abpackdatum (TTMMJJJJ) und Lot-Nummer ohne «LOT-», z. B. 19112026-2026-0099-001. Die Nummer enthält die Eimer-Nummer und ist damit auf den Eimer rückverfolgbar.
- Vorderseite (HERMA 3427, 8 pro Bogen, um 90° gedreht wie deine Vorlage): Logo, Bio-Suisse-Logo, deutscher und wissenschaftlicher Name, «20g gedörrte …», bei Zucht «aus eigener Zucht in Steffisburg», bei Wild «aus eigener Wildsammlung aus dem Berner Oberland».
- QR-Code für den Behälter, in dem die verpackten Dörrpilze liegen (zeigt auf das Lot, jederzeit neu druckbar).
- Administration: Liste der Pilzarten (deutscher Name, wissenschaftlicher Name, Rückseite) kann angepasst werden.

Noch offen (Teil 2): Jerky, Mischpilze Zucht/Wild, Risotto und Bramata.

Vorherige Version 1.5.46:

**Version 1.5.46 – Speichern wartet nicht mehr auf WooCommerce**

Die Render-Logs von 1.5.45 zeigten: Von 42–49 Sekunden pro Speichern gingen 40–46 Sekunden in den Schritt «woo» (Bestandsmeldung an WooCommerce, pro Artikel mehrere Anfragen nacheinander, zum Teil mit Zeitüberschreitung). Jetzt speichert die App zuerst und antwortet sofort; WooCommerce wird danach im Hintergrund informiert (nacheinander, Protokoll wird nachher angehängt). Die automatische Wiederholung bei Fehlern bleibt. Das Speichern blockiert auch andere Geräte nicht mehr so lange.

Hinweis: Das Sync-Protokoll in den Einstellungen füllt sich jetzt etwas später (nach der Antwort).

Vorherige Version 1.5.45:

**Version 1.5.45 – Speichern deutlich schneller + Zeitmessung**

Beim Speichern (z. B. neue Petrischale oder neue Flüssigmyzel-Flasche) hat der Server jedes Mal alle Reservierungen neu berechnet und den Bestand aller Produkte mehrfach durchgerechnet, auch wenn sich am Bestand gar nichts geändert hat. Jetzt:

- Die Reservierungen werden nur noch neu verteilt, wenn sich etwas ändert, das sie beeinflusst (Waren, Katalog, Mindestbestände, Set-Rezepte, Bestellungen). Petrischalen, Flüssigmyzel usw. lösen das nicht mehr aus.
- Die Bestandsberechnung (Anzeige und WooCommerce-Vergleich) arbeitet mit einem Index statt jedes Mal alles zu durchsuchen.
- Im Testlauf mit einer grossen Datenbank (1,3 MB): Speichern von 927 ms auf 273 ms, davon der Rechenteil von ca. 660 ms auf ca. 60 ms.
- Neu: Der Server misst jeden Speichervorgang in Schritten (Header «Server-Timing»). Anfragen über 3 Sekunden stehen mit der Aufteilung im Render-Log («Langsame Anfrage …»). Im Browser: F12 → Netzwerk → «data» (POST) → Timing.

Verhalten und Zahlen bleiben gleich (43 Tests, Golden Master unverändert).

Vorherige Version 1.5.44:

**Version 1.5.44 – Masterkulturen: Fundort, Funddatum, Baumart**

In den Details jeder Masterkultur (Forschung & Zucht → Masterkulturen → Details) gibt es drei interne Felder: **Fundort**, **Funddatum** und **Baumart**. Fundort und Baumart waren schon gespeichert (aus dem Formular «Dauerkultur», Typ wild, und aus dem Excel-Import als Fundort/Holzart) und werden jetzt angezeigt und sind bearbeitbar. Das Funddatum ist neu: Das Formular «Dauerkultur» hat ein Feld «Funddatum», und der Excel-Import übernimmt die Spalte «Funddatum». Die drei Felder sind in der Masterkulturen-Suche enthalten.

Vorherige Version 1.5.43:

In der Testgruppen-Auswertung fehlte «Ø Tage bis Fruchtungsraum», wenn ein Sack über Massenbearbeitung, Bearbeiten oder QR-Scan in den Fruchtungsraum kam, weil dabei kein Datum gespeichert wurde. Jetzt wird das Datum bei jeder Speicherung und beim Start aus dem Archiv-Protokoll nachgetragen (erster Eintrag «im Fruchtungsraum» des Sacks). Beim Bearbeiten eines Sacks auf «im Fruchtungsraum» wird das Datum sofort gesetzt. Ein schon vorhandenes Datum wird nie überschrieben. Säcke ohne Protokolleintrag bleiben ohne Datum, die App rät nichts. «Ø Tage bis 1. Ernte» zählt weiterhin ab Impfdatum.

Vorherige Version 1.5.42:

Neuer Menüpunkt **Kurse**. Bestellungen mit Produkten der WooCommerce-Kategorie «Kurse» (Name oder Slug, einstellbar mit der Render-Variable `WC_COURSE_CATEGORY`, Standard `Kurse`) erscheinen nicht mehr in den normalen Bestellungen, auf dem Dashboard und auf «Heute», und sie reservieren keinen Bestand. Der Reiter zeigt sie gebündelt pro Kurs mit Teilnehmerzahl, Bestellnummer, Name, E-Mail, Telefon, Zahlungsstand, Angaben aus der Bestellung (Zusatzfelder des Kursprodukts) und Kundenbemerkung. Pro Kurs gibt es «E-Mail-Adressen kopieren» für die Vorabinfo, oben «Teilnehmerlisten drucken». Eine Bestellung bleibt im Reiter, bis sie in WooCommerce abgeschlossen wird. Enthält eine Bestellung Kurs und normale Produkte, erscheint sie in beiden Reitern, die Kursposition wird nicht reserviert. Nur für Kursbestellungen werden E-Mail und Telefon gespeichert und 90 Tage nach der Archivierung wie die Namen gelöscht. Die Kategorie wird einmal pro Stunde aus WooCommerce gelesen. Ist sie nicht erreichbar, bleibt alles wie bisher.

Vorherige Version 1.5.41:

Jedes Produkt mit zugeordnetem Bereich (alles ausser «Sonstige / nicht zugeordnet») hat jetzt automatisch Auto-Sync an. Das gilt für Stammdaten und für importierte Produkte, sobald ihnen ein Bereich zugeordnet wird. Beim Start der App werden fehlende Einschaltungen nachgeholt und gespeichert. Aus bleibt Auto-Sync nur, wenn du ein Produkt oder eine Gruppe bewusst ausschaltest. Die App merkt sich das und schaltet es nicht wieder ein. Interne Komponenten (INT_…) werden nie synchronisiert.

Vorherige Version 1.5.40:

Unter Einstellungen → WooCommerce Sync → «Lokaler Produktkatalog / Bestandsart» zeigt die Tabelle jetzt standardmässig nur Produkte, die noch keinem Bereich zugeordnet sind, mit Zähler («55 nicht zugeordnet · 65 im Katalog insgesamt»). Mit dem Haken «Nur nicht zugeordnete Produkte zeigen» lassen sich alle Katalogeinträge anzeigen. Ein Produkt bleibt nach der Zuordnung sichtbar, bis die Tabelle neu gezeichnet wird. Zusätzlich behoben: Die Prüfung «SKU ist schon im Katalog» erkannte Katalogeinträge nicht, ein zweiter Import konnte dieselben SKUs doppelt anlegen.

Vorherige Version 1.5.39:

Wenn bei einer Bestellung ein Fehlbestand besteht und «Produzieren» gedrückt wird, wählt die Pilzverwaltung jetzt automatisch die passende Quelle vor: den ältesten fertigen Eintrag mit gleichem Strain (Substratsack und Dübel: Körnerbrut, bei Substrat sonst Flüssigmyzel; Holzstämme: Körnerbrut, sonst Dübel; Körnerbrut: Flüssigmyzel). Gibt es keine passende fertige Quelle, steht ein Hinweis im Formular. Die Auswahl kann wie bisher von Hand geändert werden.

Vorherige Version 1.5.38:

Die Excel-Bibliothek SheetJS (Version 0.20.3) liegt jetzt in `public/vendor/xlsx.full.min.js` und wird von der Pilzverwaltung selbst ausgeliefert. Die Seite lädt keine Programme mehr von fremden Servern, und `https://cdn.sheetjs.com` ist aus der Sicherheitsregel (CSP) entfernt. Damit ist SEC-05 erledigt. Excel-Import und -Export funktionieren wie bisher.

Vorherige Version 1.5.37:

Anlass: Beim Scannen mehrerer QR-Codes mit Statusänderungen dauerte das Speichern spürbar lange. Gemessen mit den anonymisierten Echtdaten (1,7 MB Datenbestand):

- **Anzeige nach jedem Speichern ca. 3× schneller** (Neuaufbau der Seite: 550–900 ms → 180–270 ms). Ursache war vor allem das ständige lineare Nachschlagen derselben Einträge und die Berechnung des heutigen Datums über die Zeitzonen-Funktion bei jeder Zeile. Die Seite ist danach Zeichen für Zeichen identisch (3,5 MB HTML verglichen).
- **Serverseitig ca. 30 % schneller** (Speichern 280 ms → 200 ms lokal): Die Vorher-Kopie für «Rückgängig» entsteht jetzt in der Datenbank selbst statt über den Server, und der Browser lädt Bestellungen, Reservierungen und Sync-Protokoll (rund 1 MB) nicht mehr bei jedem Speichern hoch (der Server ersetzt sie ohnehin).
- **Weniger Wachstum:** Unveränderte Reservierungen behalten ihren Datensatz. Bisher entstand bei jedem Speichern für jede offene Bestellung ein neuer «ersetzter» Eintrag, der das Dokument aufblähte (im Testbestand 1281 Einträge, davon rund 1000 ersetzte).
- Auf dem Render-Tarif mit 0,1 CPU wirkt sich das stärker aus als auf einem normalen Rechner.
- Neue Tests (Nachschlagen, Datum, Reservierungen wachsen nicht); Suite 41/41 und 7/7 grün.

# Version 1.5.36 – Löschkonzept, einheitliche Aufbewahrung und Notfallblatt (M18: DSG-03, OPS-02, OPS-05)

- **Backups, einheitlich:** Alle Backup-Arten in der Datenbank haben jetzt eine Frist (bisher blieben manuelle, Rückgängig- und alte Backups für immer): Tages-Backups 30 Tage, Änderungs-Backups 14 Tage, Rückgängig 7 Tage, manuelle 90 Tage. Die neuesten Einträge bleiben immer erhalten. Die Dokumentation sagt nicht mehr «90 Tage» für alles.
- **Kundennamen:** Namen in abgeschlossenen oder stornierten Bestellungen werden 90 Tage nach Abschluss gelöscht (`ORDER_NAME_KEEP_DAYS`); Bestellnummer, Artikel und Mengen bleiben. Offene Bestellungen sind nicht betroffen.
- **Webhook-Warteschlange:** Nach erfolgreicher Verarbeitung enthält der Eintrag nur noch Nummer und Status (vorher blieben Adresse, E-Mail und Telefon 7 Tage in der Warteschlange).
- **Neue Dokumente:** `docs/LOESCHKONZEPT.md` (Fristen je Datenobjekt und System, Ablauf bei Auskunfts- oder Löschbegehren, Abfrage zur sofortigen Namenslöschung) und `docs/NOTFALLBLATT.md` (einseitig, zum Ausdrucken). Punkte mit «prüfen» bitte mit Treuhand/Datenschutz bestätigen.
- Drei neue Tests; Suite 40/40 grün.

# Version 1.5.35 – Frei gewordene Ware geht sofort an wartende Bestellungen

- Bisher bekamen wartende Bestellungen nach einer Stornierung (oder Abschluss) die frei gewordene Ware erst beim nächsten Speichern oder Abgleich; Fehlmenge und Produktionsauftrag blieben bis dahin offen. Jetzt wird die Zuteilung bei jedem WooCommerce-Ereignis neu gerechnet, mit denselben Regeln wie beim Speichern (bezahlte Bestellungen zuerst, dann Vorauskasse, jeweils nach Datum).
- Folge: Wird eine ältere Vorauskasse-Bestellung bezahlt, kann sie Ware einer jüngeren bezahlten Bestellung übernehmen (so war es beim Speichern schon).
- Abnahmebasis (`test/golden/expected.json`) bewusst angepasst: Schritt 4 und 5 zeigen das neue Verhalten. Suite 37/37 grün.

# Version 1.5.34 – Vorbereitung der Migration: Abnahmebasis und Abgleichbericht (M15, M17)

- **Abnahmebasis (M15):** `test/golden/` hält das heutige Verhalten von Bestand, Reservierung, FIFO und Sets als Referenz fest (erfundene Testdaten, 5 Bestell-Schritte). Ein neues System muss dasselbe liefern. Läuft als Test mit.
- **Abgleichbericht (M17):** `scripts/migration_report.js` erstellt aus `/api/export` und `/api/stock` einen Bericht (Anzahl, IDs für QR-Etiketten, Bestand je SKU, Reservierungen, offene Bestellungen) und vergleicht zwei Berichte vorher/nachher. Anleitung: `docs/MIGRATION_ABNAHME.md`.
- Die Anwendung selbst ist unverändert (nur Versionsnummer). Suite 37/37 grün.
- Beobachtung aus der Abnahmebasis (Storno gibt Ware erst beim nächsten Speichern frei): in Version 1.5.35 behoben.

# Version 1.5.33 – Set-Rezepte bearbeiten, Katalog folgt den Daten (COD-02, M16)

- **Rezepte bearbeiten:** Unter WooCommerce → «Lokaler Produktkatalog» gibt es neu die Karte «Set-Rezepte (Stücklisten)». Dort können Sets angelegt, geändert und gelöscht werden (eine Zeile pro Komponente: `SKU | Menge | Bezeichnung`). Speichern braucht das Admin-Passwort, weil Rezepte den Bestand bestimmen, der an WooCommerce gemeldet wird. Bestand, Reservierungen und WooCommerce-Meldung werden danach sofort neu berechnet.
- **Prüfungen auf dem Server:** ganze Zahlen von 1 bis 1000, keine doppelten Komponenten, ein Set kann sich nicht selbst enthalten, keine Verschachtelung (eine Komponente darf kein Set sein).
- **Katalog ohne feste Liste:** Die bisher fest im Programm stehende Liste interner Artikel (Körnerbrut, Stroh- und Nadelholzpellets) ist entfernt. Für jede Komponente eines Rezepts, die im Katalog fehlt, legt der Server einen internen Eintrag an (Bereich und Bestandsart aus der SKU-Schreibweise). Bestehende Einträge bleiben unverändert; gelöschte Katalogeinträge, die in keinem Rezept vorkommen, kehren nicht mehr zurück.
- Mit den anonymisierten Echtdaten in der Oberfläche geprüft (7 Sets: Anzeige, unveränderte Speicherung, Neuanlage, Löschen). Neuer Test; Suite 35/35 grün.
- Offen: Die Auswahl «Dübel-Set» im alten Herstellungsformular ist weiterhin nur über die Einzelprodukte vorgesehen; weitere feste Listen im Browser (z. B. SKU-Muster für Bereiche) folgen mit der Migration (M15/M17).

# Version 1.5.32 – Stammdaten in den Daten, FIFO-Zuteilung nur noch auf dem Server (COD-02, M16, INT-07)

- **Set-Rezepte in den Daten:** Die Stücklisten der Sets (z. B. Ppul_Exp_*, Trio_Düb_*, Star_Düb_*) stehen jetzt in den Daten (`setBoms`) statt fest im Programm. Beim ersten Start werden die bisherigen Rezepte eingetragen, Inhalt und Verhalten bleiben gleich. Der Server verwaltet sie; ein Browser kann sie nicht überschreiben. Die Bearbeitung über die Oberfläche folgt später.
- **FIFO nur auf dem Server:** Welche Charge zu welcher Bestellung gehört, entscheidet allein der Server beim Reservieren. Die Oberfläche zeigt nur noch die Reservierungen und die Fehlmenge. Die eigene FIFO-Berechnung im Browser (und eine nicht mehr genutzte Vorschau für wartende Bestellungen) ist entfernt.
- Geprüft mit den anonymisierten Echtdaten: Bestellliste (7 aktive Bestellungen) ist Zeichen für Zeichen identisch zur Vorversion. Neuer Test; Suite 34/34 grün.
- Offen: Rezepte in der Oberfläche bearbeiten; SKU-Katalog (COD-02) weiter in die Daten verlagern.

# Version 1.5.31 – Bestand wird nur noch vom Server gerechnet (INT-07, Hauptschritt)

- **Server rechnet:** Neue Abfrage `/api/stock` und jede Antwort beim Speichern liefern den Bestand pro Artikel (Physisch, Bestellungen, Produktionsreserve, Set-Reserve, Verfügbar). Die Oberfläche zeigt diese Zahlen an, statt selbst zu rechnen. Nur wenn die Serverzahlen fehlen oder nicht zum Datenstand passen, rechnet der Browser notfalls wie bisher.
- **WooCommerce:** «Bestand nach WooCommerce schreiben» (einzeln und mehrere) verwendet immer den Serverbestand. Die Zahl, die der Browser mitschickt, wird ignoriert. Damit können Browser und Server nie mehr unterschiedliche Zahlen melden.
- Geprüft mit den echten (anonymisierten) Daten: 208 Artikel, 0 Abweichungen zwischen Anzeige und lokaler Berechnung. Neuer Test; Suite 33/33 grün.
- Offen für INT-07: Die Auswahl der Chargen bei der Bestellplanung (FIFO-Vorschau) rechnet noch im Browser, die endgültige Reservierung macht aber der Server.

# Version 1.5.30 – Angebrochene Ware nicht verkäuflich, Dübel-Set aus der Auswahl

- **Nicht verkäuflich:** Angebrochene 1000er-Dübelpakete (schon in 1.5.29) und neu auch **angebrochene Körnerbrut** zählen weder als Shop-Bestand noch werden sie für Bestellungen reserviert. Gilt im Server und im Browser. Betroffene Bestellungen bekommen beim nächsten Speichern/Abgleich automatisch die nächste vollständige Charge. Der WooCommerce-Bestand der betroffenen Artikel kann sinken.
- **Dübel-Set:** Die Option «Dübel-Set / Trio» unter «Dübel herstellen» ist aus der Auswahl entfernt. Sets bestehen nur noch aus den Einzelprodukten (bestehende Set-Einträge bleiben sichtbar).
- Neuer Test: angebrochene Körnerbrut wird nicht reserviert.

# Version 1.5.29 – Bestandsabweichungen Server/Browser (INT-07, Vorbereitung)

- **Vergleich mit echten Daten:** Der Bestand wurde für alle 150 Artikel einmal vom Server und einmal vom Browser berechnet (anonymisierter Export). Es gab drei Abweichungen, zwei echte Fehler im Server wurden behoben, danach 0 Abweichungen.
- **Doppelte Reservierung in einer Bestellung:** Hatte eine Bestellung zwei Positionen derselben Ware (z. B. 2 × Ppul_Exp_600g), konnte dieselbe Charge doppelt reserviert werden. Jetzt zählt jede neue Reservierung sofort mit, die zweite Position bekommt die nächste Charge. Bestehende doppelte Reservierungen korrigieren sich beim nächsten Speichern oder Abgleich von selbst.
- **Angebrochene 1000er-Dübelpackungen:** Der Server zählte sie noch als Bestand (der Browser nicht). Jetzt zählen sie auch auf dem Server nicht mehr. Die Bestandsmeldung von Post_Düb_1000stk an WooCommerce kann dadurch um 1 sinken.
- Neue Tests: zwei Integrationstests (keine doppelte Charge, angebrochene 1000er-Dübel).
- Weiterhin offen: INT-10 (a) Dübel-Sets (inzwischen nur noch über die Einzelprodukte, Option «Dübel-Set» unter «Dübel herstellen» kann entfernt werden); restliche Schritte von INT-07 (Logik nur noch auf dem Server).

# Version 1.5.28 – IDs und Logikfehler (INT-08, INT-10)

- **INT-08 IDs:** Neue IDs werden aus der höchsten vorhandenen Nummer + 1 gebildet (früher Anzahl + 1, dadurch doppelte IDs nach Löschungen) und überspringen jede ID, die irgendwo schon vorkommt. Beim Aufteilen von 1000er-Dübeln behält die erste Packung die ursprüngliche ID (Packungen 2 bis n erhalten `-2`, `-3` …); bestehende IDs werden nicht mehr ersetzt, damit gedruckte QR-Etiketten und Bezüge gültig bleiben. Bereits früher umbenannte Dübel (`…-1`) werden über `splitFrom` auch unter der alten ID gefunden (Suche und QR-Scan). Bei zwei Geräten gleichzeitig verhindert weiterhin die Versionsprüfung (Meldung «Stand veraltet», neu laden) doppelte Speicherung; eine serverseitige ID-Sequenz gibt es noch nicht.
- **INT-10 (b) Menge 0:** Eine ausdrückliche Menge 0 zählt nicht mehr als 1 (kein Phantom-Bestand). Fehlt die Mengenangabe ganz, gilt weiterhin 1. Betrifft Bestandsberechnung (Browser und Server), Ausbuchung beim Verkauf und Zusammenfassungen.
- **INT-10 (c) Datum:** «Heute» und das MHD (+2 Jahre) werden in Schweizer Zeit (Europe/Zurich) gebildet, nicht mehr in UTC. Damit gibt es zwischen 00:00 und 02:00 Uhr nicht mehr das Vortagesdatum, und das MHD ist nicht mehr einen Tag zu früh.
- **Offen: INT-10 (a)** Dübel-Sets werden als «beimpft» angelegt, gezählt wird nur «fertig durchwachsen» (sie sind nie Bestand). Das muss fachlich entschieden werden.
- **Achtung beim Einspielen:** Chargen mit Menge 0, die noch nicht archiviert sind, zählten bisher als 1 und zählen jetzt 0. Die Bestandsmeldung an WooCommerce kann dadurch bei einzelnen Artikeln sinken (richtigerweise). Vorher prüfen, siehe Anleitung im Pull Request.
- Neue Tests: `test/frontend-helpers.test.js` (IDs, Dübel-Aufteilung, Menge, Schweizer Datum) und ein Integrationstest für Menge 0.

# Version 1.5.27 – Absicherung der Oberfläche gegen eingeschleusten Code (SEC-04)

- **Escaping im Frontend:** Texte aus Daten (Sorte, SKU, Quelle, Notiz, Herkunft, Statusanzeigen, Etiketten, QR-Seite, Zusammenfassungs-Schaltflächen) werden jetzt überall maskiert, bevor sie in die Seite geschrieben werden. Werte in `onclick`-Attributen werden zusätzlich für HTML-Attribute maskiert.
- Geprüft mit Testdaten, die in allen Textfeldern Schadcode enthielten: vorher wurde er an 24 Stellen ausgeführt, jetzt an keiner mehr. Mit normalen Daten sieht die Oberfläche in 16 verglichenen Bereichen identisch aus.
- Nicht geändert: IDs (`x.id`) werden weiterhin direkt eingesetzt, sie entstehen in der App selbst (`next()`), nicht aus freien Texteingaben. Bei einem Import von Fremddaten mit ungewöhnlichen IDs sollte dies nachgezogen werden.
- Weiterhin offen: SheetJS (CDN) lokal ausliefern bzw. mit Prüfsumme (SRI) absichern (SEC-05).
- Keine Änderung an Server, Datenbank oder Datenformat.

# Version 1.5.26 – Vorauskasse reserviert Bestand

- Vorauskasse: Bestellungen im Status «wartend» (on-hold) reservieren jetzt ebenfalls Bestand; Storno/Ablehnung gibt ihn wieder frei. Bezahlte Bestellungen haben bei knappem Bestand Vorrang. Für wartende Bestellungen werden noch keine Produktionsaufträge ausgelöst.
- Bereits vorhandene wartende Bestellungen werden nach dem Update beim ersten «Mit WooCommerce abgleichen» nachträglich reserviert.

# Version 1.5.25 – Massnahmen aus dem IT-Audit (Phase 0 und Teile von Phase 1)

Datenbank und Datenformat bleiben kompatibel: bestehende Tabellen und Daten werden unverändert weiterverwendet,
es kommen nur zwei neue Tabellen hinzu (`app_sessions`, `app_webhook_queue`). Details: `docs/MASSNAHMEN_AUDIT_1_5_25.md`.

- Absturzfehler behoben (SEC-01): fehlerhafte Anfragen können den Server nicht mehr beenden.
- Gleichzeitige Webhooks gehen nicht mehr verloren (INT-02); Webhooks werden sofort quittiert, in der Datenbank eingereiht und bei Fehlern automatisch wiederholt (INT-05).
- Speichern nur auf aktuellem Datenstand (INT-01, INT-03): ein Browser mit veraltetem Stand wird abgewiesen und lädt neu.
- Bestand wird erst nach dem Speichern an WooCommerce gemeldet; fehlgeschlagene Meldungen werden automatisch wiederholt.
- Login: Sperre gegen Durchprobieren, zufällige Sitzungen in der Datenbank, zeitkonstanter Passwortvergleich (SEC-02, SEC-03).
- Sicherheits-Header (SEC-05), Backup-Wiederherstellung und Massenlöschung nur mit Admin-Passwort (SEC-06), keine Geräteeinträge für Unangemeldete (SEC-07).
- Kundendaten reduziert auf Namen (DSG-01); alte Reservierungsdatensätze werden bereinigt (INT-09).
- Falsche SKU-Zuordnung beseitigt (INT-06); Webhook-Topic wird geprüft (WOO-01); Timeout für WooCommerce-Aufrufe.
- Alarmierung über `/api/health?strict=1` und optional `ALERT_WEBHOOK_URL` (OPS-03).

# Version 1.5.24 – Wunschdatum je Bestellung

- Manuelles Versand- oder Bereitstellungsdatum je Bestellung, nur lokal gespeichert.
- Wunschdatum in der Übersicht deutlich markiert; für Sortierung vorrangig.
- Automatisch berechnetes Datum bleibt sichtbar; manuelles Datum kann entfernt werden.
- Bestehende Bemerkungen, Bestellgruppen und Reservierungen bleiben erhalten.

# Version 1.5.24 – Bemerkungen in Bestellübersicht hervorheben

- Bestellungen mit WooCommerce-Kundenbemerkung oder interner Bemerkung erhalten eine dezente gelbe Hervorhebung und den Hinweis «Bemerkung vorhanden».
- Bestellungen ohne Bemerkung bleiben unverändert.
- Bestehende Bestell-, Lager- und Reservierungslogik bleibt unverändert.

# Version 1.5.22 – Bestellbemerkungen

- WooCommerce-Kundenbemerkungen in der Bestellübersicht anzeigen.
- Separate interne Bemerkung pro Bestellung, dauerhaft serverseitig gespeichert.
- Interne Bemerkungen bleiben beim WooCommerce-Abgleich erhalten und werden nicht an WooCommerce übertragen.
- Versionsnummern aktualisiert.

# Version 1.5.22 – Abholbereit

- In der Bestellübersicht steht bei abholbereiten Abholbestellungen «Abholbereit» statt «Versandbereit».
- Die Anzeige für Versandbestellungen sowie Reservierungen und Bestandsberechnung bleiben unverändert.
- Versionsangaben auf 1.5.22 aktualisiert.

# Pilzverwaltung 1.5.22 – WooCommerce-Abgleich

- Sichtbare Statusanzeige beim manuellen Abgleich, mit laufenden Fortschrittsmeldungen.
- Aktuelle processing- und on-hold-Bestellungen werden vor der Einzelprüfung älterer Bestellungen importiert.
- Bereits vorhandene Bestellungen und Reservierungslogik bleiben erhalten.

# Version 1.5.22 – Bestellübersicht Korrektur

- Verarbeitung von WooCommerce `on-hold` und `processing` im Bestellabgleich.
- Datumsübernahme aus WooCommerce-Feld `latest_shipping_date` oder `_mykothek_latest_shipping_date`, ansonsten aus öffentlich zugänglichen ACF-Produktfeldern.
- Achtung: Falls ACF-Felder nicht per WooCommerce-REST ausgegeben werden, muss das beigefügte WordPress-Zusatzplugin aktiviert werden.
- Bestehende Reservierungs- und Archivlogik bleibt erhalten.

# Pilzverwaltung 1.5.18 – Bestellübersicht

- Drei Gruppen: In Bearbeitung – Versand, In Bearbeitung – Abholung, In Wartestellung.
- Aufsteigend nach spätestem Versand-/Bereitstellungsdatum, soweit aus WooCommerce-Produktmetadaten verfügbar.
- Datum am rechten Rand jeder Bestellung.
- WooCommerce on-hold wird neu importiert, ohne FIFO-Reservierung.
- Versionsnummern in Programm, Server und package.json vereinheitlicht.
- Hinweis: ACF-Lieferzeitfelder müssen über WooCommerce REST als Produkt-meta_data verfügbar sein, sonst erscheint „nicht verfügbar“.

# Pilzverwaltung – Projektstand 1.5.14

## Gerätesperre ein-/ausschaltbar
- In Administration → Geräteverwaltung gibt es jetzt einen zentralen Schalter für die Gerätesperre.
- Deaktiviert: alle Browsergeräte dürfen zugreifen und werden automatisch registriert; vorhandene Freigaben bleiben gespeichert.
- Aktiviert: nur ausdrücklich freigegebene Geräte dürfen auf interne APIs zugreifen.
- Das Umschalten ist immer mit APP_PASSWORD geschützt.
- So können zunächst alle gewünschten Geräte ohne Mitnahme des Master-PCs registriert und später gesammelt freigegeben werden.

# Pilzverwaltung – Projektstand 1.5.13

## Konsolidierte Gerätefreigabe
- Es gibt nur noch eine normale Zugangssperre: die serverseitige Gerätefreigabe.
- Ein freigegebenes Gerät benötigt im täglichen Betrieb kein zusätzliches APP_PASSWORD/Login mehr.
- APP_PASSWORD wird nur noch für die Erstfreigabe (Bootstrap) und für Änderungen in der Geräteverwaltung verwendet.
- Der Admin-Schlüssel wird nur für die aktuelle Browser-Sitzung gespeichert (sessionStorage), nicht dauerhaft in localStorage.
- Die frühere Funktion „Dieses Gerät abmelden“ wurde durch „Admin-Zugang sperren“ ersetzt; die Gerätefreigabe selbst bleibt dabei bestehen.
- Wird einem Gerät die Freigabe entzogen, sind die internen APIs für dieses Gerät sofort gesperrt.
- WooCommerce-Webhooks bleiben separat über ihren bestehenden Schutz erreichbar.

# Pilzverwaltung – Projektstand 1.5.11

## Änderungen 1.5.11
- 1000er-Dübelgebinde werden einzeln verwaltet; bestehende Bündel werden automatisch in Einzelpackungen aufgeteilt (z. B. 1/4 bis 4/4).
- Beim Abpacken aus einem 1000er-Gebinde wird nur die gewählte Einzelpackung als angebrochen markiert.
- Angebrochene 1000er-Dübelgebinde werden nicht mehr als WooCommerce-/FIFO-Verkaufsbestand gezählt; ungeöffnete 1000er bleiben verfügbar. Andere Dübelgrößen behalten die bisherige Bündellogik.
- Substratmischungen können bearbeitet und gelöscht werden.
- Sichtbare Erfolgsmeldungen oben für die zentralen Erstellvorgänge ergänzt.
- Verkaufsspritzen zeigen in der Übersicht zusätzlich Master/Herkunft.
- Enthält weiterhin den Aufgaben-Fix aus 1.5.10.

# Pilzverwaltung 1.5.8 stabil


## Änderungen in 1.4.61

- Mindestbestände können jetzt auch für **Rohstoffe** und **Labormaterialien** definiert werden.
- Die Auswahl greift direkt auf die im Produktkatalog aktivierten einfachen Lagerartikel dieser beiden Bereiche zu.
- Bei Unterschreitung erscheinen die Fehlmengen im Menü **Aufgaben** als eigene Gruppen **Rohstoffe** bzw. **Labormaterialien**.
- Die Aufgaben zeigen Bestand, Mindestbestand und Fehlmenge; der Aktionsbutton führt direkt in den jeweiligen Lagerbereich zur Zu-/Abgangsbuchung.

## Änderungen in 1.4.60

- Körnerbrut-Etiketten drucken neu zusätzlich das Gewicht des Beutels (z. B. `Gewicht: 2500 g`). Dies gilt sowohl für den Einzelbeutel- als auch den Chargendruck.

## Änderungen in 1.4.59

- Pro WooCommerce-SKU kann unter **Einstellungen → SKU-Mapping → Alle WooCommerce-SKUs** ein Standard-Lagerplatz hinterlegt werden.
- Der Standard-Lagerplatz gilt auch für bereits vorhandenen Bestand ohne eigene Lagerplatzangabe und wird dadurch in FIFO/Packliste berücksichtigt.
- Neu hergestellte Körnerbrut, Substratsäcke, Dübel, Verkaufsspritzen, Baumstämme und Dörrpilz-Lots übernehmen den Standard-Lagerplatz ihrer SKU automatisch.
- Importierte/einfache Lagerprodukte verwenden dieselbe Lagerplatz-Zuordnung; eine individuelle Lagerplatzangabe am Datensatz bleibt vorrangig.

## Änderungen in 1.4.56

- Bestellbezogen produzierte und versandbereite Chargen werden in der Bestellübersicht jetzt direkt als Deckung der zugehörigen Bestellposition erkannt.
- Explizit für eine Bestellung hergestellte Ware hat bei der Reservierung Vorrang vor allgemeinem FIFO-Bestand.
- Bestellgebundene Ware einer anderen Bestellung kann nicht versehentlich für eine fremde Bestellung reserviert werden.
- Sobald die bestellbezogene Ware versandbereit ist, verschwindet „Fehlen … / Kein Bestand zugeordnet“ und der Bestellstatus wechselt bei vollständiger Deckung auf „Versandbereit“.

## Änderungen in 1.4.55
- Dashboard auf Substratsäcke im Test und die drei Bestellstatus-Kennzahlen reduziert.
- Aufgaben: Auswahl-Checkboxen für Produktionsblätter vergrössert und sauber ausgerichtet.
- Mindestbestand: doppelte Karte „Aktive Warnungen“ entfernt; Warnungen bleiben zentral unter Aufgaben.
- SKU-Mapping: Stammdaten und alle WooCommerce-SKUs standardmässig eingeklappt; Aktion „Aus Auto-Zuordnung entfernen“ direkt neben der SKU.
- WooCommerce Sync: Auto-Sync nach Produktgruppe steht zuoberst; Sync-Protokoll ist standardmässig eingeklappt.
- Daten: Testdaten-Reset erfordert die Texteingabe TESTDATEN und erstellt vorher ein Server-Backup.
- Lagerplätze: zusätzliches freies Feld für neue Orte/Räume.
- Backups: automatisches Tagesbackup beim Serverstart bzw. stündliche Prüfung, 90 Tage Aufbewahrung; Tagesbackups werden in der Wiederherstellungsliste gekennzeichnet.


Änderungen in 1.4.53:

- WooCommerce-Bestandsanzeige zeigt jetzt getrennt: **Physisch · Reserviert · Verfügbar**.
- Der an WooCommerce geschriebene Bestand bleibt **Verfügbar = Physisch − Reserviert**.
- Nach Abschluss einer Bestellung wird die Reservierung zur endgültigen Ausbuchung; dadurch stimmen physischer und verfügbarer Bestand wieder überein.
- QR-Verkauf Körnerbrut korrigiert: Es wird nur noch der konkret gescannte Beutel ausgebucht; kein FIFO-Ausbuchung anderer Beutel derselben SKU.
- QR-Verkauf Baumstämme bleibt datensatzbezogen: Die eingegebene Menge wird ausschliesslich vom gescannten Baumstamm-Datensatz abgezogen.

- QR-Scan Holzstämme: neue Aktion „Verkaufen“ mit Mengeneingabe; Teilverkauf reduziert den Bestand, vollständiger Verkauf setzt den Datensatz auf verkauft.
- Baumstamm-Verkäufe werden im Archiv protokolliert und lösen über die bestehende Auto-Sync-Logik die WooCommerce-Bestandsaktualisierung aus.
- Neue WooCommerce-Bestellungen werden über Webhooks nur noch dann aktiv importiert, wenn ihr Status `processing` ist.
- Bereits abgeschlossene (`completed`), stornierte, erstattete oder fehlgeschlagene Bestellungen können durch verspätete Webhooks nicht mehr als neue aktive Aufträge erscheinen.
- Bekannte Bestellungen werden beim Wechsel auf einen Endstatus automatisch aus den aktiven Bestell-, Dashboard- und Packlisten entfernt und unter „Abgeschlossen / archiviert“ geführt.
- Bei `completed` werden bestehende FIFO-Reservierungen weiterhin endgültig ausgebucht; bei Storno/Erstattung/Fehler werden sie freigegeben.
- Der manuelle WooCommerce-Abgleich kann eine tatsächlich wieder auf `processing` gesetzte Bestellung wieder aktivieren.


- Auswahl „Quelle unbekannt“ unterscheidet gleiche Arten jetzt nach Master bzw. Herkunft; die gewählte Identität wird am neuen Datensatz mitgespeichert.

Änderungen in 1.4.47:
- Körnerbrut und Verkaufs-/Master-Spritzen: Aktion „beimpft“ verschiebt den verwendeten Datensatz sofort ins Archiv.
- Dübel-Etikett L7874: Pilzart steht neu an erster Stelle gross/fett; Quelle/Master, Datum und DUE-ID folgen; die Zeile „Anzahl“ entfällt.
- „Quelle Typ: unbekannt“ verwendet in Flüssigmyzel, Körnerbrut, Substrat, Dübel, Spritzen und Holzstämmen eine gemeinsame Auswahl bestehender Strains statt freier Neubenennung.
- Übergangsbestand mit unbekannter exakter Quelle wird bei identischer SKU trotzdem in Mindestbeständen mitgezählt.


Änderungen in 1.4.45:
- WooCommerce-Bestellungen können mit „Mit WooCommerce abgleichen“ vollständig geprüft werden.
- In WooCommerce gelöschte/weggeworfene Bestellungen werden lokal als „extern gelöscht“ archiviert und ihre FIFO-Reservierungen freigegeben.
- Zugehörige offene Produktionsaufträge werden bei extern gelöschten Bestellungen beendet.
- Extern gelöschte Bestellungen verschwinden aus aktiven Dashboard-/Packlisten und können anschließend lokal endgültig gelöscht werden.
- Der Abgleich importiert weiterhin neue processing-Bestellungen und aktualisiert Statusänderungen.

- Live-Aktualisierung: geöffnete Pilzverwaltung prüft alle 5 Sekunden schlank den Serverstatus.
- Bei serverseitigen Änderungen (z. B. WooCommerce-Webhooks) werden die aktuellen Daten automatisch nachgeladen; F5 ist nicht mehr nötig.
- Neue bzw. auf `processing` wechselnde WooCommerce-Bestellungen werden mit einer kurzen Meldung eingeblendet.
- Während Eingabefelder aktiv bearbeitet werden oder ein Speichervorgang läuft, wird die automatische Aktualisierung zurückgestellt, damit keine Eingabe überschrieben wird.

Änderungen in 1.4.42:

- WooCommerce-Sync übersichtlicher: alle alten Stammdaten-SKUs und später importierten SKUs werden gemeinsam angezeigt.
- Auto-Sync zentral je SKU und gruppenweise ein-/ausschaltbar.
- Neue Gruppen Rohstoffe und Labormaterialien ergänzt.
- Nicht mehr benötigte Verbindung-prüfen-Karte aus der Oberfläche entfernt.

- WooCommerce-Erst-Ping an `/api/woo/webhook` wird mit HTTP 200 bestätigt, auch wenn er keine Signatur enthält.
- Nicht signierte Ping-/Testanfragen lösen ausdrücklich keine Bestellung, Reservierung oder Bestandsbewegung aus.
- Echte signierte Webhooks werden weiterhin mit `WC_WEBHOOK_SECRET` geprüft; eine falsche Signatur ergibt weiterhin HTTP 401.

Änderungen in 1.4.40:
- L7872 aus der Druckvorlagen-Auswahl entfernt.
- Flüssigmyzel, Körnerbrut und Dübel verwenden automatisch L7874.
- Normale Substratsäcke bleiben L7871; nur aus Bestellung → Fehlbestand → Produzieren erzeugte Substratsäcke verwenden L7874.
- Bestellbezogene Substratetiketten zeigen die Bestellnummer.
- Automatischer Etikettendruck gruppiert unterschiedliche Formate auf getrennte A4-Seiten.
- Separate Startposition sowie horizontale/vertikale Druckkorrektur für L7871 und L7874.

# Projektstand 1.4.30 stabil

Aktueller Schwerpunkt: Druckkorrektur L7874.

Korrigiert:
- Grosse Etiketten L7874: spaltenabhängige horizontale Korrektur.
- QR-Code kleiner und nicht mehr randbündig.
- Inhalte sollen auf linker/rechter Spalte nicht mehr angeschnitten werden.

Weiterhin prüfen:
- Testdruck L7874 auf Normalpapier, gegen Etikettenbogen halten.
- Falls nötig nur noch Feinkalibrierung über mm-Korrektur.


## 1.4.30
- Mindestbestände können jetzt bearbeitet werden.
- Formular lädt bestehende Werte und aktualisiert den vorhandenen Eintrag.


## 1.4.30
- Flüssigmyzel-Tabelle und L7874-Flaschenetiketten korrigiert.


## Version 1.4.30
- Flüssigmyzel verwendet standardmäßig Avery L7874.
- Etikett: Pilzart, Quelle/Master, Datum und ID links untereinander.
- QR-Code rechts; keine SKU auf Flüssigmyzel-Etiketten.


## Neu in 1.4.30
- Archiv-Detailansicht mit vollständigen Produktdaten und Rückverfolgbarkeit.
- Neuer Reiter Aufgaben: Arbeiten nach Petrischalen, Flüssigmyzel, Körnerbrut, Substratsäcken, Dübeln, Holzstämmen und Lager gebündelt.


## Version 1.4.30
- Aufgaben-Reiter vollständig auf Mindestbestände umgestellt.
- Nur tatsächliche Fehlmengen werden angezeigt.
- Aufgaben nach Produktionsbereich als aufklappbare Gruppen gebündelt.
- Anzeige von Bestand, Mindestbestand und konkret herzustellender Menge.


## 1.4.30
- Master/Herkunft wird bei Mindestbeständen explizit gespeichert und beim Bearbeiten wiederhergestellt.
- Bestehende Mindestbestände bleiben erhalten; eindeutige ältere Einträge werden automatisch ergänzt, mehrdeutige als „Zuordnung prüfen“ markiert.
- Mindestbestände und Warnungen sind nach Bereich als Accordions gebündelt.


## Version 1.4.30
- Fünf zusätzliche 20-ml-SKUs für Verkaufsspritzen ergänzt: Aaur_Flü_20ml, Srug_Flü_20ml, Gfro_Flü_20ml, Tver_Flü_20ml, Ledo_Flü_20ml.
- Bestehende SKU-Einträge unverändert belassen.


## Version 1.4.30
- Petrischalen-Mindestbestand zeigt Master/Herkunft wie die übrigen Kulturstufen.
- Für jeden aktiven Wild-Master wird automatisch ein Petrischalen-Mindestbestand von 2 angelegt, sofern noch kein passender Eintrag existiert. Manuelle Werte werden nicht überschrieben.
- Aufgaben zeigen Master/Herkunft.
- Aufgabenblatt kann nach Bereichen ausgewählt und gedruckt werden.

## Version 1.4.30
- Petrischalen können jetzt bei Anlageart direkt **aus einer bestehenden, durchgewachsenen Petrischale** erzeugt werden.
- Strain, Master/Herkunft und Rückverfolgbarkeit werden automatisch von der Quell-Petrischale übernommen.


## 1.4.30 – Etikettenkorrekturen
- Dörrpilz-Eimer L7874: Pilzart gross oben, Eimer-ID darunter, Datum darunter.
- Petri aus Petri: bei gekauften/sonstigen Kulturen wird die ursprüngliche Herkunft vererbt und auf dem Etikett verwendet; die Quell-Petri-ID wird nicht als Herkunft gedruckt.


## 1.4.30
- Petri→Petri-Etiketten verfolgen bei gekauften/sonstigen Kulturen die ursprüngliche Herkunft rekursiv zurück.
- Interne Kultur-IDs (PET-/DK-/LC-/KB-) werden nicht mehr als Herkunft auf Petri-Etiketten gedruckt.


## 1.4.30
- Flüssigmyzel-Übersicht: separate Spalte Herkunft (Wild = Master-ID, gekauft = ursprüngliche Herkunft).
- Direktes Elternprodukt bleibt separat sichtbar.
- Etikettendruck für Flüssigmyzel unverändert.


## 1.4.30
- Datensatz-Bearbeitung für Produktionsbereiche ergänzt.
- WooCommerce-Testintegration vorbereitet: Gruppenauswahl, Einzel-SKU-Auswahl, Bestand prüfen und kontrolliert synchronisieren.
- Automatischer Dauerabgleich ist bewusst noch nicht aktiviert.


## 1.4.32 WooCommerce Variations-Sync
- Bestands-Sync erkennt variable WooCommerce-Produkte/Child-Variationen.
- Child-Bestand wird über `/products/<parent_id>/variations/<variation_id>` geschrieben.
- Nach dem Schreiben wird der Bestand nochmals gelesen und nur bei bestätigtem Wert als synchronisiert gemeldet.

## Neu in 1.4.32
- WooCommerce-Produktpalette kann vollständig (alle Produkte/Variationen mit SKU) eingelesen werden.
- Bestehende SKUs werden beim Import ausdrücklich nicht verändert; nur neue SKUs werden ergänzt.
- Lokaler Produktkatalog mit Bereich, Bestandsart (keine / einfacher Stückbestand / Chargen-FIFO) und Sync-Aktivierung.
- Neue Verkaufsbereiche Rohstoffe und Labormaterialien.
- Einfache Bestandsbuchungen mit + Zugang / - Abgang und Buchungsprotokoll.
- Lagerplatzverwaltung (z.B. Kühlraum / Regal / Kiste 123) und Zuordnung im Bearbeiten-Dialog.
- WooCommerce-Bestellungen mit Status "In Bearbeitung" können eingelesen werden; FIFO-Kommissioniervorschlag zeigt Batch und Lagerplatz.
- Der Bestellbereich verändert Bestände in dieser Version bewusst noch nicht automatisch; er dient zuerst der sicheren Zuordnungs-/Kommissionierprüfung.


## 1.4.35 – Bestellungen abrufen
- `showWrap()` ist jetzt eine globale UI-Hilfsfunktion.
- WooCommerce-Bestellungen lassen sich abrufen, ohne den JavaScript-Fehler `showWrap is not defined`.
- Keine Änderungen an Bestands- oder Datenbanklogik.


## 1.4.35
- „Säcke im Verkauf“ korrigiert: gemeint sind leere Mikrofiltersäcke, nicht beimpfte Substratsäcke.
- Neuer Katalogbereich „Mikrofiltersäcke“ mit einfachem Stückbestand (+/- Buchungen) und Lagerplatz.
- Produktions-Substratsäcke bleiben vollständig getrennt und unverändert.
- WooCommerce-Gruppe „Mikrofiltersäcke“ ergänzt, ohne bestehende SKU-Zuordnungen automatisch umzuschreiben.

## 1.4.36 – Lagerplätze / Packliste
- Lagerplätze neu als Raum → Regal → Kiste aufgebaut; separates Code-Feld entfernt.
- Raum ist ein Dropdown mit Kühlraum, Durchwachsungsraum, Abpackraum und Sonstiges.
- Lagerplätze können bearbeitet, deaktiviert und wieder aktiviert werden; bestehende Zuordnungen bleiben erhalten.
- Alte Lagerplätze aus früheren Versionen werden weiterhin lesbar dargestellt.
- Pack-/Versandliste ist nach Raum → Regal → Kiste → Bestellung sortiert und zeigt diese drei Angaben in getrennten Spalten.


## 1.4.37 – Bestellproduktion / Quellenverbrauch
- Dashboard-Warnliste entfernt; stattdessen Bestellungen offen, packbereit und mit Fehlbestand.
- Neu importierte WooCommerce-SKUs erscheinen sofort im SKU-Mapping.
- Dübel können aus bestehenden Dübeln/Grossgebinden umgepackt werden; Rückverfolgbarkeit bleibt erhalten.
- Körnerbrut- und Dübelquellen können als „Angebraucht“ markiert oder per Checkbox vollständig aufgebraucht und archiviert werden.
- Bestell-Fehlbestand öffnet die normale Produktionsmaske (KB/Substrat/Dübel/Spritzen), mit Bestellbezug auf erzeugten Datensätzen und Etiketten.
- Körnerbrut-Quellenauswahl für Substratproduktion robuster (Kühlschrank-Status normalisiert).


## 1.4.38 – Körnerbrut aus Körnerbrut / Quellenstatus
- Körnerbrut kann neu auch aus vorhandener, fertiger Körnerbrut hergestellt werden.
- Bei KB → KB kann die Quelle manuell als vollständig aufgebraucht markiert und ins Archiv verschoben werden.
- Ohne Markierung bleibt die Quell-Körnerbrut aktiv und erhält den Hinweis „Angebraucht“.
- Hinweisfeld bei Substrat aus Körnerbrut sprachlich/optisch bereinigt.


## Version 1.4.40 – WooCommerce Echtzeit/FIFO
- Servergeführte Woo-Reservierungen (`wooReservations`) gegen Doppelbelegung.
- `processing`: FIFO-Reservierung je Bestellposition.
- `completed`: reservierte Ware endgültig ausbuchen.
- `cancelled` / `refunded` / `failed`: Reservierung freigeben.
- Automatische Bestandsrückmeldung an WooCommerce bei lokalen Bestandsänderungen für aktivierte Sync-SKUs.
- Signierter WooCommerce-Webhook `/api/woo/webhook` mit `WC_WEBHOOK_SECRET`.
- Sync-Protokoll (`wooSyncLog`) und Wiederholungsfunktion in der Oberfläche.
- Manuelles Abrufen der Bestellungen baut ebenfalls serverseitig FIFO-Reservierungen auf.
- Servergeführte Woo-Daten werden bei normalen Browser-Speichervorgängen gegen Überschreiben durch veraltete Browserdaten geschützt.


## 1.4.45
- Etiketten ohne SKU werden bei „noch nicht gedruckt“ zuverlässig angezeigt; SKU ist keine Voraussetzung für den Etikettendruck.
- SKU-Auswahl bei Körnerbrut, Substrat, Dübeln und Spritzen reagiert sofort auf Quellen-/Variantenwechsel und wählt die passende SKU neu vor.
- Veraltete/doppelte SKUs können im SKU-Mapping aus der automatischen Zuordnung entfernt und bei Bedarf wieder aktiviert werden.
- Bei Verkaufs- und Master-Spritzen wurde die Aktion „fertig durchwachsen“ entfernt; abgefüllte Spritzen sind sofort einsatzbereit.


## 1.4.51
- WooCommerce Auto-Sync: Beim erstmaligen Einschalten einer einzelnen SKU oder einer ganzen Gruppe wird der aktuell verfügbare interne Bestand sofort als Initialbestand an WooCommerce übertragen. Warten oder eine zusätzliche Lagerbewegung ist nicht mehr nötig.
- Das gilt einheitlich für alle Produktgruppen, inklusive Holzstämme.

## 1.4.51
- QR-Scan Körnerbrut: neue Aktion „Körnerbrut verkaufen“ mit Mengeneingabe.
- Bei mehreren Beuteln derselben SKU werden die ältesten verkaufsbereiten Körnerbrut-Beutel FIFO ausgebucht.
- Verkauf setzt die betroffenen Beutel auf „verkauft“, archiviert/protokolliert die Bewegung und löst über die bestehende Bestandslogik den WooCommerce-Auto-Sync aus.


## Version 1.4.59
- Körnerbrut-Etiketten: neue Chargen speichern Chargenstückzahl und Beutelposition.
- Etikettendruck wahlweise 1 Etikett pro Beutel (Standard) oder 1 Etikett pro Charge.
- Körnerbrut-Etikett zeigt Stückzahl bzw. Beutelposition/Chargengrösse.


## 1.4.59
- Körnerbrut und Dübel: Etikettenwahl pro Einzelgebinde oder pro Charge.
- Dübel-Etiketten zeigen Packungsgrösse und bei mehreren Packungen die Position innerhalb der Charge.
- Beim Vererben von fertig durchwachsenen Dübeln in kleinere Gebinde werden die neuen Gebinde direkt als fertig durchwachsen angelegt.


## Neu in 1.4.67 – Lungenseitling-Experimentiersets
- Körnerbrut-Produktion unterstützt neu 150 g.
- Lungenseitling 150 g wird fest `Ppul_Kör_150g` zugeordnet und ist Komponente von `Ppul_Exp_150g`.
- Lungenseitling 600 g wird fest `Ppul_Kör_600g` zugeordnet und ist Komponente von `Ppul_Exp_600g`.
- Lungenseitling 1000 g bleibt `Ppul_Kör_1000g`; die einstellbare Set-Reserve schützt den gewünschten Anteil für `Ppul_Exp_1000g`.
- Die Stücklisten mit Stroh- und Nadelholzpellets bleiben unverändert.


## Neu in 1.4.67 – Set-Reserve direkt bei Mindestbeständen
- Beim Mindestbestand `Ppul_Kör_1000g` erscheint beim Bearbeiten das Feld **Für Experimentierset reservieren**.
- Der Wert wird direkt als Set-Reserve im Produktkatalog gespeichert und schützt diese Stückzahl für `Ppul_Exp_1000g`.
- Die Tabelle der definierten Mindestbestände zeigt die Set-Reserve separat von der Produktionsreserve an.


## Neu in 1.5.4 – Körnerbrut erst im Kühlschrank verkaufsbereit

Körnerbrut wird für WooCommerce-Bestand, Set-Stücklisten und FIFO-Reservierungen nur noch berücksichtigt, wenn ihr Status exakt `im Kühlschrank` ist. Beutel mit `am durchwachsen` oder anderen Zwischenstatus bleiben physisch in der Pilzverwaltung sichtbar, erhöhen aber keinen synchronisierten bzw. reservierbaren Verkaufsbestand.


## 1.5.4
Woo-Bestand und FIFO berücksichtigen die aktive Produktionsreserve zentral. Körnerbrut zählt nur im Kühlschrank; verfügbare Menge = verkaufsbereiter Bestand minus Bestellreservierungen minus Produktionsreserve minus ggf. Set-Reserve.
## Neu in 1.5.4

- Geräteverwaltung registriert nur noch echte Browsergeräte; Healthchecks, `Go-http-client`, Woo-/API-Clients und ähnliche Serveraufrufe werden ignoriert. Alte technische Geräteeinträge werden beim Öffnen der Geräteliste bereinigt.
- Administration: Backup-Bereich ist standardmässig eingeklappt.
- Warnungen & Erinnerungen wurden auf die MHD-Warnung für Dörrpilz-Lots reduziert.
- Die früheren allgemeinen „Heute fällig / Hinweise“-Meldungen für Kulturen wurden entfernt; fällige Hinweise beziehen sich nur noch auf Dörrpilz-MHD. Aufgaben, Mindestbestände und Bestelllogik bleiben unverändert.



## 1.5.4
- Körnerbrut kann neu direkt aus aktiven Master-Spritzen hergestellt werden.
- Rückverfolgbarkeit speichert die Master-Spritze als Quelle; die automatische SKU-Zuordnung verwendet deren Strain/Master.


## 1.5.6 – Substratsack-Etiketten

- Normale Substratsäcke verwenden neu HERMA 4271 (48,3 × 16,9 mm) statt der bisherigen kleinen Vorlage.
- Pro physischem Substratsack wird ein eigenes HERMA-4271-Etikett erzeugt; bei einer Charge mit Menge 20 also 20 Etiketten.
- Zusätzlich werden pro normaler Substrat-Charge 1, 2 oder 3 Avery-L7874-Regaletiketten mit QR-Code erzeugt.
- Der QR-Code der Regaletiketten verweist auf dieselbe Substrat-Charge, damit am Regal/Tablar schnell gescannt werden kann.
- HERMA 4271 hat eigene Startposition sowie horizontale/vertikale Druckkalibrierung.
- Test- und bestellbezogene/Webshop-Substratsäcke behalten ihre bisherige Sonderlogik.


## 1.5.8 – Mindestbestand bei unbekannter Quelle

Bei Mindestbeständen und Aufgaben ist eine vorhandene SKU jetzt die führende Zuordnung. Bestände mit momentan unbekannter Quelle werden bei passender SKU vollständig mitgezählt; das spätere Nachtragen der Herkunft verändert die Bestandsmenge nicht.


## Korrektur 1.5.9 – Körnerbrut-Mindestbestand nach SKU
- Bei Körnerbrut ist die SKU für den Mindestbestandsabgleich führend.
- Bestehende Mindestbestände ohne gespeicherte SKU leiten die SKU aus Pilzart + Variante ab, sofern eindeutig verfügbar.
- Herkunft/Master schliesst manuell erfasste Körnerbrut mit derselben SKU nicht mehr aus.
- Beim Anlegen/Bearbeiten eines Körnerbrut-Mindestbestands wird die passende SKU automatisch vorausgewählt bzw. beim Speichern ergänzt.

## Änderung 1.5.10 – Aufgaben: Mindestbestand nach physischem SKU-Bestand
- Produktionsaufgaben aus Mindestbeständen berechnen die Fehlmenge jetzt als `Mindestbestand - tatsächlicher SKU-Bestand`.
- Die Produktionsreserve wird dabei nicht mehr vom Bestand abgezogen. Sie bleibt ausschließlich für WooCommerce/FIFO bzw. den verkaufsverfügbaren Bestand relevant.
- Dadurch stimmen Mindestbestand und Aufgaben wieder überein: z. B. Mindestbestand 16 bei Bestand 14 => 2 herstellen, unabhängig von einer Produktionsreserve.


## Version 1.5.12 – Gerätefreigabe aktiv
- Gerätezugriff serverseitig aktiviert: interne API-Endpunkte sind nur von freigegebenen Browser-Geräten erreichbar.
- Geräte werden über einen kryptografisch zufälligen, HttpOnly/Secure/SameSite-Geräte-Token erkannt; es wird keine MAC-Adresse benötigt oder ausgelesen.
- Das erste Gerät kann nach Eingabe des korrekten `APP_PASSWORD` als Bootstrap-Admin-Gerät freigegeben werden.
- Weitere neue Geräte registrieren sich beim ersten Aufruf, bleiben aber gesperrt, bis sie auf einem bereits freigegebenen Gerät unter Administration → Geräteverwaltung freigegeben werden.
- Entzieht man einem Gerät die Freigabe, werden weitere interne API-Zugriffe sofort mit HTTP 403 blockiert.
- WooCommerce-Webhooks und Healthcheck bleiben von der Gerätesperre ausgenommen; WooCommerce-Webhooks bleiben über `WC_WEBHOOK_SECRET` signaturgeschützt.
- `APP_PASSWORD` ist bei aktiver Gerätesperre erforderlich.

## Version 1.5.15 – Passwort + Gerätesperre + Rescue
- Der normale Zugriff auf interne Daten benötigt jetzt immer eine erfolgreiche Anmeldung mit `APP_PASSWORD`, auch wenn die Gerätesperre deaktiviert ist.
- Nach erfolgreicher Anmeldung wird ein sicherer HttpOnly/Secure/SameSite-Strict Login-Cookie gesetzt (1 Jahr). Das Passwort wird dabei nicht im Cookie gespeichert.
- Bei aktiver Gerätesperre gilt zusätzlich: Das Browser-Gerät muss freigegeben sein. Ausnahme ist nur der Rescue-Zugang.
- Optionaler Notfallzugang über die Render-Umgebungsvariable `RESCUE_PASSWORD`. Dieses Passwort setzt einen getrennten Rescue-Login und darf die Gerätefreigabe umgehen, damit eine versehentliche Aussperrung repariert werden kann.
- `RESCUE_PASSWORD` sollte sich deutlich von `APP_PASSWORD` unterscheiden und nur für Notfälle aufbewahrt werden.
- Bei deaktivierter Gerätesperre können Geräte bequem registriert werden, die Pilzverwaltung selbst bleibt aber weiterhin passwortgeschützt.

## Korrektur Wartestellung / Experimentiersets (20.10.2026)
- `on-hold` mit vollständiger Verfügbarkeit zeigt `Bestand verfügbar` statt `Versandbereit`.
- Set-Komponenten in Wartestellung zeigen die aktuell verfügbare Menge und `Nicht reserviert` statt irreführend `0/1 reserviert` und `Fehlt 1`.
- Die FIFO-Vorschau für einfache Lagerartikel berücksichtigt nun Produktionsreserve und Set-Reserve; Reservationen anderer nicht mehr aktiver Processing-Bestellungen werden nicht als Verbrauch gerechnet.
- Es werden durch die Vorschau keine Reservationen angelegt. Bestehende WooCommerce-Reservationen bleiben serverseitig verwaltet.
