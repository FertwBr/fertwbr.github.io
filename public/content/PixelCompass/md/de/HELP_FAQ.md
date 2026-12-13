# Pixel Compass — Hilfe & Häufig gestellte Fragen

Willkommen zum offiziellen Hilfe- und FAQ-Leitfaden für **Pixel Compass**! Egal, ob Sie Pixel Compass auf einem Android-Smartphone, Tablet, Foldable oder einer **Wear OS**-Smartwatch verwenden: Dieser Leitfaden deckt jede Funktion, jedes Sensorwerkzeug, jede Anpassungsoption und jeden Schritt zur Fehlerbehebung ab, damit Sie ein möglichst genaues und zuverlässiges Erlebnis erhalten.

## Erste Schritte {: data-toc-key="getting_started" }

### 1. Welche Berechtigungen benötigt Pixel Compass und warum?

Pixel Compass verwendet den **Genauen Standort** für seine zentralen Umwelt- und Geofunktionen:

- **Geografisch Nord & magnetische Deklination:** Berechnet die lokale magnetische Deklination über Androids `GeomagneticField`, damit Ihr Kompass auf geografisch Nord statt auf magnetisch Nord zeigt.
- **Peilungen für Himmelsobjekte, Qibla & Wegpunkte:** Berechnet Richtungen für Sonne, Mond, Qibla und GPS-Wegpunkte in Echtzeit lokal auf Ihrem Gerät.
- **Wetter, Ortsname & Höhe:** Ruft hyperlokale Wetterbedingungen, Vorhersagen, per Reverse-Geocoding ermittelte Ortsnamen und topografische Höhenreferenzen ab.
- **Hintergrund-Widgets & intelligente Warnungen (optionaler Standort im Hintergrund):** Ermöglicht es Widgets auf dem Startbildschirm, Wear OS-Kacheln/Komplikationen und intelligenten Wetterwarnungen, bei geschlossener App aktuell zu bleiben.

Für **At a Glance-Systemeinblicke** und optionale Hilfsfunktionen kann die App folgende Berechtigungen anfordern:

- **Benachrichtigungen (optional):** Zeigt den Status von Vordergrundsensoren und intelligente Wetterwarnungen an.
- **Benachrichtigungszugriff (optional):** Liest Live-Countdowns laufender **Timer** und bevorstehender **Alarme** (innerhalb von 1 Stunde) aus den nativen Uhr-Apps von Google, Samsung, OnePlus, Oppo, Huawei, Vivo und anderen Herstellern.
- **Kalender (optional):** Blendet Ihren nächsten anstehenden Kalendertermin innerhalb der nächsten 24 Stunden im At a Glance-Widget ein.
- **Bluetooth-Verbindung (optional):** Erkennt verbundene Kopfhörer, Earbuds und Lautsprecher, um Gerätenamen und Akkustände anzuzeigen.
- **Kamera / Taschenlampe (optional):** Erkennt, ob Ihre Taschenlampe angelassen wurde (im At a Glance-Widget), und steuert optionale LED-Impulse im Nivelliermodus **Flip-to-Align**. Pixel Compass nimmt **niemals** Fotos oder Videos auf.

> **Datenschutz zuerst:** Sensorströme, Kalendertermine, Timer, Alarme und Bluetooth-Zustände werden **zu 100 % lokal auf Ihrem Gerät** verarbeitet und niemals hochgeladen oder nachverfolgt. Pixel Compass ist in allen Tarifen **zu 100 % werbefrei**.

### 2. Die Hauptansicht des Kompasses verstehen

- **16-Punkte-Windrose:** Zeigt fein abgestufte Richtungen (wie `NNE`, `SSW`, `WSW`) zusammen mit Ihrer aktuellen Peilung in **Grad (360°)** oder **NATO-Strich (6400)** an, inklusive automatischer **Neigungskompensation**, wenn Sie das Telefon aufrecht halten (Neigung über 45°).
- **Kreisförmige Datenbögen:** Vier anpassbare Eckbögen um das Zifferblatt, die **Höhe**, **Neigung**, **Breitengrad**, **Längengrad**, **Geschwindigkeit** (mittels Sensorfusion aus Beschleunigungsmesser und GPS), **Luftdruck** oder **Uhrzeit** anzeigen oder **Leer** bleiben können.
- **Interaktiver Kompass & langes Drücken:** Tippen Sie auf den Kompass, um das **Kompass-Detailfeld** zu öffnen (Sensorgenauigkeit, Umschalter für geografisch Nord, Kalibrierung), oder **drücken Sie lange auf den Kompass**, um geografisch Nord sofort umzuschalten.
- **Intelligente Statusanzeige & Statusblatt:** Tippen Sie auf die Statusanzeige in der oberen Leiste (z. B. *Kalibrierung erforderlich*, *Geografisch Nord*, *Energiesparmodus*, *Höhenstatus*), um ein interaktives **Statusblatt** mit Erklärungen und Ein-Tipp-Steuerelementen auszuklappen.
- **Dynamische Infokarten & kontextbezogener Pager:** Ein anpassbares Raster unterhalb des Kompasses mit Live-Standort, Wetterwerten, Luftdruck, Uhrzeit und automatisch wechselnden intelligenten Einblicken. Tippen Sie auf eine beliebige Karte, um das zugehörige interaktive Detailfeld zu öffnen.
- **Angepasste schwebende Aktionsleiste (FAB):** Ziehen Sie Ihre bevorzugten Schnellaktionen — Geografisch Nord, Kalibrierung, Designwechsel, Bildschirm anlassen, Mechanische Haptik, Energiesparmodus — unter **Einstellungen > Anpassung** per Drag-and-drop an die gewünschte Position oder blenden Sie die FAB für eine ablenkungsfreie Ansicht vollständig aus.
- **Interaktiver Bearbeitungsmodus:** Öffnen Sie den Bearbeitungsmodus über die obere Leiste, um dynamische Karten per Drag-and-drop anzuordnen, einzelne Elemente (Kompass, Bögen, Karten, Statussymbole) in Echtzeit anzupassen und vor dem Speichern **Rückgängig / Wiederholen / Zurücksetzen** zu nutzen.
- **Foldables, Tablets & angepasste App-Bildschirme:** Unterstützt **Navigationsleiste**, **Tabletop-Modus** und **Buchmodus** auf Foldables sowie den Schalter **Layouts spiegeln** unter **Einstellungen > Benutzererfahrung**. Außerdem können Sie die Tabs **Wetter** oder **Wasserwaage** jederzeit unter **Einstellungen > Benutzererfahrung > App-Bildschirme** ausblenden oder wieder aktivieren.

