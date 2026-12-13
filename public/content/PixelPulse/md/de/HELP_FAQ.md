# Pixel Pulse — Hilfe & Häufig gestellte Fragen {: data-toc-key="top" }

Willkommen zum offiziellen Hilfe- und FAQ-Leitfaden für **Pixel Pulse**! Egal, ob Sie Dezibel in Echtzeit messen, die akustische Belastung über 24 Stunden verfolgen oder Ihr Hörbudget auf Ihrem Android-Smartphone und Ihrer **Wear OS**-Smartwatch überwachen: Dieser Leitfaden deckt jede Funktion, jedes Backup-Format und jeden Schritt zur Fehlerbehebung ab.

## Erste Schritte {: data-toc-key="getting-started" }

### 1. Die Hauptansicht des Pegelmessers verstehen {: data-toc-key="main-screen" }

- **Ausdrucksstarke Dezibel-Anzeige:** Angetrieben von der **Acoustic Engine v2.1** (`AudioRecord` + benutzerdefinierte FFT mit Hann-Fensterkompensation) passt die Anzeige Farbe und Schriftstärke dynamisch über 7 Intensitätszonen an (**Leise**, **Ruhig**, **Normal**, **Laut**, **Sehr laut**, **Schädlich**, **Schmerzhaft**).
- **Live-Sitzungsstatistiken:** Zeigt **MIN**, **AVG** und **MAX** in Dezibel in Echtzeit neben einer laufenden Wellenform und einer Zeitanzeige für die verstrichene Dauer an.
- **Steuerung der Aufnahmezustände:** Nutzt eine klare Zustandsmaschine (**Start**, **Pause / Fortsetzen**, **Stopp**, **Neustart**), die das Mikrofon bei jeder Pause sofort freigibt, um Akku zu sparen.
- **Echte Hintergrundaufnahme:** Aktivieren Sie **Hintergrundaufnahme** unter **Einstellungen > Pegelmesser** (oder **Benachrichtigungen**), um auch bei minimierter App weiter aufzunehmen. Eine aktive, nach dB eingefärbte Vordergrundbenachrichtigung ermöglicht das **Speichern** oder **Stoppen** direkt über die Benachrichtigungsleiste (mit nativen erweiterten Layouts auf Samsung-Geräten). Außerdem können Sie **Automatischer Aufnahmestart** aktivieren, um sofort beim Öffnen der App zu messen.
- **Anpassbare Aktionsleiste und Visualisierungen:** Kostenlose Nutzer können zwischen den Hintergründen **Legacy** und **Fluid Wave** wechseln, während **Pixel Pulse+** die **Dynamic Wave**-Physik, **über 9 Farbthemen**, **Reines Schwarz AMOLED** und den **Pegelmesser-Werkzeugleisten-Editor** per Drag-and-Drop freischaltet.

### 2. Wie funktioniert die Mikrofonkalibrierung? {: data-toc-key="calibration" }

Jedes Mikrofon in Smartphones und Smartwatches weist geringfügige Unterschiede bei Hardware-Empfindlichkeit und automatischer Verstärkung auf. Mit dem kostenlosen **Kalibrierungswerkzeug** können Sie Pixel Pulse an einem Referenz-Schallpegelmesser ausrichten:

- **Großer ±50-dB-Bereich:** Passen Sie den Versatz stufenlos mit dem Schieberegler an oder nehmen Sie Feineinstellungen in exakten **1,0-dB-Schritten** über die Schaltflächen **`-`** und **`+`** vor.
- **Schutz vor extremem Versatz:** Wenn Sie einen Versatz von **±25 dB oder mehr** einstellen, blendet Pixel Pulse ein adaptives Warnbanner ein, das daran erinnert, dass extreme Versätze Maximalwerte abschneiden oder verzerren können.
- **Hinweis zur Engine v2.1:** Wenn Sie Pixel Pulse vor Version **1.25.0** kalibriert haben, wird eine schnelle Neukalibrierung aufgrund der aktualisierten physikalischen Basis der Acoustic Engine v2.1 empfohlen.

