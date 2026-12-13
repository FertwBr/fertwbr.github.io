# Datenschutzrichtlinie für Pixel Compass

**Zuletzt aktualisiert:** 25. Dezember 2026

Willkommen bei Pixel Compass! Diese Datenschutzrichtlinie erklärt, wie **fertwbr** ("wir", "uns" oder "unser") Informationen behandelt, wenn Sie die Pixel Compass-Anwendung auf Android-Mobilgeräten (Smartphones, Tablets und Foldables) und **Wear OS**-Smartwatches nutzen (zusammenfassend der "Dienst").

Unser Engagement gilt Ihrer Privatsphäre. Pixel Compass ist **zu 100 % werbefrei** und als technisches Hilfsprogramm konzipiert: Wir verarbeiten Sensor- und persönliche Kontextdaten wann immer möglich lokal auf Ihrem Gerät und minimieren die externe Datenübertragung.

Diese Datenschutzrichtlinie spiegelt die Einhaltung der brasilianischen Datenschutz- und digitalen Schutzgesetze wider, einschließlich der **Lei Geral de Proteção de Dados (LGPD)** und der **Lei nº 15.211/2025 ("ECA Digital")**, die zusätzliche Schutzmaßnahmen für Minderjährige in digitalen Umgebungen festlegt.

## 1. Informationen, die wir verarbeiten

Um genaue Navigation, Wettervorhersagen, intelligente Warnungen und Startbildschirm-Widgets bereitzustellen, verarbeitet der Dienst die folgenden Kategorien von Informationen:

### a) Standortdaten (Genau)

**Zweck:** Kernfunktionen stützen sich auf die genauen Koordinaten Ihres Geräts (Breiten- und Längengrad), um:

- Ihre geografischen Koordinaten und den per Reverse-Geocoding ermittelten Ortsnamen anzuzeigen.
- **Geografisch Nord** (magnetische Deklination), **Sonnen-/Mondpositionen**, die **Qibla**-Peilung und **GPS-Wegpunkt**-Peilungen lokal auf Ihrem Gerät zu berechnen.
- Lokale Wetterbedingungen, Vorhersagen und topografische Höhendaten abzurufen.
- Manuelle Höhenkalibrierungen lokal für die **Höhen-Selbstheilung**-Engine zu verankern.
- **Startbildschirm-Widgets**, **Wear OS-Kacheln/Komplikationen** und **intelligente Wetterwarnungen** im Hintergrund zu versorgen (sofern aktiviert).

**Verarbeitung & Weitergabe:**

- **Lokale Verarbeitung:** Magnetische Deklination (`GeomagneticField`), Himmelsbahnen, Qibla, GPS-Wegpunkte und Ankerpunkte der Höhen-Selbstheilung werden vollständig auf Ihrem Gerät berechnet.
- **Externe Wetter- & Höhen-APIs:** Ihre Koordinaten werden über unseren **Firebase Cloud Functions**-Proxy sicher an die **Google Weather API** und die **Google Maps Elevation API** — oder als automatischer Fallback in Regionen, die nicht von Google Weather abgedeckt werden, an **OpenWeatherMap** — übertragen, ausschließlich um Umweltdaten an Ihr Gerät zurückzuliefern.

**Auslöser der Erfassung:**

Auf den Standort wird zugegriffen, während die App im Vordergrund geöffnet ist, oder regelmäßig über Hintergrundprozesse nur dann, wenn Sie aktive Widgets, Wear OS-Kacheln/Komplikationen oder intelligente Wetterwarnungen aktiviert haben. Aufrufe der Elevation API sind strikt auf die Nutzung im Vordergrund beschränkt. **Wir verfolgen, protokollieren oder speichern Ihren Standortverlauf niemals auf externen Servern.**

### b) Sensordaten (Nur lokal)