## Kompass-Tracker, Himmels- & Wegpunktnavigation {: data-toc-key="compass_trackers" }

Pixel Compass projiziert Live-Richtungsanzeigen direkt auf den Rand des Kompasses. Konfigurieren Sie diese im Tab **Tracker** des Kompass-Editors oder unter **Einstellungen > Kompass > Tracker & Anzeigen** (auf Telefon und Wear OS).

- **Sonnen- & Mond-Tracker (Kostenlos):** Projiziert Azimut und Höhe von Sonne und Mond in Echtzeit um das Zifferblatt, mit dynamischen Vektorsymbolen, die die aktuelle **Mondphase** und den Dämmerungszustand widerspiegeln.
- **Qibla-Richtung (Kostenlos):** Berechnet die exakte Großkreispeilung nach Mekka. Sie ist für Nutzer in unterstützten Regionen (basierend auf SIM oder Gebietsschema) **standardmäßig automatisch aktiviert**, und **jede Person überall auf der Welt kann sie jederzeit** direkt im Tab „Tracker“ oder in den Kompass-Einstellungen ein- oder ausschalten — ohne dass ein besonderer Modus erforderlich ist.
- **Windrichtungsanzeige (Plus):** Fügt Ihrer Windrose einen Live-Windpfeil hinzu, der anzeigt, aus welcher Richtung der Wind weht.
- **GPS-Wegpunktnavigation (Plus):** Geben Sie einen beliebigen **Breiten- und Längengrad** als Ziel ein, um auf dem Zifferblatt eine Live-Großkreispeilung zu Ihrem Ziel zu projizieren.
  - **Auf dem Telefon:** Nutzt ein segmentiertes GPS-Eingabefeld mit Unterstützung für **DD** (Dezimalgrad), **DDM** (Grad und Dezimalminuten) und **DMS** (Grad, Minuten, Sekunden) sowie einer Schaltfläche **Intelligente Zwischenablage**, die eingefügte Koordinaten automatisch erkennt.
  - **Auf Wear OS:** Nutzt natives **RemoteInput** (Tastatur oder Spracheingabe) mit sofortiger Formatprüfung.
  - *Hinweis:* Die Wegpunktverfolgung liefert eine geografische Peilung in gerader Linie und berechnet keine Straßenrouten oder Geländehindernisse.
- **Intelligentes Rand-Clustering:** Wenn sich mehrere Tracker-Symbole gegenseitig oder mit den Himmelsrichtungen (`N`, `E`, `S`, `W`) überschneiden, gruppiert und verschiebt Pixel Compass sie automatisch entlang sauberer Abstoßungslinien, damit jedes Symbol lesbar bleibt.
- **Kompass-Layoutpriorität:** Wählen Sie zwischen **Ausgewogen**, **Daten betonen (Bögen)** oder **Kompass betonen**, um Windrose, Bögen und Randsymbole auf Telefon und Wear OS dynamisch zu skalieren.

## Eigener Wetterbildschirm & Layout-Editor {: data-toc-key="weather" }

Version 2.0.0 führt auf **Telefon** und **Wear OS** einen eigenen, anpassbaren Tab **Wetter** ein, der von einer mehrstufigen Umwelt-Engine angetrieben wird.

### 1. Modulare Wetterblöcke (15 Typen)