## Sitzungsverlauf, Exporte & Papierkorb {: data-toc-key="session-history" }

### 1. Wie speichere, filtere und wiedergebe ich Sitzungen? {: data-toc-key="manage-sessions" }

- **Speichern und Wiedergeben:** Pausieren oder stoppen Sie eine Aufnahme und tippen Sie auf **Speichern** (oder tippen Sie direkt in der Benachrichtigung zur Hintergrundaufnahme auf **Speichern**). Öffnen Sie eine beliebige Sitzung, um ihre interaktive Wellenform zu prüfen — entwickelt mit spitzenbewahrendem Downsampling für flüssiges Scrollen mit 60 fps selbst bei mehrstündigen Aufnahmen — und geben Sie sie mit **Automatischer Geschwindigkeit** (skaliert die Wiedergabe automatisch auf ca. 15 Sekunden) oder manuellen Geschwindigkeiten wieder.
- **Suche, Mehrfachfilter & Metadaten:** Suchen Sie Aufnahmen nach Namen, sortieren Sie nach Datum oder Titel und kombinieren Sie Filter (**Telefonquelle**, **Uhrenquelle**, **Live-Überwachung**, **Favoriten**) im Filterbereich. Tippen Sie bei einer Sitzung auf **Metadaten**, um Aufnahmegerät, Kalibrierungsversatz, Frequenzbewertung und verwendete Aktualisierungsrate einzusehen.
- **Massenauswahl:** Drücken und halten Sie eine Sitzung, um mehrere Aufnahmen auszuwählen, als Favorit zu markieren oder zu löschen (wobei **Alle auswählen** Ihren gesamten gefilterten Datenbestand erfasst).

### 2. Wie exportiere ich meine Daten? {: data-toc-key="exporting" }

Öffnen Sie eine gespeicherte Sitzung und tippen Sie auf **Exportieren**:

- **Als reinen Text kopieren (Kostenlos):** Kopiert eine übersichtliche Textzusammenfassung mit Dauer sowie Min-/Avg-/Max-Werten in die Zwischenablage.
- **Teilbare Bildexporte `[Plus+]`:** Erzeugt hochauflösende visuelle Zusammenfassungen (**Bild mit Statistiken** oder **Nur Diagramm**) mit sofortiger Vorschau zum Speichern in der Galerie oder zum direkten Teilen.
- **Als CSV exportieren `[Plus+]`:** Exportiert den vollständigen Dezibelverlauf mit Zeitstempeln als `.csv`-Tabelle für Excel, Google Sheets oder wissenschaftliche bzw. technische Analysen.

### 3. Papierkorb & Löschen nach Zeitraum {: data-toc-key="recycle-bin" }

Pixel Pulse verwendet sowohl auf dem Telefon als auch auf Wear OS **weiches Löschen**, damit versehentliches Löschen jederzeit rückgängig gemacht werden kann:

- **Papierkorb:** Gelöschte Sitzungen und Belastungsdatensätze werden in **Einstellungen > Datenverwaltung > Papierkorb** verschoben (unterteilt in die Tabs **Sitzungen** und **Belastung** mit SQL-gestütztem Endlos-Scrollen). Stellen Sie Einträge einzeln oder gesammelt wieder her oder löschen Sie sie jederzeit endgültig.
- **Automatische Löschfrist:** Konfigurieren Sie die automatische Bereinigung des Papierkorbs (**7, 14, 30, 45 Tage** oder **Nie**) in den Papierkorbeinstellungen — automatisch synchronisiert zwischen Telefon und Uhr.
- **Löschen nach Zeitraum:** Löschen Sie Belastungsdatensätze für einen **Einzelnen Tag** (einschließlich bestimmter Stundenbereiche) oder einen benutzerdefinierten **Datumsbereich** gezielt per weichem Löschen. Pixel Pulse zeigt vorab die geschätzte Anzahl an Datensätzen und die Auswirkung auf den Speicherplatz an, bevor eine Sicherheitsabfrage per **Wischen zum Bestätigen** erforderlich ist.

## Wear OS-Begleiter {: data-toc-key="wear-os" }