**Typen:** Magnetometer (Kompass), Beschleunigungsmesser, linearer Beschleunigungsmesser, Lagesensor (Gravity Sensor), Rotationsvektor und Barometer (Luftdruck).

**Zweck:** Erforderlich zur Berechnung von Azimut, Längsneigung, Querneigung, Geschwindigkeit durch Sensorfusion, Wasserwaagen-Neigung, Erkennung magnetischer Störungen und barometrischer Höhe.

**Verarbeitung:** Werden **zu 100 % lokal im Gerätespeicher** verarbeitet. Rohe Sensorströme werden niemals aufgezeichnet, auf externen Servern gespeichert oder an uns übertragen.

### c) Intelligente Einblicke & Systemintegrationen (Nur lokal)

**Zweck:** Um das **At a Glance**-Widget und kontextbezogene Einblicke zu versorgen, kann die App optionalen Zugriff auf Systemfunktionen anfordern:

- **Kalender:** Zeigt Ihren nächsten anstehenden Termin innerhalb der nächsten 24 Stunden an.
- **Benachrichtigungs-Listener:** Liest aktive Countdowns laufender Timer und bevorstehender Alarme aus unterstützten Uhr-Apps.
- **Bluetooth:** Erkennt verbundenes Zubehör (Earbuds, Lautsprecher) und zeigt dessen Akkustand an.
- **Akkuzustand:** Zeigt Ladezeitschätzungen, Warnungen bei niedrigem Akkustand und den Status des Batteriesparmodus an.
- **Kamera (Taschenlampe):** Erkennt, ob Ihre Taschenlampe aktiv ist (für das At a Glance-Widget), und lässt die Kamera-LED im optionalen Wasserwaagenmodus **Flip-to-Align** pulsieren.

**Verarbeitung:** Sämtliche Daten für intelligente Einblicke werden **strikt lokal auf Ihrem Gerät** verarbeitet und unmittelbar nach der Anzeige aus dem Speicher verworfen. Wir speichern, protokollieren oder übertragen Ihre Kalendertermine, Benachrichtigungen oder Bluetooth-Gerätenamen niemals an externe Server. Die Kameraberechtigung wird ausschließlich zum Steuern oder Prüfen der LED-Taschenlampe verwendet — **es werden niemals Fotos oder Videos aufgenommen**.

### d) Backend-Infrastruktur, anonyme Authentifizierung & App-Integrität

**Zweck:** Der Internetzugang wird genutzt, um API-Anfragen sicher zu vermitteln, Käufe zu überprüfen, dynamische Hintergrundbild-Vorschauen für Widgets und Metadaten rechtlicher Richtlinien abzurufen sowie den Dienst vor unbefugten Manipulationen zu schützen.

**Verwendete Technologien:**

- **Firebase Cloud Functions:** Vermittelt Wetter-, Höhen-, Kaufprüfungs- und freiwillige Feedback-Anfragen, damit API-Schlüssel von Drittanbietern geschützt bleiben.
- **Firebase Anonymous Authentication:** Erzeugt pro Installation automatisch eine zufällige, anonyme Benutzer-ID (UID), ohne dass ein Konto, ein Name oder eine E-Mail-Adresse erforderlich ist. Diese anonyme UID dient ausschließlich zur Authentifizierung von Cloud Function-Anfragen und zur Durchsetzung von Ratenbegrenzungen.
- **Google Play Integrity API & Firebase App Check:** Überprüft, ob die Anwendung eine offizielle, unveränderte Installation ist, die in einer vertrauenswürdigen Umgebung läuft.
- **Systemuhrprüfung:** Tritt ein Sicherheits- oder TLS-Zertifikatsfehler auf, prüft die App gegebenenfalls die lokale Android-Systemeinstellung `AUTO_TIME` ausschließlich dazu, eine hilfreiche Fehlermeldung anzuzeigen, falls Datum oder Uhrzeit Ihres Geräts nicht synchron sind.