- **In der kostenlosen Version enthalten:** **Aktuelle Bedingungen** (mit Gefühlter Temperatur und Temperaturbereichsbalken), **Wind** (Geschwindigkeit, Böen, Richtung, Beaufort-Skala, interaktiver Minikompass), **Niederschlag**, **UV-Index** (mit Hinweisen zur sicheren Besonnungsdauer), **Solarenergie / Sonnenintensität**, **Luftfeuchtigkeit** (mit thermischer Komfortanalyse), **Bewölkung**, **Sichtweite**, **Taupunkt**, **Uhrzeit**, **Luftdruck** und **Standort** (Koordinaten, Höhe, Hemisphäre, Jahreszeit).
- **Mit Pixel Compass+ freigeschaltet:**
  - Blöcke für **Stündliche Vorhersage** (nächste 24 Stunden) und **Tägliche Vorhersage** (7–10 Tage Ausblick).
  - **Sonnen- & Mondblock** mit einem interaktiven, hemispährenangepassten **Sonnen- & Mondbahn-Diagramm** (passt Links-nach-Rechts- bzw. Rechts-nach-Links-Verläufe automatisch für Nord- und Südhalbkugel an, inklusive nächtlicher Mondphasenkuppel und Live-Countdown).
  - **Interaktive Vorhersagediagramme** innerhalb von Wetterblöcken und Detailansichten — berühren und ziehen Sie mit haptischem Raster über ein Diagramm, um exakte Stundenwerte einzusehen.
  - **Immersive & erweiterte animierte Hintergründe:** Dynamische Himmel mit volumetrischen Hügeln, jahreszeitlicher Flora, Wolken, Physik für schrägen Regen, Schneeauflage, Nebel, Blitzen, Sternenhimmel, Polarlichtern und saisonalen Easter Eggs (wie einem schmelzenden Schneemann, Booten mit Nachtlaternen, Flugzeugen und Sternschnuppenschauern).
  - **Mattglas-Transparenz & horizontale Aktuell-Layouts:** Echtzeit-Mattglasunschärfe hinter Karten sowie erweiterte horizontale Typografie-Anordnungen.

### 2. Ihr Wetterlayout anpassen

- **Auf dem Telefon (2D-Masonry-Raster-Editor):** Drücken Sie lange auf einen Wetterblock, um den Bearbeitungsmodus zu öffnen. Ziehen Sie Blöcke per Drag-and-drop in die gewünschte Reihenfolge, ziehen Sie den Griff unten rechts, um Blöcke über **5 Größen** (**Klein**, **Breit**, **Hoch**, **Groß**, **Extra groß**) zu skalieren, fügen Sie Blöcke hinzu oder entfernen Sie sie, ändern Sie die **Wettersymbolstile** (**Legacy**, **Lebendig**, **Immersiv**) und wechseln Sie die Kartentransparenz (**Deckend**, **Mattglas**, **Automatisch**). Layouts für die kostenlose Version und Plus werden in getrennten Profilen gespeichert, und Foldables können kompakte bzw. erweiterte Layouts entweder spiegeln oder unabhängig anpassen.
- **Auf Wear OS (Editor auf der Uhr):** Drücken Sie lange auf einen Block oder tippen Sie unten auf dem Wetterbildschirm auf den **Edit EdgeButton**, um Blöcke per Drag-and-drop neu anzuordnen, Messwerte hinzuzufügen oder zu entfernen, Aktionen rückgängig zu machen bzw. zu wiederholen oder das Uhrenlayout direkt am Handgelenk zurückzusetzen.

## Die Wasserwaage verwenden {: data-toc-key="level" }

Die Wasserwaage greift direkt mit Tiefpassfilterung und nativen **AGSL-Flüssigkeitsshader** (Android 13+) auf den dedizierten **Lagesensor (Gravity Sensor)** Ihres Geräts zu und ermöglicht eine ruckelfreie Oberflächenausrichtung mit 60 fps.

### 1. Flachmodus vs. Linearmodus

- **Flachmodus (Zielscheibe):** Legen Sie das Gerät mit dem Display nach oben auf eine Fläche, um in zwei Achsen (Längs- und Querneigung) auszurichten. Die flüssige Blase dehnt sich dynamisch und rastet in einem sich wandelnden Fadenkreuz in der Mitte ein, umgeben von gebogenen Bogenwerten.
- **Linearmodus (Senkrecht/Waagerecht):** Halten Sie das Telefon hochkant oder quer an eine Wand, ein Regal oder einen Bilderrahmen, um entlang einer einzelnen Kante auszurichten. Kippt das Gerät entlang der Z-Achse von der Wand weg, verblasst und schrumpft die Blase, um vor Tiefenungenauigkeit zu warnen.

### 2. Erweiterte Wasserwaagen-Steuerung & Flip-to-Align