Die **Pixel Pulse**-App für Wear OS bietet ein eigenständiges Smartwatch-Erlebnis, funktioniert unabhängig am Handgelenk und synchronisiert sich nahtlos mit Ihrem Telefon.

### 1. Eigenständige Aufnahme & Pegelmesser {: data-toc-key="wear-recording" }

Nehmen Sie manuelle Sitzungen auf oder führen Sie eine 24-Stunden-Überwachung im Hintergrund direkt auf der Uhr aus, selbst wenn das Telefon außer Reichweite ist. Wählen Sie zwischen den runden OLED-Hintergründen **Legacy**, **Fluid Wave** und **Dynamic Wave** `[Plus+]`.

### 2. Lückenlose V2-Synchronisierung {: data-toc-key="wear-sync" }

Wenn sich die Uhr wieder mit dem Telefon verbindet, führt Pixel Pulse einen **V2-Inventar-Handshake** über den **Android Wearable Data Layer (`ChannelClient`)** durch, um Datenbank-Zeitstempel abzugleichen und nur fehlende Sitzungen oder Belastungsänderungen zu übertragen — dadurch werden Duplikate vermieden und beide Geräte bleiben synchron. Zudem können Sie jederzeit in den Einstellungen eine vollständige **Alle Daten neu synchronisieren** auslösen.

### 3. Grundlagen der Navigation {: data-toc-key="wear-nav" }

Wischen Sie auf der Uhr horizontal, um zwischen **Hauptpegelmesser**, **Sitzungsverlauf**, **Belastungsübersicht** `[Plus+]` und **Einstellungen** zu wechseln. Wischen Sie auf dem Pegelmesser nach oben, um den **Infobildschirm** anzuzeigen (schnelle Status-Chips, Kalibrierungsversatz und intelligente Schalter).

### 4. Den Hauptpegelmesser auf Wear OS verwenden {: data-toc-key="wear-meter" }

- **Steuerung mit Formübergängen:** Tippen Sie auf **Start**, **Pause / Fortsetzen** oder **Stopp** mit ausdrucksstarken, sich wandelnden Schaltflächen und einer animierten Anzeige für den pausierten Timer.
- **Immersiver Modus:** Tippen Sie während der Aufnahme in die Mitte des Displays, um Steuerelemente auszublenden und die Live-Dezibelanzeige sowie die Min-/Avg-/Max-Werte zu vergrößern.

### 5. Belastungsanalysen, Kacheln, Komplikationen & Wear OS 7+ Glance-Widgets {: data-toc-key="wear-history" }

- **Belastung & Verlauf am Handgelenk:** Durchsuchen Sie gespeicherte Sitzungen (mit Wiedergabe auf der Uhr, Umbenennen, Favorisieren, Löschen und manueller Synchronisierung), prüfen Sie vollständige **Detailansichten zur akustischen Gesundheit** (Schlafqualität, Akustische Ermüdung, Gewohnheitsmuster, 90-Tage-Trends) und verwalten Sie den **Papierkorb am Handgelenk** sowie **Löschen nach Zeitraum** direkt auf der Uhr.
- **Wear OS 7+ Glance-Widgets:** Heften Sie unter Wear OS 7+ moderne Material-3-Glance-Widgets für **Aktuelle dB**, **Letzte 24 Std.** und **Wöchentliches Lärmbudget** an.
- **Kacheln & Live-Komplikationen:** Fügen Sie die Kacheln **Aktuelle dB** (mit sofortigem **Schnellcheck**), **Letzte 24 Std.** und **Lärmbudget** sowie die Zifferblatt-Komplikationen **dB-Pegel** und **Lärmbudget** hinzu.
- **Trageerkennung & Notfall-Mikrofonübernahme:** Nutzt den reaktionsschnellen Sensor zur Trageerkennung der Uhr, um beim Ablegen der Uhr automatisch in den **Standby-Modus** zu wechseln, und kann die kontinuierliche Überwachung nahtlos übernehmen, wenn das Mikrofon des Telefons durch einen Anruf blockiert ist.

### 6. Pixel Pulse+ & Einstellungen auf Wear OS {: data-toc-key="wear-settings" }