### e) In-App-Käufe, Berechtigungen & Wear OS-Synchronisierung

**Zweck:** Verwaltet den Zugriff auf **Pixel Compass+** (Monatsabo, Lifetime-Kauf oder Legacy-Lizenz) auf Ihrem Telefon und Ihrer gekoppelten Wear OS-Uhr.

- **Google Play-Abrechnung:** Sämtliche Zahlungsdetails und transaktionalen In-App-Meldungen werden ausschließlich von Google Play verarbeitet. Wir sehen oder speichern Ihre Kreditkarten- oder Bankdaten niemals.
- **Serverseitige Kaufprüfung (Cloud Firestore):** Um Betrug vorzubeugen, werden Kauf-Tokens über Firebase Cloud Functions gegen die Google Play Developer API geprüft. Minimale, nicht-personenbezogene Berechtigungsdatensätze (`isPlus`, Ablauf-/Gültigkeitszeitstempel) werden in **Cloud Firestore** gespeichert und ausschließlich mit Ihrer anonymen Firebase-UID verknüpft.
- **Offline-Token & Wear OS-Synchronisierung:** Nach der Prüfung stellt das Backend ein kryptografisch signiertes (RS256) JSON Web Token (JWT) aus, das lokal in Jetpack DataStore zwischengespeichert wird. Dieses Token ermöglicht den Offline-Zugriff auf Plus und wird über den **Google Play Services Wearable Data Layer** mit Ihrer gekoppelten Wear OS-Uhr synchronisiert (und optional mit Wetter-/Höhenanfragen von Wear OS gesendet, damit Ihre Uhr das API-Routing der Plus-Stufe erhält).

### f) Optionales Feedback, Diagnoseprotokolle & Anhänge

Pixel Compass bietet innerhalb der App und auf unserer Website ein **freiwilliges** Feedback-System für Fehlerberichte, Rückerstattungsanfragen und Funktionsvorschläge.

Beim Einsenden von Feedback können Sie Folgendes angeben:

- Ihre Kontakt-E-Mail-Adresse (wird verwendet, um eine automatische Bestätigung zu senden und auf Ihr Ticket zu antworten)
- Schriftliche Beschreibung und Feedback-Kategorie
- Optionale Screenshots oder Dateianhänge (insgesamt bis zu 7 MB)
- Optionales betriebliches Debug-Protokoll (`app_debug_log.txt`, lokal gespeichert und strikt auf 512 KB begrenzt)
- Optionale nicht-sensible technische Diagnosedaten (Gerätemodell, Android-Version, App-Version und Gebietsschema)

Beispiel für Diagnoseinformationen:

> Device: Google Pixel  
> Android Version: 16 (API 36)  
> App Version: 2.0.0  
> Locale: en_US

Feedback-Einsendungen werden über Firebase Cloud Functions geleitet und mithilfe von **Resend** ausschließlich versendet, um Ihren Bericht an unser Support-Postfach zuzustellen und Ihnen eine automatische Bestätigungs-E-Mail zu senden. Sie können jeden Anhang oder jedes Diagnosedatum vor dem Absenden prüfen oder entfernen.

## 2. Berechtigungen

Einige Berechtigungen sind für den Kernbetrieb erforderlich, während andere völlig optional sind:

- **Genauer Standort:** Erforderlich für geografisch Nord, Himmels-/Qibla-/Wegpunkt-Peilungen, Wetter und Höhe.
- **Standort im Hintergrund (optional):** Wird nur verwendet, wenn Sie Hintergrundaktualisierungen für Startbildschirm-Widgets oder intelligente Wetterwarnungen aktivieren.
- **Internet:** Erforderlich für Wetter, Höhe, Kaufprüfung, App-Integrität und Feedback.
- **Vordergrunddienst:** Hält aktive Kompass-/Wasserwaagen-Sensoren und laufende Hintergrundaktualisierungen zuverlässig aufrecht.
- **Benachrichtigungen (optional):** Zeigt den Status des Vordergrunddienstes und intelligente Wetterwarnungen an.
- **Kalender (optional):** Zeigt anstehende Termine im At a Glance-Widget an.
- **Benachrichtigungszugriff (optional):** Zeigt Live-Countdowns von Timern und Alarmen im At a Glance-Widget an.
- **Bluetooth-Verbindung (optional):** Zeigt den Akkustand verbundenen Zubehörs im At a Glance-Widget an.
- **Kamera (optional):** Wird ausschließlich zum Auslesen oder Umschalten der LED-Taschenlampe verwendet (nimmt niemals Bilder oder Videos auf).

## 3. Drittanbieter-Dienstleister & Offenlegung

Wir verkaufen, vermieten oder handeln Ihre personenbezogenen Daten **nicht** und binden **keine** Werbe-SDKs oder Werbenetzwerke Dritter ein.

Bestimmte technische Daten werden ausschließlich mit den folgenden Infrastruktur-Anbietern geteilt, um den Dienst zu betreiben:

- **Google Cloud & Firebase (Functions, Anonymous Auth, Firestore, App Check):** Sichere Backend-Vermittlung, anonyme Sitzungsauthentifizierung, anonyme Speicherung von Berechtigungen und Missbrauchsprüfung.
- **Google Weather API & Google Maps Elevation API:** Erhalten Koordinaten ausschließlich, um Wetter- und Höhendaten zurückzuliefern.
- **OpenWeatherMap:** Erhält Koordinaten ausschließlich als automatischen Fallback in Regionen, die von Google Weather nicht unterstützt werden.
- **Google Play Services (Billing, Play Integrity, Wearable Data Layer):** Verarbeitet Zahlungen, prüft die App-Integrität und synchronisiert Berechtigungs-Tokens zwischen Telefon und Wear OS.
- **Resend:** Stellt freiwillige Support-/Feedback-E-Mails und automatische Ticket-Antworten zu.
- **Gesetzliche Anforderungen:** Wir können Informationen offenlegen, wenn dies zur Erfüllung geltenden Rechts oder gültiger behördlicher Anfragen erforderlich ist.

## 4. Datensicherheit, Aufbewahrung und Löschung

**Sicherheit:**

Alle Netzwerkkommunikationen verwenden **HTTPS/TLS-Verschlüsselung**, geschützt durch Firebase App Check und Play Integrity. Sensordaten und lokale intelligente Einblicke werden im Arbeitsspeicher verarbeitet und sofort verworfen.

**Lokaler Speicher & Aufbewahrung:**

- **Wetter- & Bild-Caches:** Wetterantworten werden vorübergehend in eigenen lokalen Dateien (`weather_cache`) zwischengespeichert, und entfernte Vorschaubilder sind auf einen lokalen Festplatten-Cache von 8 MB begrenzt, um Speicher- und Netzwerkverbrauch zu minimieren.
- **Einstellungen & Tokens:** Einstellungen (Designs, Einheiten, Layouts, geografisch Nord) und Ihr Offline-Plus-JWT werden lokal über Jetpack DataStore gespeichert.
- **Lokales Backup der Plus-Konfiguration (30-Tage-Fenster):** Wenn ein Plus-Abo ausläuft, speichert Pixel Compass gegebenenfalls ein lokales Backup Ihrer Plus-Einstellungen auf Ihrem Gerät. Bei erneuter Aktivierung von Plus bleibt dieses Backup **30 Tage** lang zur Wiederherstellung verfügbar, bevor es automatisch verfällt. Es wird niemals auf unsere Server hochgeladen und wird dauerhaft gelöscht, wenn Sie die App deinstallieren oder den Speicher löschen.

**Löschung:**