- **Flip-to-Align (Sensorisches Nivellieren ohne Sicht — Telefon):** Drehen Sie das Telefon mit dem Display nach unten oder messen Sie außerhalb Ihres Blickfelds. Pixel Compass führt Sie mithilfe von **Stereo-Audio-Signaltönen** (werden bei Annäherung an die Waagerechte schneller und spielen bei Ausrichtung einen Akkord), **Präzisionshaptik** und optionalen **LED-Taschenlampenimpulsen** auf `0,0°`. Wischen Sie, um den schwebenden **Lautstärkeregler** einzublenden und den Ton sofort anzupassen oder stummzuschalten. *(Verzichten Sie auf die Taschenlampenhilfe, wenn Sie empfindlich auf blinkendes Licht reagieren.)*
- **Benutzerdefinierter Nullpunkt (Tara):** Tippen Sie auf einer leicht geneigten Referenzfläche auf **Kalibrieren**, um diesen Winkel als Ihren neuen relativen `0,0°`-Ausgangswert festzulegen.
- **Messwert halten:** Friert den aktuellen Winkel auf dem Bildschirm ein und sperrt vorübergehend die Bildschirmausrichtung, damit Sie Messwerte an engen Stellen ablesen können.
- **Immersiver Vollbildmodus & Bildschirm anlassen:** Blendet Navigationsleisten für eine ablenkungsfreie Fläche aus, die Kameraaussparungen berücksichtigt, und hält das Display bei längeren Arbeiten wach.
- **3D-Tutorials auf Abruf:** Drücken Sie lange auf eine wichtige Bedientaste der Wasserwaage (Halten, Haptik, Bildschirm anlassen, Kippen, Kalibrieren), um ein interaktives 3D-Tutorialblatt anzuzeigen.
- **Wasserwaage auf Wear OS:** Blendet auf der Uhr automatisch zwischen den Modi **Flache Blase** und **Lineare Flüssigkeitswelle** über. **Einfach tippen**, um den Winkel zu halten/einzufrieren, **doppeltippen**, um einen benutzerdefinierten Nullpunkt festzulegen, oder auf das Display tippen, um das Schnellaktions-Overlay zu öffnen.

## Pixel Compass auf Wear OS {: data-toc-key="wearos" }

Die Wear OS-App läuft als **eigenständige Uhren-App** mit den nativen Sensoren Ihrer Smartwatch und synchronisiert Ihren Pixel Compass+-Status nahtlos von Ihrem gekoppelten Telefon.

- **Vollständiges natives Wetter- & Kompass-Erlebnis:** Wischen Sie zwischen den Bildschirmen **Kompass**, **Wasserwaage**, **Wetter** und **Info** — oder blenden Sie nicht genutzte Bildschirme unter **Einstellungen > Benutzererfahrung > App-Bildschirme** aus.
- **Wear OS 7+ Glance-Widgets, Kacheln & Live-Komplikationen:**
  - Unter **Wear OS 7+** ersetzen moderne **Glance-Widgets** für Kompass und Höhe automatisch ältere Kacheln.
  - Auf früheren Wear OS-Versionen fügen Sie die Kacheln **Kompass** und **Höhe** Ihrem Uhrenkarussell hinzu, um sofortige Momentaufnahmen zu erhalten.
  - Fügen Sie Ihrem Zifferblatt die Komplikationen **Live-Kompass** und **Live-Höhe** hinzu, inklusive der Option **Einheiten ausblenden** für minimalistische Zifferblätter und automatischer Pause ohne Stromverbrauch, wenn sich das Display ausschaltet oder in den Umgebungsmodus wechselt.
- **Designs, Stile & Steuerungen am Handgelenk:** Wählen Sie aus **über 9 Farbthemen** (einschließlich **Reines Schwarz AMOLED** und kostenloser **Nachtsicht / Rotlicht**), Kompassformen (**Standard**, **Modern**, **Sonnig**, **Cookie**), **Roter Nordzeiger**, **Kompassumkehrung (180°)** für Träger am rechten Handgelenk, anpassbaren **4 Eckbögen** und dem **Zeitanzeigemodus**.
- **Intelligenter Akku- & Sensorlebenszyklus:** Sensoren schalten sich automatisch ab, wenn Sie von Kompass oder Wasserwaage wegwischen, und unter **Energieeinstellungen** können Sie auf der Uhr dauerhaft Energiesparmodus aktivieren, den Batteriesparmodus des Systems übersteuern oder **Reines Schwarz AMOLED erzwingen**.
- **Pixel Compass+ am Handgelenk:** Aktive Plus-, Lifetime- oder Legacy-Lizenzen synchronisieren sich über Google Play Services (Wearable Data Layer) mithilfe eines offline überprüfbaren kryptografischen JWT automatisch vom Telefon — und schalten Vorhersagediagramme auf der Uhr, erweiterte Wetterblöcke, intelligente Wetterwarnungen, Wind- und Wegpunkt-Tracker auf dem Zifferblatt sowie eine 3D-drehbare Lizenzkarte unter **Einstellungen > Benutzererfahrung** frei.

## Pixel Compass+ & Widgets {: data-toc-key="plus" }

### 1. Was ist Pixel Compass+ und warum ist die App zu 100 % werbefrei?

**Pixel Compass ist in jeder Edition zu 100 % werbefrei, einschließlich der kostenlosen Version.** Ein Upgrade auf **Pixel Compass+** schaltet erweiterte Anpassungen, vollständige Wettervorhersagen, Widgets auf dem Startbildschirm und Premium-Werkzeuge für Wear OS frei — und deckt zugleich direkt die laufenden Kosten für Wetter- und Höhen-APIs von Drittanbietern, damit die Basis-App kostenlos und werbefrei bleiben kann.

### 2. Tarife & Lizenzen (Plus, Lifetime & Legacy)

- **Plus-Abo:** Flexibles Monatsabo, verwaltet über Google Play. Jederzeit in den Einstellungen Ihres Google Play-Kontos kündbar.
- **Lifetime-Kauf:** Einmaliger Kauf, der den Funktionsumfang von Pixel Compass+ ohne wiederkehrende Zahlungen freischaltet.
- **Legacy-Lizenz:** Frühe Unterstützer, die das einmalige Upgrade **vor Version 1.7.2** erworben haben, behalten automatisch lebenslangen Zugriff auf den Funktionsumfang von Pixel Compass+.
- *Hinweis:* Derzeit umfassen Plus-Abos, Lifetime- und Legacy-Lizenzen denselben Kernumfang an Plus-Funktionen (zukünftige separate Zusatzpakete oder Stufen können unabhängig davon eingeführt werden).