Ihr einmaliger Kauf von **Pixel Pulse+** auf dem Telefon schaltet Wear OS ohne Zusatzkosten über ein kryptografisch signiertes Offline-JWT frei. Öffnen Sie **Einstellungen > Benutzererfahrung** auf der Uhr, um die **3D-Lizenzkarte** zu drehen, manuell eine Plus-Synchronisierung anzustoßen oder ein lokales 30-Tage-Backup der Plus-Einstellungen direkt am Handgelenk wiederherzustellen.

## Pixel Pulse+: Akustische Gesundheit, Überwachung & Warnungen {: data-toc-key="plus-features" }

Der Tab **Belastung** macht Pixel Pulse auf Telefon und Wear OS zu einem vorausschauenden Coach für Hörgesundheit nach **WHO**- und **ITU-T H.870**-Standards.

### 1. Engine für akustische Gesundheit & Belastungsanalyse {: data-toc-key="exposure-analysis" }

Alle Durchschnittswerte verwenden echte **logarithmische akustische Mittelwerte** und **zeitgewichtete Durchschnittswerte (TWA)**, gewichtet nach Ihrem Überwachungsintervall, und setzen eine tägliche Datenkonfidenz von mindestens **70 %** voraus, bevor Erholungs- oder Ermüdungswarnungen ausgegeben werden, damit pausierte Zeiträume niemals Fehlalarme auslösen.

- **Wöchentliches Lärmbudget (WHO & ITU-T H.870):** Verfolgt Ihre kumulative wöchentliche Schalldosis anhand der sicheren Hörnorm **ITU-T H.870** (80 dB für 40 Stunden/Woche) mit einem 48-Stunden-Analysator zur Dosiserschöpfung und einem 4-Wochen-Verlaufsdiagramm für das Budget.
- **Interaktive Detailansichten (90-Tage-Verlauf):** Tippen Sie auf eine beliebige Übersichtskarte, um vollständige, per Berührung abfahrbare Diagramme mit haptischem Feedback zu öffnen:
    - **Tages-, Wochen- & Monatsanalyse:** Stündliche 24-Stunden-Zeitleiste, 7-Tage-Durchschnitte, **Wochenspitzen** und 4-Wochen-Fortschritt.
    - **Schlafqualität:** Bewertet den Lärm im Schlafzimmer anhand des **30-dB-WHO-Zielwerts** und erfasst Durchschnittspegel, Spitzenwerte sowie plötzliche **Lärmunterbrechungen**.
    - **Gehörregeneration (Akustische Ermüdung):** Verfolgt Ihre **"Gehörbatterie"** und ruhige Erholungsstunden in einem 7-Tage-Bézier-Diagramm.
    - **Gewohnheitsmuster:** Visualisiert eine per Berührung wählbare **Tages-Heatmap** (Morgen, Nachmittag, Nacht), den Vergleich zwischen **Werktagen und Wochenende** sowie einen **Konsistenzwert** von 0–100.
    - **Lärmverteilung & 90-Tage-Trendkalender:** Kreisdiagramm zur Zeitverteilung in den einzelnen Lärmzonen sowie ein interaktiver 90-Tage-Kalender.
- **Personalisierte Tagesroutinen:** Konfigurieren Sie Ihre genauen Zeiten für **Schlaffenster**, **Arbeits-/Lernfenster** und **Arbeitstage** (synchronisiert zwischen Telefon und Uhr), um Einblicke zu **Arbeitsplatzstress** und **Lärm vor dem Schlafengehen** freizuschalten.

### 2. Überwachungsmodi, Intervalle & Live-Sitzungen {: data-toc-key="monitoring-modes" }