- **Daten auf dem Gerät:** Das Deinstallieren von Pixel Compass oder das Löschen des App-Speichers in den Android-Einstellungen löscht sofort alle lokalen Einstellungen, Caches, Protokolle und Backups und setzt die anonyme Firebase-UID des Geräts zurück.
- **Server-Daten:** Da Pixel Compass keine persönlichen Benutzerkonten verwendet, sind serverseitige Berechtigungskennzeichen in Cloud Firestore ausschließlich an zufällige anonyme UIDs gebunden und können nicht mit Ihrer persönlichen Identität verknüpft werden. Wenn Sie freiwillige Support-E-Mails oder Feedback eingereicht haben und diese Korrespondenz löschen lassen möchten, kontaktieren Sie uns unter **support@fertwbr.com**.
- **Käufe wiederherstellen:** Das Löschen der App-Daten entfernt Ihr lokales Offline-Plus-Token. Um den Zugriff nach einer Neuinstallation wiederherzustellen, tippen Sie in den Einstellungen auf **Käufe wiederherstellen** (und synchronisieren Sie bei Wear OS mit Ihrem Telefon).

## 5. Navigations- & Sicherheitshinweis

Pixel Compass stützt sich auf Sensoren der Verbraucherklasse, wie sie in Mobil- und Wearable-Geräten verbaut sind.

- **Nicht für kritische Navigation geeignet:** Verlassen Sie sich bei der Luftfahrt-, Schifffahrts- oder sicherheitskritischen Landnavigation nicht auf diese Anwendung.
- **Magnetische Störungen:** Halten Sie Ihr Gerät bei Kompassmessungen stets von Magneten, Metallstrukturen sowie magnetischen Hüllen oder Armbändern fern.

## 6. Datenschutz von Kindern

Der Dienst richtet sich nicht an Kinder unter **13** Jahren. Soweit er für jugendliche Nutzer im Alter von **13–17** Jahren zugänglich ist, folgt Pixel Compass in Übereinstimmung mit der **LGPD** und dem **ECA Digital (Lei nº 15.211/2025)** strikt den Grundsätzen der **Datenminimierung und Privacy-by-Design**:

- Enthält **keinerlei Werbung** und verwendet keine Werbekennungen.
- Führt kein Behavioral Profiling oder appübergreifendes Tracking durch.
- Erfasst keine unnötigen personenbezogenen Daten über das hinaus, was für die Kernfunktionen von Sensoren und Wetter technisch erforderlich ist.

Wenn Sie ein Elternteil oder Erziehungsberechtigter sind und annehmen, dass ein Minderjähriger über unsere Supportkanäle freiwillig personenbezogene Daten übermittelt hat, kontaktieren Sie uns bitte unter **support@fertwbr.com**, damit wir diese umgehend löschen können.

## 7. Kein Behavioral Tracking, keine Werbung oder Profilbildung

Pixel Compass ist ein **sensorbasiertes technisches Hilfsprogramm** und beinhaltet Folgendes nicht:

- Profilbildung durch Verhaltensanalyse
- Zielgerichtete Werbung oder Werbenetzwerke
- App- oder dienstübergreifendes Tracking
- Systeme zur Engagement-Manipulation

## 8. Änderungen dieser Datenschutzrichtlinie

Wir können diese Datenschutzrichtlinie von Zeit zu Zeit aktualisieren. Über wesentliche Änderungen informieren wir Sie, indem wir das Datum „Zuletzt aktualisiert“ oben in diesem Dokument aktualisieren und einen Hinweis zur Richtlinienaktualisierung in der App anzeigen.

## 9. Kontaktieren Sie uns

Wenn Sie Fragen oder Datenschutzanfragen zu Pixel Compass haben, kontaktieren Sie uns bitte über:

- **E-Mail:** [support@fertwbr.com](mailto:support@fertwbr.com)
- **Feedback in der App:** **Einstellungen > Über & Hilfe > Feedback senden**
- **Website:** [https://apps.fertwbr.com](https://apps.fertwbr.com)