### 3. Lokales Einstellungs-Backup (30-Tage-Wiederherstellungsfenster)

Wenn Ihr Pixel Compass+-Abo ausläuft, speichert die App automatisch ein **lokales Backup** Ihrer Plus-Anpassungen (angepasste Wetterraster, Kartentransparenz, Stile und Einstellungen) direkt auf Ihrem Gerät.

- Das Backup wird **strikt lokal auf Ihrem Gerät** gespeichert (niemals in Cloud-Server hochgeladen).
- Wenn Sie Plus bei installierter App erneut aktivieren, haben Sie **30 Tage** Zeit, Ihre gespeicherten Einstellungen über das Einstellungsbanner oder unter **Einstellungen > Benutzererfahrung** wiederherzustellen oder zu verwerfen.
- Durch Deinstallieren der App oder Löschen der App-Daten wird dieses lokale Backup dauerhaft gelöscht.

### 4. Startbildschirm-Widgets & At a Glance-Systemzentrale (Telefon)

1. **Widget hinzufügen:** Drücken Sie lange auf den Startbildschirm, wählen Sie **Widgets** und tippen Sie auf **Pixel Compass** oder **At a Glance**.
2. **Klassische & Uhren-Widgets:** Konfigurieren Sie **Kompass** (rotierendes Zifferblatt oder festes Nord-oben), **Höhe**, **Standort**, **Wetter** oder die akkuschonende native **Uhren-Widget-Suite** (analoge und digitale Zifferblätter) in den Formen **Klassisch**, **Modern**, **Cookie**, **Pille** und **Bogen** sowie herunterladbare Cloud-Vorschau-Hintergrundbilder.
3. **At a Glance-Systemzentrale:** Zeigt Live-Wetter und intelligente Einblicke neben optionalen lokalen Systemintegrationen an — **Kalendertermine**, **Live-Timer** (herstellerübergreifende Unterstützung), **anstehende Alarme**, **Akkustand von Bluetooth-Zubehör**, **Taschenlampenwarnung** und optionale experimentelle **Akkueinblicke** — inklusive automatischer Erkennung des **Hintergrundbild-Luminanzkontrasts**, damit Text auf jedem Hintergrund scharf bleibt.
4. **Empfehlungen für zuverlässige Aktualisierungen:** Stellen Sie Pixel Compass in den Android-Akkueinstellungen auf **Uneingeschränkt**, gewähren Sie für Hintergrund-Widget-Aktualisierungen die Standortberechtigung **Immer zulassen** und aktivieren Sie die optionalen Berechtigungen für alle Systemintegrationen, die Sie einschalten.

## Intelligente Einblicke & Wetterwarnungen {: data-toc-key="smart_alerts" }

### 1. Insight Engine 7.0 (Dynamische Karten, Wetterbildschirm & Widgets)

Anstatt nur Rohwerte anzuzeigen, gleicht die **Insight Engine 7.0** aktuelle Bedingungen mit stündlichen und mehrtägigen Vorhersagen ab, um umsetzbare, deduplizierte Hinweise bereitzustellen, die auf Ihre Anzeigefläche zugeschnitten sind:

- **Sicherheit & Warnungen:** Gewitterrisiko, starker Regen oder Schneefall, Aquaplaning-Risiko, dichter Nebel, extreme UV-Strahlung, Blitzeis, Rohrfrost, Windschutzscheibenfrost, schnelle Temperaturstürze (größer oder gleich 8 °C) und plötzliche Winddrehungen.
- **Gesundheit:** Extreme Hitze-Feuchtkugel-Belastung, Erfrierungswarnungen durch Windchill, schnelle Luftdruckabfälle (Migränewarnung), Trinkhinweise, Warnungen vor Tropennächten oder trockener Luft beim Schlafen sowie Trockenhautschutz.
- **Komfort:** Ofeneffekt, Saunaeffekt, Beißende Kälte, Klammheit, Frische Luft, Risiko für Frizz im Haar, statische Aufladung, Kleidungsempfehlungen und Tipps zum Stoßlüften.
- **Aktivität & Beobachtung:** Günstiger Zeitpunkt zum Autowaschen (prüft die nächsten 3 Tage auf Regen), Wetter für Picknick, Strand, Ski oder Laufen, Wäschetrocknen im Freien, Goldene Stunde, leuchtender Himmel, Sonnenblendung und klare Mondphasennächte.
- **Kategorien filtern:** Legen Sie unter **Einstellungen > Dynamische Karten** (oder **Intelligente Warnungen** auf Wear OS) genau fest, welche Kategorien angezeigt werden.

### 2. Intelligente Wetterwarnungen (Push-Benachrichtigungen — Plus)

Intelligente Wetterwarnungen sind sowohl auf dem **Telefon** als auch auf **Wear OS** verfügbar und überwachen Unwetter, Niederschlagsübergänge (Beginn, Ende, anhaltender Regen oder Schnee), Gesundheitsrisiken und **astronomische Ereignisse** (60 Minuten vor Sonnenaufgang oder Sonnenuntergang).