- **Überwachungsmodi für mehrere Geräte:** Wählen Sie zwischen **Automatisch** (verteilt die Überwachung intelligent zwischen Telefon und Uhr mithilfe der Trageerkennung und einem 5-Minuten-Fallback bei veralteten Daten), **Nur Telefon**, **Nur Uhr** oder **Beide**.
- **Benutzerdefinierte Überwachungsintervalle (5–60 Min.):** Legen Sie fest, wie häufig die Hintergrundüberwachung Ihre Umgebung erfasst (Standard: 15 Minuten), um Präzision und Akkulaufzeit auszubalancieren.
- **Live-Sitzungen:** Überwachen Sie bestimmte Ereignisse (Konzerte, Flüge, Arbeitsschichten) fortlaufend mit wählbaren Aktualisierungsraten (**Echtzeit 1 s**, **Reaktionsschnell 15 s** oder **Ausgeglichen 1 Min.**), dynamisch nach dB eingefärbten Live-Benachrichtigungen (mit Unterstützung für die Samsung **Now Bar**) und einem Zusammenfassungsdiagramm nach der Sitzung.

### 3. Proaktive Lärmwarnungen & automatisch ablaufende intelligente Gesundheitswarnungen {: data-toc-key="noise-alerts" }

- **Proaktive Lärmwarnungen:** Legen Sie ein benutzerdefiniertes **Lärmlimit** (dB) und eine **Warndauer** fest (dynamisch an Ihr Überwachungsintervall angepasst, um unmögliche Konfigurationen zu verhindern). Alle ausgelösten Warnungen werden mit vollständigem Kontext protokolliert.
- **Intelligente Gesundheitswarnungen (routinbasiert):** Hintergrundprozesse (`RoutineInsightWorker`) bewerten Ihre Tagesroutinen und senden kontextbezogene Hinweise mit strengen Abklingzeiten pro Kategorie sowie Direktlinks zum passenden Detaildiagramm.
- **Automatisch ablaufende Benachrichtigungen:** Damit die Benachrichtigungsleiste übersichtlich bleibt, werden Warnungen automatisch ausgeblendet, sobald sie nicht mehr aktuell sind — nach **1 Stunde** bei Warnungen zur Umgebungsbelastung, **2 Stunden** bei Gefahrenwarnungen, **8 Stunden** bei Erkenntnissen zur Tagesroutine und **16 Stunden** bei Zusammenfassungen langfristiger Trends.

### 4. Erweiterte `[Plus+]`-Steuerungen & lokales 30-Tage-Backup der Plus-Einstellungen {: data-toc-key="advanced-settings" }

- **Frequenzbewertung (`dBC` / `dBZ`):** Wechseln Sie von der kostenlosen Bewertung **dBA** (menschliches Gehör) zu **dBC** (niederfrequenter bzw. basslastiger Lärm) oder **dBZ** (flacher, ungewichteter Frequenzgang).
- **Einstellbare Aktualisierungsrate:** Schalten Sie die Pegelmesser-Aktualisierungsraten **Langsam** und **Schnell** zusätzlich zu **Normal** frei.
- **Umgebungshaptik & benutzerdefinierte Intensität:** Spüren Sie die Schallintensität in Echtzeit über kontinuierliche Vibration und passen Sie die haptische Stärke (**Leicht**, **Mittel**, **Stark**) an.
- **Umfassende Anpassung:** Schalten Sie den **Pegelmesser-Werkzeugleisten-Editor**, **über 9 Farbthemen**, **Reines Schwarz AMOLED** und die **Dynamic Wave**-Visualisierung frei.
- **Lokales 30-Tage-Backup der Einstellungen:** Falls der Plus-Zugriff einmal unterbrochen wird (etwa nach einer Rückerstattung oder Zahlungsänderung), speichert Pixel Pulse automatisch ein **rein lokales Backup** Ihrer Plus-Einstellungen auf dem Gerät. Sobald Sie bei installierter App wieder Zugriff auf Plus erhalten, haben Sie **30 Tage** Zeit, diese Einstellungen über das Einstellungsbanner oder den Wiederherstellungsdialog (auf Telefon und Wear OS) wiederherzustellen oder zu verwerfen.

## Manuelle & automatisierte Backups (`.ppbk` V1 vs. V2) {: data-toc-key="manual-backup" }

Pixel Pulse enthält ein auf Datenschutz ausgelegtes, verschlüsseltes Backup-System im Format **`.ppbk` (Pixel Pulse Backup)**, damit Sie Ihren Verlauf archivieren oder nahtlos auf ein neues Gerät umziehen können.