- **Selbstlöschende Benachrichtigungen:** Zeitkritische Warnungen laufen automatisch ab und verschwinden, sobald das Wetterereignis beginnt, damit Sie nie veraltete Benachrichtigungen sehen.
- **Intelligente Abklingzeiten pro Kategorie:** Verhindert Benachrichtigungsmüdigkeit bei mehrtägigen Unwettern und stellt zugleich sicher, dass kritische Warnungen nicht durch Meldungen niedrigerer Priorität unterdrückt werden.
- **Direktlinks:** Durch Tippen auf eine Wetterbenachrichtigung öffnet sich direkt die zugehörige Wetterkarte oder Detailansicht.

## Höhe & Kalibrierung {: data-toc-key="altitude" }

### 1. Wie wird die Höhe berechnet?

Pixel Compass nutzt eine Höhen-Engine mit mehreren Quellen, die auf Genauigkeit und Hardwarekompatibilität ausgelegt ist:

- **Barometer (primär):** Nutzt den Luftdrucksensor Ihres Geräts mit Berechnungen zum **Luftdruck auf Meereshöhe (P0)**, um Höhenänderungen in Echtzeit flüssig zu verfolgen.
- **Google Elevation API (Basislinie):** Ruft bei geöffneter App im Vordergrund regelmäßig die topografische Geländehöhe ab, um eine genaue Basislinie für das Barometer festzulegen.
- **Hybrider GPS-Fallback (kein Barometer erforderlich):** Hat Ihr Telefon oder Ihre Uhr kein physisches Barometer, verfolgt Pixel Compass die Höhe automatisch über eine mathematische GPS-Offset-Basislinie, die zum Zeitpunkt der Kalibrierung erfasst wird — ohne Abstürze und ohne fehlerhafte Anzeigen.

### 2. Manuelle Kalibrierung, Vertrauensstufen & Selbstheilung

- **Automatisch vs. intelligente Aktualisierung:** Meistens kalibriert sich die Höhe automatisch, wenn Sie größere Strecken zurücklegen. Unter **Einstellungen > Höhe** können Sie eine manuelle Aktualisierung auslösen (die App teilt Ihnen mit, ob Ihre Referenz bereits optimiert ist, um Akku zu sparen).
- **Manuelle Kalibrierung (Meter oder Fuß):** Wenn Sie Ihre genaue Höhe kennen (etwa von einem Wegweiser am Wanderstart oder einer topografischen Karte), geben Sie diese manuell unter **Einstellungen > Höhe** ein, um automatische Prüfungen zu überschreiben.
- **Vertrauensstufen (barometrische Drift):** Da Wetterfronten den Luftdruck im Laufe der Zeit verändern, überwacht Pixel Compass das Alter der Kalibrierung und zeigt eine Vertrauensstufe (**Hoch**, **Mittel** oder **Niedrig**) mit Driftwarnungen an.
- **Höhen-Selbstheilung:** Wenn Sie Ihre Höhe manuell kalibrieren, verankert Pixel Compass diese Koordinaten lokal. Verlassen Sie den Ort und kehren später in einen Umkreis von **50 Metern** um diesen Ankerpunkt zurück, aktualisiert die **Selbstheilung** unbemerkt Ihre Luftdruck-Basislinie, um Drift automatisch zu beseitigen.

### 3. So kalibrieren Sie den Kompass (Magnetometer) & beheben magnetische Störungen

Wenn die Nadel hängt, driftet oder ungenau ist:

1. Entfernen Sie **magnethaltige Handyhüllen, MagSafe-Zubehör oder Magnetarmbänder** und gehen Sie weg von Metalltischen, Autos, Lautsprechern oder Stromkabeln.
2. Tippen Sie auf dem Kompassbildschirm auf **Kalibrieren** und bewegen Sie das Gerät in einer langsamen **Acht (∞)**, während Sie es um alle drei Achsen drehen.
3. **Live-Erkennung magnetischer Störungen:** Pixel Compass misst die rohe Magnetfeldstärke in Mikrotesla (`µT`). Übersteigen Störungen **85 µT**, erscheint ein Live-Warnbanner zu **Magnetischen Störungen** mit Schritt-für-Schritt-Hinweisen.

## Energiemodi, regionale Formate & Zeitanzeige {: data-toc-key="power_units" }

- **Adaptives Energiesystem:** Balanciert Genauigkeit und Akkulaufzeit automatisch in vier Modi — **Normal**, **Energiesparmodus**, **Offline** und **Offline & Energiesparmodus**. Unter **Einstellungen > Energie** können Sie den Energiesparmodus manuell erzwingen, den Batteriesparmodus des Systems übersteuern, Animationen deaktivieren oder **Reines Schwarz AMOLED erzwingen**.
- **Intelligente regionale Formate:** Konfiguriert **Temperatur (°C / °F)**, **Entfernung & Geschwindigkeit (Metrisch / Imperial, km/h, mph, Knoten, Beaufort-Skala)**, **Luftdruck (hPa, inHg, mbar, mmHg, atm)**, **12-/24-Stunden-Uhr**, **Hemisphäre** und **Astronomische Jahreszeit** automatisch anhand Ihrer SIM oder Ihres Gebietsschemas — oder lässt Sie den Hauptschalter deaktivieren, um jede Einheit einzeln zu überschreiben.
- **Zeitanzeigemodus (Telefon & Wear OS):** Unter **Einstellungen > Anzeige & Einheiten** legen Sie fest, ob Wetterdiagramme und Zeitstempel die **Lokale Gerätezeit** oder die **Standortbasierte Zeit** (automatisch in der IANA-Zeitzone des abgefragten Orts formatiert) anzeigen.