### 1. Was befindet sich in einer `.ppbk`-Datei? {: data-toc-key="ppbk-format" }

Im Gegensatz zu Reintext- oder CSV-Exporten bewahrt ein `.ppbk`-Archiv Ihre vollständige akustische Aufzeichnung:

- **Aufgezeichnete Sitzungen:** Alle gespeicherten Sitzungen, Zeitstempel, Statistiken, Favoriten und Wellenformen.
- **Belastungs- & Warnverlauf:** Langfristige Protokolle der Hintergrundbelastung und Datensätze ausgelöster Warnungen.
- **Metadaten:** Quellgerät (Telefon oder Uhr), Schemaversion und Integritäts-Header.

### 2. Backup-Version 1 (Legacy) vs. Version 2 (Aktuell) & Migration {: data-toc-key="backup-v1-v2" }

Pixel Pulse hat seine `.ppbk`-Engine weiterentwickelt, um mehrjährige Verläufe zuverlässig und ohne Speichergrenzen zu unterstützen:

- **Backup-Format V1 (Legacy — v1.18.0 bis v1.22.3):** Verschlüsselt mit **AES-256-GCM** und lud Daten für kleinere Sitzungsverläufe in den Arbeitsspeicher.
- **Backup-Format V2 (Aktuell — v1.22.4+):** Neu aufgebaut auf einer **Streaming-JSON**-Architektur, geschützt durch **native C++ AES-256-CBC-Verschlüsselung** (`c++_static`). V2 läuft in speichersicheren Hintergrundprozessen mit Live-Fortschritt in der oberen Leiste und geschätzter Restdauer, enthält den Verlauf der Belastungswarnungen, verarbeitet jahrelange Daten ohne Speicherüberlaufabstürze und erstellt eine detaillierte Abschlussübersicht (Datumsbereich, Dateigröße, Dauer, übersprungene Duplikate und ignorierte beschädigte Elemente).
- **Automatische Migration & Abwärtskompatibilität:** Sie müssen alte Backups **nicht** manuell konvertieren. Wenn Sie bei der Wiederherstellung (oder bei der Ersteinrichtung) eine ältere **V1-`.ppbk`-Datei** auswählen, erkennt Pixel Pulse automatisch deren Header, entschlüsselt sie und migriert alle Sitzungen sowie Belastungseinträge sauber in das aktuelle Datenbankschema — einschließlich automatischer Duplikaterkennung anhand eindeutiger Zeitstempel und Markierungen für weiches Löschen. Alle neuen manuellen und geplanten Backups werden stets im modernen **V2**-Format geschrieben.

### 3. Intelligente Wiederherstellung (nicht-destruktive Zusammenführung) {: data-toc-key="smart-restore" }

Das Wiederherstellen einer `.ppbk`-Datei **überschreibt oder löscht niemals** vorhandene Daten auf Ihrem Gerät:

- **Duplikaterkennung:** Prüft eindeutige Zeitstempel über Sitzungen und Belastungseinträge hinweg, sodass bereits vorhandene Datensätze sicher übersprungen werden.
- **Zusammenführung über mehrere Geräte:** Führt Backups mehrerer Telefone oder Uhren sicher in einer einzigen, einheitlichen Zeitleiste zusammen, ohne Duplikate zu erzeugen.

### 4. Sicherheit, Verschlüsselung & automatisierte Zeitpläne {: data-toc-key="backup-security" }

- **Native C++-Verschlüsselung:** `.ppbk`-Dateien lassen sich in einem Texteditor nicht lesen und enthalten vor der Entschlüsselung Magic-Header sowie Integritätsprüfungen.
- **Automatisierte lokale Backups:** Planen Sie automatische **Tägliche**, **Wöchentliche** oder **Monatliche** Backups unter **Einstellungen > Backup & Synchronisierung**. Automatisierte Backups werden lokal in einem Ordner gespeichert, der mit dem in Android integrierten Google-Backup / Google Drive unter Ihrem eigenen Google-Konto kompatibel ist — niemals auf Servern von **fertwbr**.