## Experimentelle Funktionen {: data-toc-key="experimental_features" }

**Experimentelle Funktionen** sind ein optionaler Opt-in-Modus für Power-User und Tester, die frühzeitig auf kommende Werkzeuge, Prototypen und Diagnosefunktionen zugreifen möchten, bevor diese in den regulären Funktionsumfang übernommen werden.

- **So aktivieren Sie sie:** Öffnen Sie **Einstellungen > Über & Hilfe** und **drücken Sie lange auf die App-Version**, um den versteckten Schalter für Experimentelle Funktionen (sowie den detaillierten Build-`versionCode`, hilfreich bei Fehlerberichten) einzublenden.
- **Was dadurch freigeschaltet wird:**
  - **Funktionen im Frühstadium:** Ermöglicht das Testen von Funktionen in Entwicklung mit dem Badge **Beta / Experimentell**, etwa **Akkueinblicke** im At a Glance-Widget (mit Ladeprognosen, Warnungen bei niedrigem Akkustand und Status des Batteriesparmodus).
  - **Widget-Diagnose:** Schaltet in den Widget-Einstellungen das **Widget-Debug-Panel** frei, mit dem Sie aktive Widget-IDs, Konfigurationen und Synchronisierungszustände prüfen können.
  - **Vorschau-Schalter:** Macht gelegentlich kommende Anpassungs- oder Verhaltensoptionen zugänglich, während diese noch verfeinert werden.
- **Gut zu wissen:** Da sich experimentelle Funktionen noch in aktiver Entwicklung befinden, können sie sich ändern, sich je nach Android-Hersteller unterschiedlich verhalten oder in künftigen Updates entfernt werden. Sie können Experimentelle Funktionen jederzeit deaktivieren, ohne Ihre Kerneinstellungen zu beeinträchtigen.

## Fehlerbehebung & FAQ {: data-toc-key="troubleshooting" }

### App-Überprüfungs- & Sicherheitsfehler

- **„Falsches Datum & falsche Uhrzeit“ (`CLOCK_SKEW`):**
  - Sichere HTTPS-Zertifikate und Firebase-Authentifizierungstoken erfordern eine genaue Systemuhr. Sind Datum oder Uhrzeit auf Smartphone oder Smartwatch nicht synchron, schlagen Wetter-, Höhen- und Kaufüberprüfungen fehl.
  - **Behebung:** Tippen Sie auf dem Fehlerbildschirm auf **Datum- & Uhrzeiteinstellungen** (oder öffnen Sie auf Gerät bzw. Uhr **Einstellungen > System > Datum & Uhrzeit**), aktivieren Sie **Datum und Uhrzeit automatisch** (sowie **Zeitzone automatisch**) und öffnen Sie die App erneut.
- **„Inoffizielle Version erkannt“ / App-Überprüfung fehlgeschlagen (`UNAUTHENTICATED`, `FAILED_PRECONDITION` oder Play Integrity-Fehler):**
  - Pixel Compass verwendet **Google Play Integrity** und **Firebase App Check**, um Backend-Dienste für Wetter, Höhe und Abrechnung vor manipulierten oder raubkopierten APKs zu schützen.
  - **Behebung:** Stellen Sie sicher, dass Pixel Compass direkt über den offiziellen **Google Play** installiert wurde, Google Play-Dienste aktuell sind und Datum sowie Uhrzeit des Geräts automatisch eingestellt sind. Wenn Sie berechtigterweise offline sind, sperrt Pixel Compass Sie **nicht** aus — Offline-Sensoren und bereits überprüfte Plus-Funktionen bleiben ohne Internet nutzbar.

### Pixel Compass+ & Wear OS-Synchronisierung

- **Meine Plus-Funktionen werden auf Wear OS nicht angezeigt (oder die Synchronisierung meldet „Gerät nicht erreichbar“):**
  - Stellen Sie sicher, dass Pixel Compass **sowohl** auf Ihrem Android-Telefon **als auch** auf Ihrer gekoppelten Wear OS-Uhr installiert ist und die Uhr aktiv per Bluetooth oder WLAN verbunden ist.
  - Öffnen Sie Pixel Compass auf dem Telefon, damit Ihre Google Play-Lizenz überprüft und Ihr signiertes Offline-Token aktualisiert wird; öffnen Sie anschließend auf der Uhr **Einstellungen > Benutzererfahrung** und tippen Sie auf **Synchronisieren**.
- **Ich habe die App neu installiert oder den Speicher geleert und meinen Plus-Status verloren:**
  - Öffnen Sie auf dem Telefon **Einstellungen > Benutzererfahrung** und tippen Sie auf **Käufe wiederherstellen**, während Sie mit dem Google-Konto angemeldet sind, mit dem der Kauf getätigt wurde. Nach der Wiederherstellung auf dem Telefon wird der Status automatisch wieder mit Ihrer Uhr synchronisiert.