### 5. So sichern oder stellen Sie Daten wieder her {: data-toc-key="using-backup" }

- **Manuelles Backup:** Gehen Sie zu **Einstellungen > Backup & Synchronisierung > Jetzt sichern** (läuft im Hintergrund mit Fortschrittsanzeige in der oberen Leiste) und speichern Sie die `.ppbk`-Datei auf Ihrem Gerät, Ihrer SD-Karte oder in Google Drive.
- **Jederzeit wiederherstellen:** Gehen Sie zu **Einstellungen > Backup & Synchronisierung > Wiederherstellen**, tippen Sie in Ihrem Dateimanager oder E-Mail-Programm direkt auf eine `.ppbk`-Datei oder nutzen Sie den integrierten Schritt **Backup wiederherstellen** während der Ersteinrichtung auf einem neuen Telefon.

## Datenschutz & Datenverarbeitung {: data-toc-key="data-privacy" }

Pixel Pulse ist **100 % werbefrei** und so aufgebaut, dass Ihr akustischer Alltag privat bleibt:

### 1. Echtzeitmessung & gespeicherte Sitzungen {: data-toc-key="privacy-sessions" }

- **Keine Audioaufzeichnung:** Rohe Mikrofonpuffer werden in Echtzeit im Arbeitsspeicher in Dezibelwerte umgewandelt und sofort verworfen. **Sprache oder Audio wird niemals aufgezeichnet oder gespeichert.**
- **100 % lokale Datenbank:** Gespeicherte Sitzungen, Belastungsprotokolle, Routinen und Einträge im Papierkorb verbleiben ausschließlich in der privaten Room-Datenbank Ihres Geräts.

### 2. Hintergrundüberwachung & Datenschutz-Dashboard {: data-toc-key="privacy-exposure" }

Wenn aktiviert, erfasst die Hintergrundüberwachung in Ihrem gewählten Intervall (5–60 Min.) einige Sekunden lang Umgebungsgeräusche und speichert ausschließlich einen **Zeitstempel** sowie einen **Dezibelwert**. Sie können die Mikrofonaktivität jederzeit im **Datenschutz-Dashboard** von Android überprüfen.

### 3. Klarstellung zu Wear OS-Synchronisierung & Cloud-Diensten {: data-toc-key="sync-data-privacy" }

- **Akustische Daten (nur von Gerät zu Gerät):** Sitzungen, Belastungsverlauf und Routinen synchronisieren sich ausschließlich über die **Android Wearable Data Layer API** zwischen Uhr und Telefon — sie werden **niemals** auf Server von **fertwbr** hochgeladen.
- **Minimales Backend ausschließlich für Sicherheit & Support:** Pixel Pulse nutzt **Firebase Cloud Functions**, **Anonymous Auth**, **Cloud Firestore** (speichert lediglich ein anonymes Lizenzkennzeichen verknüpft mit einer zufälligen UID), **Play Integrity / App Check** und **Resend** ausschließlich für Kaufüberprüfung, Manipulationsschutz und freiwilliges Nutzerfeedback.

## Experimentelle Funktionen {: data-toc-key="experimental-features" }

Erfahrene Nutzer und Tester können **Experimentelle Funktionen** freischalten, indem sie **Einstellungen > Über & Hilfe** öffnen und **lange auf die App-Version drücken**. Dadurch werden frühzeitige UI-/Funktionsschalter sowie Diagnosewerkzeuge sichtbar, bevor sie in reguläre Releases übergehen. Sie können Experimentelle Funktionen jederzeit deaktivieren, ohne Ihre gespeicherten Daten zu beeinträchtigen.

## Fehlerbehebung & FAQ {: data-toc-key="troubleshooting" }

### Warum erscheint die Meldung „Mikrofon wird von einer anderen App verwendet“? {: data-toc-key="mic-blocked" }

Android erlaubt immer nur einer App gleichzeitig den Zugriff auf das Mikrofon (z. B. bei Telefonaten, WhatsApp-Sprachnachrichten oder Videoaufnahmen):

- **Manuelle Aufnahme:** Pixel Pulse zeigt einen klaren blockierten Zustand an (anstatt einer Nulllinie) und pausiert Ihre Sitzung sicher ohne Datenverlust.
- **Kontinuierliche & Live-Überwachung (Automatische Fortsetzung & Übernahme durch die Uhr):** Pixel Pulse prüft passiv, ob die andere App beendet wurde, testet die Verfügbarkeit mit begrenztem Backoff (15 s, 30 s, 60 s) und **setzt die Messung automatisch fort**, sobald das Mikrofon frei ist. Im Multi-Geräte-Modus **Automatisch** kann Ihre gekoppelte **Wear OS**-Uhr die Blockade sogar abfangen und die Überwachung übernehmen, bis das Mikrofon des Telefons wieder verfügbar ist.

### Die Hintergrundüberwachung stoppt nach einem Neustart oder wird beendet. {: data-toc-key="background-stop" }

- **Akkuoptimierung deaktivieren:** Stellen Sie Pixel Pulse in den Android-Akkueinstellungen auf **Uneingeschränkt** (die App zeigt ein Banner an, wenn die Akkuoptimierung aktiv ist).
- **Neustart & Integritätswächter:** Nach einem Neustart des Geräts oder einem App-Update blendet Pixel Pulse sofort eine Benachrichtigung mit einem Fingertipp zum Fortsetzen der Überwachung ein und führt alle 30 Minuten Integritätsprüfungen durch, um unterbrochene Dienste automatisch wiederherzustellen.

### Meine Messwerte wirken ungenau. {: data-toc-key="readings-inaccurate" }

Richten Sie das Hauptmikrofon Ihres Geräts auf die Schallquelle aus, halten Sie es frei von dicken Hüllen oder Fingern und nutzen Sie die **Mikrofonkalibrierung** (bis zu ±50 dB) anhand eines Referenzmessgeräts. Wenn Sie seit Version **1.25.0** nicht neu kalibriert haben, führen Sie eine schnelle Kalibrierung durch, um die Messung an die Acoustic Engine v2.1 anzupassen.

### App-Überprüfungs- & Sicherheitsfehler (`CLOCK_SKEW` / Inoffizielle Version) {: data-toc-key="verification-errors" }

- **„Falsches Datum & falsche Uhrzeit“ (`CLOCK_SKEW`):** Sichere HTTPS-Zertifikate und die Firebase-Überprüfung erfordern eine genaue Systemzeit. Tippen Sie auf dem Fehlerbildschirm auf **Datum- & Uhrzeiteinstellungen** (oder öffnen Sie unter Android/Wear **Einstellungen > System > Datum & Uhrzeit**), aktivieren Sie **Datum und Uhrzeit automatisch** sowie **Zeitzone automatisch** und öffnen Sie Pixel Pulse erneut.
- **„Inoffizielle Version erkannt“ / Überprüfung fehlgeschlagen:** Stellen Sie sicher, dass Pixel Pulse direkt aus dem offiziellen **Google Play Store** installiert wurde, Google Play-Dienste aktuell sind und automatisches Datum sowie automatische Zeitzone aktiviert sind. Berechtigte Offline-Nutzer werden **niemals** ausgesperrt — verifizierte Pixel Pulse+-Lizenzen bleiben offline über signierte RS256-JWT-Tokens freigeschaltet.

### Pixel Pulse+ & Wear OS Plus-Synchronisierung wiederherstellen {: data-toc-key="restore-plus" }

- **Auf dem Telefon:** Öffnen Sie **Einstellungen > Pixel Pulse+** und tippen Sie auf **Käufe wiederherstellen**, während Sie mit dem für den Kauf verwendeten Google-Konto angemeldet sind. Der Wiederherstellungsdialog zeigt spezifische Diagnosehinweise an, falls ein Netzwerk- oder Überprüfungsfehler auftritt.
- **Auf Wear OS:** Stellen Sie sicher, dass die Uhr per Bluetooth oder WLAN mit dem Telefon verbunden ist, öffnen Sie Pixel Pulse auf dem Telefon, öffnen Sie