### Hardwarekompatibilität & Rückerstattungen

- **Warum sagt Google Play, dass mein Gerät inkompatibel ist? (Magnetometer-Voraussetzung ab v1.19+)**
  - Ab Version **1.19.0** setzt Pixel Compass zwingend ein physisches **Magnetometer (Kompasssensor)** voraus, damit Nutzer ohne Kompass-Hardware nicht irrtümlich eine Kompass-App installieren, die nicht funktionieren kann.
  - **Kann ich v1.18.3 weiter nutzen?** Wenn Sie v1.18.3 bereits auf einem Gerät ohne Magnetometer installiert haben, funktionieren Funktionen ohne Kompass (wie Wasserwaage und Wetter) weiter, bis diese Version irgendwann eingestellt wird; neuere Updates erhält sie jedoch nicht.
  - **Rückerstattung für Plus-Nutzer auf inkompatiblen Geräten:** Kontaktieren Sie uns unter **support@fertwbr.com** mit Ihrer Google Play-**Bestellnummer** (z. B. `GPA.xxxx-xxxx-xxxx-xxxxx`), und wir helfen Ihnen gerne bei einer manuellen Rückerstattung, selbst wenn das reguläre Rückerstattungsfenster von Google Play abgelaufen ist.

### Sensoren, Widgets & Wetteranbieter

- **Mein Kompass hängt oder zeigt in die falsche Richtung:**
  - Prüfen Sie, ob **MagSafe-Zubehör, Magnetverschlüsse, Metallhüllen oder Armbänder** vorhanden sind, und führen Sie anschließend fern von Elektronik die Kalibrierung in Form einer Acht durch. Prüfen Sie auf Wear OS, ob **Einstellungen > Kompass > Kompass umkehren (180°)** zu dem von Ihnen verwendeten Handgelenk und der Kronenausrichtung passt.
- **Meine Startbildschirm-Widgets werden nicht mehr aktualisiert:**
  - Stellen Sie Pixel Compass in den Android-Akkueinstellungen auf **Uneingeschränkt**, prüfen Sie, ob die Standortberechtigung für Hintergrundaktualisierungen auf **Immer zulassen** steht, und öffnen Sie in den Widget-Einstellungen das Integritäts-Dashboard **Status & Integrationen**.
- **Wie funktionieren der Fallback zwischen Google Weather und OpenWeatherMap?**
  - Pixel Compass verwendet **Google Weather** als primären Anbieter. Wenn Ihr aktuelles Land oder Ihre Koordinaten von Google Weather nicht unterstützt werden, wechselt die App automatisch zu **OpenWeatherMap One Call 3.0**, damit Vorhersagen aktiv bleiben — der aktive Anbieter wird in der Fußzeile angezeigt.
  - Geringfügige Unterschiede bei verfügbaren Messwerten zwischen Anbietern sind normal; fehlende Felder werden sauber ausgeblendet, statt fehlerhafte Daten anzuzeigen.
- **Ich sehe weiterhin „Standort nicht unterstützt“ (und bin Plus-Abonnent):**
  - Wenn weder Google Weather noch OpenWeatherMap Ihre Koordinaten abdeckt, können Sie den Tab „Wetter“ unter **Einstellungen > Benutzererfahrung > App-Bildschirme** ausblenden oder uns unter **support@fertwbr.com** mit Ihren Koordinaten kontaktieren, damit wir das prüfen können. War Wetter Ihr Hauptgrund für das Abo, melden Sie sich mit Ihrer **Bestellnummer** für Unterstützung bei einer Rückerstattung.

## Support & Feedback {: data-toc-key="support" }

- **Feedback in der App (empfohlen):** Öffnen Sie **Einstellungen > Über & Hilfe > Feedback senden**. Unterstützt automatisches Speichern von Entwürfen, eigene Kategorien (Bug, Absturz, Leistung, Widgets & Wearables, Rückerstattung, Funktionsidee), bis zu **7 MB** an Screenshots/Anhängen sowie optionale betriebliche Diagnoseprotokolle (begrenzt auf 512 KB). Blockiert die App-Überprüfung das Cloud-Formular, erscheint automatisch eine E-Mail-Ersatzschaltfläche.
- **Website-Portal & Feedback:** [https://apps.fertwbr.com](https://apps.fertwbr.com)
- **Support-E-Mail:** [support@fertwbr.com](mailto:support@fertwbr.com)

## Rechtliches & Datenschutz {: data-toc-key="privacy" }

Wir verkaufen Ihre Daten nicht, schalten keine Werbung und verfolgen Ihren Standortverlauf nicht. Sie können unsere vollständigen rechtlichen Dokumente jederzeit einsehen:

- **Datenschutzerklärung:** [https://apps.fertwbr.com/pixelcompass/privacy](https://apps.fertwbr.com/pixelcompass/privacy)
- **Nutzungsbedingungen:** [https://apps.fertwbr.com/pixelcompass/terms](https://apps.fertwbr.com/pixelcompass/terms)

Vielen Dank, dass Sie sich für **Pixel Compass** entschieden haben!