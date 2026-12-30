# TUMM – The Ultimate Magic Mirror

## V8.6.8 – Monitorabhängige Speicherbereinigung

**Datum:** 30.12.2026  
**Status:** Entwicklungsstand installiert; Langzeitprüfung läuft.

- Physischer Monitorzustand als Voraussetzung für automatische JavaScript-Speicherbereinigung (Garbage Collection).
- Erste Bereinigung frühestens fünf Minuten nach Abschaltung; weitere Versuche frühestens nach 30 Minuten. Bei aktivem oder unbekanntem Monitorzustand keine geplante Bereinigung.
- Bestehender Fünf-Minuten-Diagnosezyklus genutzt; keine zusätzlichen Cronjobs.
- Vorher-/Nachher-Messung von DOM-Knoten, Event-Listenern, JavaScript-Heap und Renderer-RAM sowie Dauer und Ergebnis.
- Letzte Bereinigung dauerhaft im Diagnostics Center sichtbar; eigener Datensatz im CSV-Gesamtexport.
- Memory-Watchdog bleibt unabhängig und unverändert aktiv.
- SHA256-Sicherungen und Syntaxprüfungen erfolgreich; Neustart ausgelöst.
- Wirksamkeit der automatischen Bereinigung und Langzeitstabilität noch zu bestätigen.

## V8.6.1–V8.6.7 – Diagnose und Ressourcenoptimierung

**Zeitraum:** 29.–30.12.2026

- V8.6.1: Listener-Profiler zur Analyse wiederholter Ereignisregistrierungen.
- V8.6.2: Growth-Profiler mit DOM-, Listener- und Garbage-Collection-Vergleich.
- V8.6.3: Newsfeed-Ereignissteuerung und Freigabe von Bild-Handlern optimiert.
- V8.6.4: Digitale Uhr aktualisiert vorhandene Textknoten statt wiederholtem DOM-Neuaufbau. Im Kurztest DOM-Erstellungsaufrufe von 832 auf 43 reduziert; kein verbleibender Listener-Anstieg nach GC.
- V8.6.5: Layout-Profiler zur Zuordnung CPU-intensiver Layoutaufrufe.
- V8.6.6: Wetter-Layout-Rückkopplung reduziert. Vergleichsprofil: 6.326 ms auf 0 ms gemessene Wetter-Layoutzeit; Ergebnis gilt für den Kurztest.
- V8.6.7: Geschützte lokale Kamerafehlerdiagnostik aktiviert; keine Rohprotokolle veröffentlicht.
- Zwischenprüfung vor V8.6.8: durchschnittliche Renderer-CPU-Last von 130,5 % auf 51,4 % eines CPU-Kerns gesunken; durchschnittlicher Renderer-RAM ca. 258 MiB im späteren Messzeitraum. Die Messzeiträume sind unterschiedlich; ein dauerhaft stabiler Betrieb ist noch nachzuweisen.

> V8.5 bleibt die zuletzt intern abgenommene Produktivversion. Der aktuelle Entwicklungsstand V8.6.8 wird als öffentliche Dokumentationsvorschau veröffentlicht; Quellcode, Installationspakete und plattformübergreifende Freigabe folgen nach Prüfung.

---


> Öffentliche, datenschutzbereinigte Entwicklungshistorie. V8.5 wurde intern produktiv freigegeben; die Veröffentlichung des Quellcodes und die plattformübergreifende Release-Abnahme stehen noch aus. Individuelle Konfigurationen und lokale Sicherungspfade sind ausgelassen.

[Zurück zur Projektübersicht](README.md)

## V8.5 – Offizielle Produktivfreigabe

**Freigabe:** 28.12.2026

**Status:** Produktiv – freigegeben

### Spotify

- Zentrale automatische Lautsprecherauswahl.
- Direkter Start von Playlists, Lieblingssongs und Musiksuche.
- Automatische Alexa-Aktivierung.
- Beschleunigte Wiedergabe- und Lautsprechersynchronisierung.
- Korrekte Wiedergabeposition bei Titelbeginn und Pause.
- Restlaufzeit in Hauptanzeige und MiniBar.
- Wiedergabestatus unabhängig vom Coverflow.
- Wiedergabekontinuität bei Lautsprecherwechseln berücksichtigt.
- Manuelle Lautsprecherauswahl weiterhin verfügbar.

### Qualitätssicherung

- Funktionsabnahme erfolgreich.
- Regressionstest aller sechs Seiten erfolgreich.
- Layoutstabilität und Seitenwechsel bestätigt.
- Einheitliche Ladebildschirme kontrolliert.
- JavaScript-Syntaxprüfungen erfolgreich.
- Historische Versionsübersicht vereinheitlicht.

### Sicherung

- TUMM-Konfiguration vollständig gesichert.
- TUMM-Projekt vollständig gesichert.
- config.js und custom.css separat gesichert.
- Alle vier Sicherungsobjekte per SHA256 verifiziert.
- Archivintegrität erfolgreich geprüft.
- Letzte vorhandene TUMM-Music-Sicherung geprüft und erhalten.
- TUMM Music war zum Freigabezeitpunkt nicht erreichbar.

V8.5 ersetzt V8.4 als produktiven Versionsstand.

Die nachfolgenden Entwicklungsstände bleiben als historische
Dokumentation erhalten. Abgeschlossene Freigabepunkte wurden
auf den Stand der V8.5-Freigabe aktualisiert. Nicht belegte
historische Einzelprüfungen sind entsprechend gekennzeichnet.

---


## V8.5.9 – Lautsprechersynchronisierung und Gesamtabnahme

**Datum:** 28.12.2026

**Status:** Abgenommen – in TUMM V8.5 produktiv freigegeben

### Spotify

- Aktualisierung nach manuellem Lautsprecherwechsel beschleunigt.
- Wiedergabestatus bei Alexa-Aktivierung frühzeitig synchronisiert.
- Lautsprecheranzeige im Playlist-Bereich synchronisiert.
- Verzögerte Oberflächenaktualisierung nach Lautsprecherwechsel korrigiert.
- Manueller Lautsprecherwechsel erfolgreich nachgetestet.
- Bestehende Wiedergabekontinuität berücksichtigt.

### Gesamtabnahme

- Startseite geprüft.
- Handballseite geprüft.
- Schulseite geprüft.
- Spotify-Seite geprüft.
- PV-Dashboard geprüft.
- Škoda-Fahrzeugseite geprüft.
- Layoutstabilität und Seitenwechsel bestätigt.
- Einheitliche Ladebildschirme kontrolliert.
- JavaScript-Syntaxprüfungen erfolgreich.
- Funktions- und Layoutabnahme durch Betreiber bestätigt.

### Versionsfreigabe

- Produktivversion am 28.12.2026 auf V8.5 umgestellt.
- Alle drei Sicherungsbereiche vollständig gesichert und verifiziert.
- TUMM V8.5 nach erfolgreicher Sicherungsprüfung offiziell freigegeben.

---

## V8.5.8 – Spotify-Wiedergabesteuerung

**Datum:** 28.12.2026
**Status:** Abgenommen – in TUMM V8.5 produktiv freigegeben

### Spotify

- Wiedergabestatus vom Coverflow entkoppelt.
- Wiedergabeposition bei Titelbeginn und Pause korrigiert.
- Ereignisbezogene Aktualisierung des Wiedergabestatus.
- Bestehende Spotify-Abfrageintervalle und Rate-Limits beibehalten.
- Restlaufzeit in Hauptanzeige und MiniBar eingeführt.
- Zentrale Lautsprecherpriorisierung vereinheitlicht.
- Automatische Lautsprecherwahl für Playlists und Lieblingssongs.
- Automatische Lautsprecherwahl für Musiksuche und einzelne Titel.
- Manuelle Lautsprecherauswahl weiterhin berücksichtigt.
- Automatische Alexa-Aktivierung bei nicht erreichbaren Spotify-Geräten.
- Gezielter Inhaltsstart von Wiedergabekontinuität V16.3 getrennt.
- Fehlerbehandlung bei Alexa-Aktivierung erweitert.
- Keine CSS-Änderungen.

### Qualitätssicherung

- JavaScript-Syntaxprüfungen erfolgreich.
- Zwischensicherungen mit SHA256-Prüfsummen erstellt.
- Live-Funktionstest und Regressionstest im Rahmen der V8.5-Abnahme erfolgreich abgeschlossen.
- Layoutstabilität aller sechs Seiten bei der V8.5-Abnahme bestätigt.
- Entwicklungsstand in die Produktivversion V8.5 übernommen.
- Versionsfreigabe am 28.12.2026 nach erfolgreicher Abnahme und Sicherung erfolgt.

---


## Entwicklungshistorie

Aktueller Versionsstand: V8.5

Die Historie ist absteigend chronologisch sortiert.
Nachtraeglich rekonstruierte Eintraege sind gekennzeichnet.
Modulversionen und TUMM-Music-Versionen werden getrennt
von der TUMM-Gesamtversion gefuehrt.

---


## V8.4 - 28.12.2026

### TUMM Diagnostics Center

- Neues zentrales Diagnosecenter im Control Center.
- Gemeinsame Auswertung bestehender und neuer Systemmessdaten.
- Automatische Laufzeitdiagnose im bestehenden Fuenf-Minuten-Zyklus.
- Keine zusaetzlichen Cronjobs oder TCP-Debugging-Ports.
- Manueller Live-Diagnosemodus.
- CPU-Profil ueber 12 Sekunden.
- Heap-Sampling ueber 20 Sekunden.
- Erfassung von JavaScript-Heap, DOM-Knoten und Event-Listenern.
- Modulbezogene Bild-, DOM- und Datenstrukturanalyse.
- Erfassung der vorhandenen Resource-Timing-Daten.
- Automatische Bewertung auffaelliger Speicherentwicklungen.

### Erweiterte Prozessanalyse

- Zuordnung von Electron-Renderer-Prozessen zu Webinhalten.
- Unterscheidung zwischen Hauptfenstern und eingebetteten Frames.
- Verstaendliche deutsche Prozessbezeichnungen.
- Eindeutige Prozessidentifikation anhand PID und Prozessstart.
- RSS-, PSS- und private residenten Speicherwerte.
- Speicherveraenderung seit der vorherigen Messung.
- CPU-Auslastung bezogen auf einen Prozessorkern.
- Erfassung von MediaMTX und TUMM-Kameradienst.
- Korrektur der systemd-Dienstabfrage aus Cronjobs.

### Gemeinsamer Diagnoseexport

- Eine gemeinsame Datei TUMM-Gesamtdiagnose.csv.
- Zusammenfuehrung der noch vorhandenen Performance-Historie,
  Memory-Watchdog-Daten, Health-Ereignisse und Spotify-Protokolle.
- Integration der neuen Runtime-, Modul- und Prozessmessungen.
- Integration manuell erstellter CPU- und Heap-Profile.
- Eindeutige Quellen- und Datensatzkennzeichnung.
- UTF-8-Kodierung und Semikolon-Trennung.
- Systemstart-Kennung und TUMM-Version fuer neue Messungen.
- Export bei Bedarf statt dauerhaft doppelter Datenhaltung.

### Konsolidierung der Systemueberwachung

- Wiederverwendung aktueller Renderer-Messwerte des Memory Watchdogs.
- Direkte Prozessmessung als abgesicherte Rueckfallloesung.
- Ablehnung veralteter Messdaten und falscher Prozessidentitaeten.
- Bestehendes Performance-CSV-Format erhalten.
- Wiederholte regulaere Spotify-Statusmeldungen unterdrueckt.
- Fehler, Statuswechsel und Neustartmeldungen weiterhin dokumentiert.
- Health Monitor unveraendert erhalten.
- Memory-Watchdog-Schutzfunktionen unveraendert erhalten.

### Speicher- und Sicherheitskonzept

- Detaillierte Runtime-Historie fuer 14 Tage.
- Zusammengefasste Runtime-Historie fuer 90 Tage.
- Zielgroesse der neuen Diagnosehistorie: maximal 48 MiB.
- Komprimierte Speicherung detaillierter Messwerte.
- RAM-Schutz vor aufwendigen manuellen Profilen.
- Geschuetzte Control-Center-API.
- Keine vollstaendigen URLs oder URL-Parameter in der neuen
  Webinhaltszuordnung.
- Keine automatische erzwungene JavaScript-Speicherbereinigung.

### Testergebnisse

- Bestehende Performance- und Watchdog-Historie erhalten.
- Konsolidierungstests erfolgreich.
- Erste Runtime-Messungen erfolgreich.
- Gemeinsamer Gesamtexport erfolgreich.
- Erweiterte Prozesszuordnung erfolgreich.
- PSS-Messwerte erfolgreich erfasst.
- CPU- und Heap-Profil bei der Freigabe nachgewiesen.
- Wiederholte Runtime-Messungen bei der Freigabe nachgewiesen.
- Weiterfuehrender Langzeittest erforderlich.

### Vorbereitung V8.5

- Intelligentes Seiten- und Ressourcenmanagement vorgesehen.
- Untersuchung der Suspend-/Resume-Mechanismen.
- Reduzierung unnoetiger Aktualisierungen ausgeblendeter Seiten.
- Trennung zwischen Anzeigefunktionen und Hintergrundueberwachung.
- Erhalt der Skoda-Warnueberwachung und PV-Datenhistorie.
- Spotify-Livebetrieb bei geoeffneter Spotify-Seite.
- Verbesserung anhand vergleichbarer Diagnosemessungen.

---

## V8.3 - 28.12.2026

Status: Freigegeben / Kamera-Langzeittest läuft

### Kamera-Konfigurationsverwaltung

- Neuer Menüpunkt Kamera unter Integrationen im TUMM Control Center.
- Eigenständige Einstellungsseite für MMM-TUMM-Camera.
- Bearbeitbare NAS-Stream-URL.
- Konfigurierbares Bildintervall zwischen 1 und 30 Sekunden.
- Standardintervall: 2 Sekunden.
- Manuelle Verbindungsprüfung integriert.
- Validierung der Stream-Adresse vor Übernahme.
- Unterstützung von RTSP- und RTSPS-Adressen.
- Maximale URL-Länge: 2048 Zeichen.
- Ungültige Adressen und Steuerzeichen werden abgelehnt.
- Automatische Sicherung der vorherigen Kameraeinstellungen.
- Rückfalllogik bei nicht erfolgreicher Übernahme.
- Änderungen des Bildintervalls ohne MagicMirror-Neustart.

### MediaMTX und NAS-Integration

- Unterscheidung zwischen ursprünglicher NAS-Kameraquelle und lokalem Stream.
- NAS-Quelle wird aus der geschützten MediaMTX-Konfiguration gelesen.
- Geschützte lokale MediaMTX-Konfigurationsdatei.
- Dateiberechtigung: 600.
- Interner Stream über die lokale Streaming-Schnittstelle.
- MediaMTX bleibt zentrale Streaming-Schnittstelle.
- Interner Stream im Control Center nur informativ angezeigt.
- Keine Umgehung des bestehenden MediaMTX-Dienstes.
- Dynamische Übernahme von Änderungen der MediaMTX-Konfiguration.
- Prüfung der Konfigurationsübernahme über Control API oder Journal.
- Keine zusätzlichen MediaMTX-Berechtigungen erforderlich.
- Keine automatische Aktivierung des MediaMTX-Control-API-Dienstes.
- Erkennung überschreibender MediaMTX-Umgebungsvariablen.
- Vorhandene NAS-Kameraaufzeichnung bleibt unverändert.

### Schutz der Kamerazugangsdaten

- Benutzername, Passwort und URL-Abfrageparameter werden nicht angezeigt.
- Bestehende Zugangsdaten bei unveränderter NAS-Verbindung erhalten.
- Keine automatische Übertragung hinterlegter Zugangsdaten auf andere Server.
- Geschützte Speicherung der Stream-Konfiguration.
- Automatische atomare Aktualisierung der Konfigurationsdateien.
- Sicherungskopien ebenfalls mit geschützten Dateiberechtigungen.
- Keine dauerhafte Ausgabe von FFmpeg-Fehlermeldungen ins Journal,
  um Kamerazugangsdaten nicht unbeabsichtigt zu protokollieren.
- Keine Zugangsdaten im Changelog.

### MMM-TUMM-Camera V1.1

- Erweiterung des eigenständigen Kameramoduls auf Version 1.1.
- Dynamische Auswahl der H264-Schlüsselbilder.
- Konfigurierbares Zielintervall von 1 bis 30 Sekunden.
- Zeitstempeltoleranz bei Bildauswahl: 0,05 Sekunden.
- Tatsächliche Bildrate bleibt vom Schlüsselbildabstand der Quelle abhängig.
- Keine künstlichen Zwischenbilder.
- Unveränderte JPEG-Auflösung: 352 x 198 Pixel.
- Unveränderter JPEG-Qualitätsparameter: 5.
- Unveränderte Decoder-Threads: 2.
- Unveränderte Encoder-Threads: 1.
- Browser-Abfrageintervall abhängig vom Kamera-Bildintervall.
- Browser-Abfrageintervall: halbes Bildintervall,
  begrenzt auf 500 bis 5000 Millisekunden.
- Zwischenspeicherung der Intervallinformation: 5 Sekunden.
- Dynamischer Grenzwert für veraltete Kamerabilder:
  Maximum aus 10 Sekunden und doppeltem Bildintervall plus 5 Sekunden.
- Automatische Freigabe alter JPEG-Bildreferenzen bleibt erhalten.
- Keine Bildhistorie und keine dauerhafte JPEG-Aufzeichnung.
- Integration in den bestehenden Speicher-Watchdog bleibt erhalten.

### Verbindungsprüfung und Wiederherstellung

- JPEG-Verbindungstest vor Änderung der Kameraquelle.
- Maximale Dauer des Verbindungstests: 20 Sekunden.
- RTSP-Eingangs-Timeout: 5 Sekunden.
- Übernahmeprüfung der MediaMTX-Konfiguration: maximal 15 Sekunden.
- Timeout für den Kameradienst-Neustart: 20 Sekunden.
- Wartezeit auf ein frisches Kamerabild nach Neustart: maximal 25 Sekunden.
- Automatische Wiederherstellung von camera.env und mediamtx.yml bei Fehlern.
- Geschützte Konfigurationssicherungen im TUMM-Backup-Verzeichnis.
- Nutzung der bestehenden zentralen Vorgangssperre.
- Keine zusätzlichen permanenten Dienste oder Cronjobs.

### Control Center und Dashboard

- Einheitliches TUMM-Design der Kamera-Einstellungsseite.
- Anzeige von Kameradienststatus und Dienstspeicher.
- Anzeige der JPEG-Auflösung und des Bildintervalls.
- Anzeige des Alters des letzten Kamerabildes.
- Anzeige ungeplanter Prozessneustarts.
- Anzeige von NAS-Quelle und internem MediaMTX-Stream.
- Control Center und Dashboard auf TUMM V8.3 aktualisiert.

### Qualitätssicherung

- Syntaxprüfungen erfolgreich.
- URL- und Intervallvalidierung erfolgreich.
- JPEG-Verbindungstest erfolgreich.
- Tatsächliche NAS-Adresse und Streampfad bestätigt.
- Vorhandene Zugangsdaten bestätigt, ohne Klartextschlüssel auszugeben.
- Sicherheitstest gegen automatische Weitergabe von Zugangsdaten an
  andere Server erfolgreich.
- Bestehende Kameraquelle bei Installation unverändert erhalten.
- MediaMTX-Prozess-ID bei Installation unverändert.
- Kameradienst-Prozess-ID bei der NAS-Konfigurationskorrektur unverändert.
- Wiederherstellungspunkte und SHA256-Sicherungsprüfung erfolgreich.
- Anwenderabnahme erfolgreich.
- Wechsel auf eine tatsächlich andere NAS-Quelle und erzwungene
  Fehlerwiederherstellung im Produktivbetrieb noch nicht getestet.
- Kamera-Langzeitstabilität weiterhin unter Beobachtung.

---

## V8.2 - 28.12.2026

Status: Freigegeben

### Spotify-Konfigurationsverwaltung

- Auswahl des Standardlautsprechers im TUMM Control Center integriert.
- Neues Auswahlfeld innerhalb der Spotify-Einstellungen.
- Gemeinsame Anzeige verfügbarer Alexa- und Spotify-Lautsprecher.
- Manuelle Aktualisierung der Lautsprecherliste integriert.
- Doppelte Lautsprechernamen werden zusammengeführt.
- Alphabetische Sortierung der Lautsprecher.
- Gesperrte Spotify-Geräte werden ausgeschlossen.
- Aktueller Standardlautsprecher bleibt auch bei Nichterreichbarkeit auswählbar.
- Dauerhafte Speicherung in der MagicMirror-Konfiguration.
- Bestehende automatische Konfigurationssicherung bleibt erhalten.

### Standardlautsprecher und Wiedergabesteuerung

- Fest hinterlegte Standardlautsprecher durch konfigurierbare Einstellung ersetzt.
- Neuer Konfigurationsparameter: tummPreferredSpeaker.
- Bisherigen individuellen Standardlautsprecher durch eine konfigurierbare Auswahl ersetzt.
- Dynamische Kennzeichnung des Standardlautsprechers durch Favoritenstern.
- Manuelle Lautsprecherauswahl besitzt weiterhin Vorrang.
- Tatsächlich aktiver Wiedergabelautsprecher wird weiterhin berücksichtigt.
- Konfigurierter Standardlautsprecher dient als Rückfalloption.
- Laufende Musikwiedergabe wird beim Speichern nicht automatisch verschoben.
- Bestehende Play- und Pause-Rückmeldungen bleiben unverändert.
- Keine Änderung der Spotify-OAuth-Verbindung.

### Technische Parameter

- Wiederverwendung vorhandener Alexa- und Spotify-Gerätelisten.
- Zwischenspeicherung ausschließlich der Lautsprechernamen.
- Keine zusätzliche dauerhafte Geräteabfrage.
- Manuelle Aktualisierung über vorhandene Spotify- und Alexa-Schnittstellen.
- Maximale Wartezeit je Aktualisierungsvorgang: 15 Sekunden.
- Maximale Länge eines Lautsprechernamens: 200 Zeichen.
- Steuerzeichen und unbekannte Lautsprechernamen werden abgelehnt.
- Gleichzeitige Aktualisierungen werden zusammengeführt.
- Spotify-Kontowechsel wird bei der Geräteliste berücksichtigt.
- Bestehende API-Limits und laufende Alexa-Steuerung werden berücksichtigt.
- Letzte bekannte Geräteliste bleibt bei Abruffehlern erhalten.
- Keine zusätzlichen Cronjobs oder Systemdienste.
- Bestehende Spotify-Abfrageintervalle bleiben unverändert.

### Control Center

- Erweiterung der vorhandenen Spotify-Einstellungen.
- Wiederverwendung der bestehenden Konfigurationsverwaltung.
- Bestehende Authentifizierung und Sicherheitsmechanismen bleiben erhalten.
- Dashboard-Versionsanzeige auf V8.2 aktualisiert.
- Control Center auf V8.2 aktualisiert.

### Qualitätssicherung

- Installation und Funktion durch Anwender bestätigt.
- Wiederherstellungspunkt und Sicherungsprüfung im Installationsablauf vorgesehen.
- Bestehendes Kameramodul MMM-TUMM-Camera V1.0 unverändert.
- Langzeittest der Kameraimplementierung läuft weiter.
- Electron-Speichervergleich nach installiertem Spotify-Update neu zu bewerten.
- Kein weiterer manueller Neustart für die Versionsfreigabe.

---

## V8.1 - 28.12.2026

Status: Freigegeben / Langzeittest läuft

### Eigenständiges Kameramodul

- Entwicklung von MMM-TUMM-Camera V1.0.
- Ablösung der bisherigen WebRTC-Kameraanzeige.
- Bestehendes MMM-RTSPStream-Modul bleibt als Rückfalloption installiert.
- MediaMTX bleibt unverändert.
- Keine Änderung an der NAS-Kameraaufzeichnung.
- Kamerafunktion unabhängig vom Bildschirmstatus erhalten.

### Ressourcenoptimierung

- Analyse des bisherigen H264-Streams mit 2560 x 1440 Pixeln und 20 FPS.
- Prüfung der Intel-VAAPI-Hardwarebeschleunigung.
- Hardwareseitige Skalierung aufgrund von Treiberbeschränkungen verworfen.
- Hardware-Hybridverfahren aufgrund fehlender Frame-Download-Unterstützung verworfen.
- Erfolgreiche Implementierung der H264-Schlüsselbilddekodierung.
- Ausschließlich Schlüsselbilder werden verarbeitet.
- Keine vollständige Videodekodierung aller 20 Bilder pro Sekunde.
- JPEG-Ausgabe mit 352 x 198 Pixeln.
- JPEG-Qualitätsparameter: 5.
- FFmpeg-Decoder-Threads: 2.
- FFmpeg-Encoder-Threads: 1.
- Kamerabildaktualisierung abhängig vom Schlüsselbildabstand.
- Im Test ungefähr alle zwei Sekunden ein neues Bild.

### Bildspeicherung und Speicherbereinigung

- Speicherung ausschließlich des aktuellen JPEG-Bildes.
- Keine Bildhistorie und keine dauerhafte JPEG-Aufzeichnung.
- Speicherung im RAM-Dateisystem tmpfs.
- Speicherpfad im benutzerspezifischen RAM-Dateisystem.
- Atomare Aktualisierung der Bilddatei.
- Browser-Cache deaktiviert.
- Prüfung auf neue Kamerabilder im Intervall von 1000 ms.
- Minimales konfigurierbares Abfrageintervall: 500 ms.
- Unveränderte Kamerabilder werden nicht erneut übertragen.
- Keine parallelen Bildabfragen.
- Maximale Dauer einer Bildabfrage: 4000 ms.
- Maximale akzeptierte JPEG-Dateigröße: 256 KiB.
- Automatische Freigabe alter Blob-URLs.
- Aussetzen der Bildabfrage bei ausgeblendetem Kameramodul.
- Integration in die bestehende Speicherbereinigung des Watchdogs.
- Keine zusätzlichen Cronjobs.

### Kameradienst und Wiederverbindung

- Neuer systemd-Benutzerdienst tumm-camera.service.
- Automatischer Start des Kameradienstes.
- Automatischer Prozessneustart bei Beendigung.
- Neustartwartezeit: 5 Sekunden.
- RTSP-Eingangs-Timeout: 5 Sekunden.
- Prozessbeendigungsfrist: 10 Sekunden.
- Letztes Kamerabild bei Verbindungsunterbrechung erhalten.
- Anzeige einer Verbindungswarnung bei veraltetem Bild.
- Grenzwert für veraltete Kamerabilder: 10 Sekunden.
- Bestehende MediaMTX-Prozessverwaltung bleibt unverändert.

### Dashboard und Corporate Design

- Integration in die vorhandene Eingangstür-Kachel.
- Vorhandene Position unterhalb der Wetterkachel erhalten.
- Einheitliches TUMM-Kacheldesign wiederhergestellt.
- Ursprüngliche Kamerabildgröße und Zentrierung übernommen.
- Anpassung von custom.css, theme-v2.css und layout-v29.css.
- Integration in die bestehende Seitensteuerung.
- Keine externen Playerfenster.

### Qualitätssicherung und Messwerte

- Syntaxprüfungen erfolgreich.
- Wiederherstellungspunkte erstellt.
- SHA256-Sicherungsprüfung erfolgreich.
- JPEG-Schlüsselbildtest erfolgreich.
- CPU-Bedarf im Schlüsselbildtest: 12,22 Prozent eines CPU-Kerns.
- Maximaler Prozess-RSS im Schlüsselbildtest: 76,69 MiB.
- Kameradienst im produktiven Kurzzeittest: ca. 42,1 MiB.
- JPEG-Datei im RAM-Dateisystem: 11 KiB.
- Belegter Speicherplatz für die Bilddatei: 12 KiB.
- Anzahl dauerhaft vorgehaltener Kamerabilder: 1.
- Kameradienst-Neustarts zum Prüfzeitpunkt: 0.
- Watchdog erkennt das neue Kameramodul erfolgreich.
- MediaMTX-PID vor und nach der Umstellung unverändert.

### Langzeittest

- Testbeginn: während des dokumentierten Testzeitraums.
- Electron-Renderer unmittelbar vor der Umstellung: 619,53 MiB.
- Electron-Renderer nach Umstellung und Neustart: 230,02 MiB.
- Verfügbarer Arbeitsspeicher zu Testbeginn: 1030,60 MiB.
- Renderer-Swap zu Testbeginn: 0 MiB.
- Vergleichswerte aufgrund des Neustarts noch kein Nachweis
  einer dauerhaften Speichereinsparung.
- Langfristige Speicherentwicklung weiterhin unter Beobachtung.
- Erste Zwischenkontrolle: während des dokumentierten Testzeitraums.
- Langzeitstabilität über 24 bis 72 Stunden zu prüfen.
- Kamerafunktion bei ausgeschaltetem Monitor erneut zu bestätigen.
- Keine weiteren manuellen Neustarts während des laufenden Tests.

---

## V8.0 - 28.12.2026

Status: Historischer Versionsstand – inzwischen durch V8.5 abgelöst. Separate Langzeitabnahme von V8.0 hier nicht belegt.

### Auswertung des Langzeittests

- Praktischer Partymodus-Langzeittest ausgewertet.
- Rechnerlaufzeit von über 46 Stunden erreicht.
- 2.250 Watchdog-Messungen ausgewertet.
- Kontinuierlicher Electron-Speicheranstieg festgestellt.
- Arbeitsspeicher zeitweise zu über 93 Prozent belegt.
- Swap-Auslastung zeitweise rund 79 Prozent.
- 13 automatische Speicherbereinigungen dokumentiert.
- Drei Speicherbereinigungen erfolgreich.
- Zehn Speicherbereinigungen unzureichend.
- Drei automatische MagicMirror-Neustarts ausgelöst.
- Blockierte Wiederherstellungsüberwachung festgestellt.
- MediaMTX während des Tests ohne Dienstneustart.
- TUMM Music V3.1 im praktischen Partybetrieb laut Nutzer fehlerfrei.

### V8.0.1 – Speicher-Watchdog

- Fehler NO_UNIQUE_BRIDGE analysiert.
- Verwaiste Unix-Socket-Dateien als Fehlerquelle identifiziert.
- Bridge-Erkennung auf tatsächlich aktive Sockets beschränkt.
- Zugehörigkeit zur aktuellen MagicMirror-Prozessgruppe geprüft.
- Bestehende Prüfung der Socket-Eigentümer und Peer-Identität erhalten.
- Automatische Bereinigung verwaister Socket-Dateien integriert.
- Mindestalter verwaister Socket-Dateien: 120 Sekunden.
- Blockierten Zustand restart_pending abgesichert.
- Erneute Aktivierung der Überwachung nur nach nachgewiesenem Prozesswechsel.
- Kein Rechnerneustart allein wegen einer uneindeutigen Bridge.
- Bestehende Neustartsperren und Eskalationsregeln erhalten.
- Alle 14 bestehenden Testgruppen erfolgreich.
- Zusätzliche Socket- und Recovery-Sicherheitstests bestanden.

### Watchdog-Parameter

- Messintervall: 60 Sekunden.
- Speichergrenzwert für Bereinigung: 500 MiB Renderer-RSS.
- Kritischer Speichergrenzwert: 1.000 MiB Renderer-RSS.
- Alternativer kritischer Zustand:
  weniger als 200 MiB verfügbarer RAM bei einem
  Speicherdruck von mindestens 5 Prozent.
- Zweifache Grenzwertkontrolle.
- Mindestabstand zwischen Speicherbereinigungen: 30 Minuten.
- Kontrollzeit nach Speicherbereinigung: 60 Sekunden.
- Bereinigung erfolgreich bei weniger als 500 MiB RSS
  oder mindestens 100 MiB Speicherfreigabe,
  sofern kein kritischer Speicherzustand vorliegt.
- Wiederherstellungsfrist nach MagicMirror-Neustart: 120 Sekunden.
- Maximal zwei automatische MagicMirror-Neustarts pro Stunde.
- Automatischer Rechnerneustart nur bei bestätigtem
  Wiederherstellungsfehler gemäß Eskalationslogik.
- Sperrfrist zwischen automatischen Rechnerneustarts: 24 Stunden.
- Keine zusätzlichen Cronjobs.

### V8.0.2 – Kamerastream und WebRTC

- Originalrepository shbatm/MMM-RTSPStream abgeglichen.
- Lokaler Ausgangsstand: MMM-RTSPStream V4.3.1.
- GitHub-Referenz: Commit 0d1ff8e vom 04.12.2026.
- Eigene WebRTC-Anpassungen systematisch untersucht.
- Manuelle Jitterbuffer-Vorgabe von 50 Millisekunden entfernt.
- Automatische Chromium-Puffersteuerung wiederhergestellt.
- Zentralisierte Wiederverbindungslogik erhalten.
- Verbindungsaufbauzeit weiterhin auf 15 Sekunden begrenzt.
- Bereinigung alter Event-Listener, Timer und Videotracks erhalten.
- Löschung alter WHEP-Sitzungen erhalten.
- Fünf Sekunden Ressourcenfreigabe bei Watchdog-Kamerabereinigung erhalten.
- Bestehende Erste-Bild-Überwachung erhalten.
- MediaMTX-Konfiguration und Kameraauflösung unverändert.

### Kamera-Zwischenbilanz vom 28.12.2026

- Testbeginn: während des dokumentierten Testzeitraums.
- Zwischenbilanz: während des dokumentierten Testzeitraums.
- 35 Watchdog-Messungen ausgewertet.
- Renderer-RSS zu Testbeginn: 301,67 MiB.
- Renderer-RSS am Ende: 390,86 MiB.
- Maximaler Renderer-RSS: 392,98 MiB.
- Verfügbarer Systemarbeitsspeicher: 1.019 MiB.
- Kein Renderer-Swap.
- Kein gemessener Speicherdruck.
- Keine automatischen Watchdog-Eingriffe.
- Keine RTP-Entschlüsselungsfehler im ausgewerteten Zeitraum.
- 22 H.264-Decoderfehler weiterhin festgestellt.
- Langfristige Wirksamkeit noch nicht abschließend nachgewiesen.

### V8.0.3 – Automatische Updateprüfung

- Zeitkonflikt zwischen Updateprüfung und Music-Backup analysiert.
- Zeitpunkt der täglichen Updateprüfung zur Konfliktvermeidung verschoben.
- Music-Backupintervall von 15 Minuten beibehalten.
- Bis zu drei Wiederholungsversuche bei belegter Vorgangssperre.
- Wartezeit zwischen Wiederholungsversuchen: 60 Sekunden.
- Maximal vier Prüfversuche einschließlich Erstversuch.
- Dauerhaft belegte Vorgangssperre als übersprungen protokolliert.
- Andere Programmfehler weiterhin als Fehler behandelt.
- Zentrale Vorgangssperre und Pflichtsicherungen unverändert.
- Keine automatische Updateinstallation.
- Alle drei isolierten Funktionstests erfolgreich.
- Neuer systemd-Timer am 28.12.2026 aktiviert.
- Nächste automatische Updateprüfung geplant.

### Modulstabilität

- Verbindungsprobleme bei Bahn-, Server- und Warnanzeigen untersucht.
- Nach kontrolliertem MagicMirror-Neustart wieder Normalbetrieb.
- Keine weiteren Änderungen an funktionierenden Modulen vorgenommen.
- Zusammenhang mit vorangegangenem Speicherdruck wahrscheinlich,
  jedoch noch nicht abschließend nachgewiesen.
- 39 Modulinstanzen und 31 Modulverzeichnisse geprüft.
- Alle sechs Dashboardseiten erfolgreich geprüft.
- Systemprüfung mit null Fehlern abgeschlossen.

### Weiterer Prüfbedarf

- Erneuter Langzeittest über mindestens 24 Stunden.
- Speicherentwicklung des Electron-Renderers überwachen.
- Anzahl automatischer Speicherbereinigungen und Neustarts prüfen.
- H.264-Decoderfehler weiter beobachten.
- Automatische Updateprüfung am Folgetag kontrollieren.
- Historischer Prüfpunkt V8.0: Separate abschließende Stabilitätsabnahme nicht dokumentiert. Maßgeblich ist die spätere Produktivfreigabe V8.5.

### TUMM Music

- Eigenständige Version V3.1 bleibt unverändert.
- Praktischer Partybetrieb erfolgreich.
- Technische Langzeitmesswerte noch nicht ausgewertet.

---

## V7.9 - 26.12.2026

### V7.9.5 – Partymodus und Bildschirmdimmung

- Automatische Bildschirmdimmung bei aktivem Partymodus deaktiviert.
- Bildschirmhelligkeit bleibt bei 100 Prozent.
- Konfigurierbarer regulärer Nachtmodus bleibt erhalten.
- Individuell konfigurierbare Nachtmodus-Helligkeit.
- Nach Deaktivierung des Partymodus greift wieder der reguläre Nachtmodus.
- Sofortige Aktualisierung bei Änderung des Partymodus.
- Synchronisierung mit dem bestehenden systemweiten Partymodus.
- Berücksichtigung des Partymodus nach einem MagicMirror-Neustart.
- Bestehende Bildschirmzeiten und DPMS-Steuerung bleiben unverändert.
- Keine zusätzlichen Cronjobs, API-Abfragen oder Abfrageintervalle.
- Langzeitprüfung im praktischen Partybetrieb.


Status: Freigegeben

### V7.9.1 - Touch-Administration und Systemmenü

- On-Screen-Menü auf drei zentrale Funktionen reduziert.
- Control Center als erster Menüpunkt integriert.
- Gerätespezifische Bezeichnung durch einen neutralen Begriff ersetzt.
- Menüpunkt Gerät neu starten integriert.
- Menüpunkt MagicMirror neu starten beibehalten.
- Bestätigungsdialoge vor beiden Neustartaktionen entfernt.
- Trennlinien zwischen sämtlichen Menüpunkten integriert.
- Update-Prüfung und Update-Installation aus dem Touch-Menü entfernt.
- Updateverwaltung weiterhin über das Control Center verfügbar.
- MagicMirror-Neustart über zentralen TUMM-Neustartbefehl.
- Verwendung bestehender Neustartberechtigungen ohne zusätzliche Root-Freigaben.

### Integriertes HTTPS-Control-Center

- Control Center direkt vom Mirror aus aufrufbar.
- Separate Electron-Webansicht innerhalb der bestehenden Anwendung.
- Keine Installation eines zusätzlichen Browsers erforderlich.
- Vollbilddarstellung für Touch-Bedienung.
- Touch-Schaltfläche zur Rückkehr zum Mirror.
- Integrierte ein- und ausblendbare Bildschirmtastatur.
- Deutsche Tastaturbelegung mit Zahlen, Sonderzeichen und Großbuchstaben.
- Touchfähiger Anmeldedialog für HTTP Basic Auth.
- Isolierte Electron-Sitzung für das Control Center.
- Node-Integration für entfernte Webinhalte deaktiviert.
- Kontextisolierung und Sandbox aktiviert.
- Navigation auf die vorgesehene HTTPS-Adresse begrenzt.
- Zertifikatsprüfung anhand des lokalen SHA256-Fingerabdrucks.
- Zertifikatsgültigkeit weiterhin geprüft.
- Keine globale Deaktivierung der HTTPS-Sicherheitsprüfung.

### V7.9.2 - Lokale Geräteauthentifizierung

- Passwortloser Aufruf des Control Centers über das lokale Mirror-Menü.
- Zufälliger 256-Bit-Geräteschlüssel.
- Speicherung in geschützter lokaler Datei mit Berechtigung 600.
- Übermittlung ausschließlich an die vorgesehene HTTPS-Adresse.
- Weiterleitung des Geräteschlüssels nur bei lokaler Verbindung.
- Extern übermittelte Geräteschlüssel werden vom HTTPS-Proxy verworfen.
- Zeitkonstanter Schlüsselvergleich im Authentifizierungsbackend.
- Keine dauerhafte Speicherung des Benutzerpassworts.
- Bestehende Benutzeranmeldung als Rückfalloption erhalten.
- Bestehende Host-, Origin- und Netzwerkprüfungen erhalten.
- Bestehende vertrauenswürdige LAN-Ausnahmen unverändert.
- Physischer Zugriff auf den Mirror ermöglicht lokale Administration.

### V7.9.3 - Codebereinigung

- Veraltete Update-Menüeinträge aus config.js entfernt.
- Alte Update-Befehle aus dem OSM-Frontend und Backend entfernt.
- Aktuelle Menüdefinition mit drei Einträgen hinterlegt.
- Nicht mehr benötigte OSM-Aufrufe des Modul-Updaters entfernt.
- Weiterhin benötigte Update-Skripte erhalten.
- Openbox-Administration und Desktop-Updatefunktion erhalten.
- Automatische Modulprüfung unverändert.
- Backup- und Wiederherstellungsfunktionen unverändert.

### V7.9.4 - Menü-Vordergrund

- Geöffnetes Systemmenü vor die Dashboard-Module gehoben.
- Darstellungsebenen der übergeordneten Container angepasst.
- Überlagerung durch Wetter- und andere Dashboard-Module korrigiert.
- Deckenden Menühintergrund integriert.
- Darstellungsebenen bei geschlossenem Menü unverändert.

### Performance und Ressourcen

- Keine zusätzliche Browserinstallation.
- Keine zusätzlichen Cronjobs oder dauerhaft laufenden Dienste.
- Bestehender Electron-Prozess für die Touch-Administration verwendet.
- Control-Center-Webansicht nur bei Bedarf geöffnet.
- Bestehende Spotify-API-Abfrageintervalle unverändert.
- Speicher-Watchdog und Kamera-Speicherbereinigung unverändert.

### Qualitätssicherung

- Syntaxprüfungen erfolgreich.
- Wiederherstellungspunkte für alle Änderungen erstellt.
- 39 Modulinstanzen und 31 Modulverzeichnisse geprüft.
- Alle sechs Dashboard-Seiten geprüft.
- Systemprüfung ohne Fehler.
- Lokale HTTPS-Authentifizierung technisch geprüft.
- Anmeldepflicht ohne Geräteschlüssel technisch geprüft.
- Touch-Menü, Control Center und Neustartfunktionen durch Anwender getestet.
- Externer Netzwerkzugriff mit Geräteschlüssel separat zu verifizieren.
- Ressourcenverbrauch der Touch-Administration im Langzeittest beobachten.
- Langzeittest der Gesamtinstallation läuft weiter.

---

## V7.8 - 26.12.2026

Status: Freigegeben

### V7.8.1 - Spotify-Statusanzeige

- Aktionsmeldungen in die vorhandene Lautsprecheranzeige integriert.
- Separate Statuszeile unterhalb der Wiedergabesteuerung entfernt.
- Meldungen fuer Aktivierung, Wiedergabestart und Fehler zentralisiert.
- Reguläre Lautsprecheranzeige nach Ablauf der Meldung wiederhergestellt.
- Anzeigezeit bei ausstehendem Wiedergabestart: maximal 180 Sekunden.
- Reguläre Ergebnisanzeige: 12 Sekunden.
- Lautstärkeanzeige unverändert.
- Keine zusätzlichen Layoutbereiche erforderlich.

### V7.8.2 - Spotify-Wiedergabesteuerung

- Sofortige visuelle Rückmeldung beim Betätigen von Play und Pause.
- Wartesymbol während der Verarbeitung.
- Symbolwechsel unmittelbar nach erfolgreicher Backend-Bestätigung.
- Zentrale Darstellung des Wiedergabebuttons.
- Schutz gegen wiederholtes Betätigen während laufender Aktionen.
- Fehler- und Timeoutbehandlung erweitert.
- Pause-Bestätigung anhand des Spotify-HTTP-Ergebnisses.
- Zuordnung der Pause-Rückmeldung über eine eindeutige Anfrage-ID.
- Maximale Bestätigungswartezeit für Pause: 20 Sekunden.
- Bestehende DONE_PAUSE-Benachrichtigung erhalten.
- Regulärer Abgleich mit den Spotify-Wiedergabedaten beibehalten.

### V7.8.3 - Lautsprecherübernahme nach Neustart

- Tatsächlich aktiven Spotify-Lautsprecher aus Wiedergabedaten übernehmen.
- Vorhandene Lautsprecheranzeige bei DOM-Neuaufbau erhalten.
- Aktive Lautsprechernamen auch bei unveränderter Geräte-ID aktualisieren.
- Manuelle Lautsprecherauswahl weiterhin möglich.
- Priorität: manuelle Auswahl, aktiver Lautsprecher, Standardlautsprecher.
- Der konfigurierte Standardlautsprecher bleibt favorisiert.
- Favoritenkennzeichnung mit Stern unverändert.
- Bestehendes Autoplay-Verhalten unverändert.

### Performance und Systemstabilität

- Keine zusätzlichen Spotify-API-Abfragen.
- Keine Änderungen der regulären Abfrageintervalle.
- Keine neuen Cronjobs oder Hintergrunddienste.
- Speicher-Watchdog und Kamera-Speicherbereinigung unverändert.
- Bestehende Sicherheits- und Sicherungsmechanismen erhalten.

### Qualitätssicherung

- Syntaxprüfungen erfolgreich.
- Wiederherstellungspunkte für sämtliche Änderungen erstellt.
- MagicMirror-Neustarts erfolgreich.
- Watchdog weiterhin aktiv.
- Abschließende Spotify-Bedienung durch Anwender abgenommen.
- Übernahme des aktiven Lautsprechers nach Neustart bestätigt.
- Langzeittest der Gesamtinstallation läuft weiter.

---

## V7.7 - 26.12.2026

Status: Freigegeben

### Spotify-Playlist-Synchronisierung

- Persönliche Playlist-Bibliothek mit Spotify synchronisiert.
- Entfernte Playlists werden nicht erneut hinzugefügt.
- Automatische Einbindung der früheren Zusatzbibliothek deaktiviert.
- Zusatzbibliothek als historische Datei erhalten.
- Kontoabhängige Playlist-Caches beibehalten.
- Neues Playlist-Cache-Format mit libraryVersion 2.
- Alte gemischte Playlist-Caches werden nicht mehr angezeigt.
- Vollständige Pagination mit 20 Playlists je Abruf.
- Dubletten anhand der Playlist-URI verhindert.
- Cache-Austausch erst nach vollständigem erfolgreichem Abruf.
- Leere Spotify-Bibliotheken werden korrekt berücksichtigt.
- API-Fehlerschutz und bestehende Abrufintervalle beibehalten.

### Backup Center

- Geschützte Pflichtsicherungen sichtbar gekennzeichnet.
- Deaktivierte Löschbuttons für geschützte Sicherungen.
- Dynamischer Löschschutz der jüngsten vollständigen Pflichtsicherung.
- Ältere Pflichtsicherungen können manuell gelöscht werden.
- Alte Sicherungsmanifeste werden bei manueller Löschung
  mit der Dateiendung .released archiviert.
- Verbleibende Pflichtsicherung vor der Löschung
  älterer manifestgebundener Dateien geprüft.
- Gemeinsame zentrale Schutzlogik für Backend und Frontend.
- Automatische Aufbewahrung von zwei Sicherungsgenerationen beibehalten.
- Prozesssperren, Integritätsprüfungen und Speicherreserve erhalten.

### Einzeldatei-Sicherungen

- Jeweils neueste config.js- und custom.css-Sicherung geschützt.
- Einzeldateien der jüngsten vollständigen Pflichtsicherung
  bleiben zusätzlich geschützt.
- Gelbe Kennzeichnung geschützter Einzeldateien.
- Löschbuttons bei geschützten Sicherungen deaktiviert.
- Dynamische Aktualisierung des Schutzstatus nach Backup-Aktionen.
- Herunterladen und Wiederherstellen weiterhin möglich.
- Veralteten Hinweis auf 30 Sicherungen korrigiert.
- Keine neue automatische Einzeldatei-Löschung eingerichtet.

### Qualitätssicherung

- Spotify-Playlist-Korrektur live bestätigt.
- Manuelle Löschung älterer Pflichtbackups erfolgreich getestet.
- Archivierung des älteren Sicherungsmanifests bestätigt.
- Integritätsprüfung der jüngsten Pflichtsicherung bestanden.
- Rund 107 MiB durch Löschung alter Archive freigegeben.
- Einzeldatei-Löschschutz technisch und visuell geprüft.
- Dynamischer Schutzwechsel nach einer neuen Sicherung
  noch abschließend im Livebetrieb zu prüfen.
- Zentraler Neustartbefehl erfolgreich verwendet.
- Speicheroptimierungen aus V7.6 unverändert übernommen.
- Langzeitprüfung der System- und Kamerastabilität läuft weiter.

---

## V7.6 - 26.12.2026

Status: Freigegeben am 26.12.2026 / Langzeittest weiterhin aktiv

### Speicheroptimierung und Kamerastream

- Speicherentwicklung des Electron-Renderers analysiert.
- Kontinuierlichen Speicheranstieg nachgewiesen.
- Automatische Schutzneustarts des Speicher-Watchdogs überprüft.
- WebRTC-Ressourcenbereinigung erweitert.
- Alte Event-Listener vor Verbindungsabbau entfernen.
- Videotracks beenden und Videoelement vollständig zurücksetzen.
- Referenzen auf alte Event-Listener entfernen.
- Timer nach Beendigung zurücksetzen.
- Fünf Sekunden Ressourcenfreigabe vor erneuter Kameraverbindung bei Watchdog-Bereinigung.
- Normale Kamerawiederverbindung ohne zusätzliche Wartezeit.
- MediaMTX-Dienst bleibt unverändert.
- Bestehende Watchdog-Grenzwerte und Sicherheitsmaßnahmen bleiben erhalten.
- Keine zusätzlichen Cronjobs oder dauerhaften Hintergrundabfragen.

### Technische Parameter des Speicher-Watchdogs

#### Speicherueberwachung

- Pruefintervall: 60 Sekunden (Cronjob).
- Renderer-Warnschwelle: 500 MiB RSS.
- Kritische Renderer-Schwelle: 1000 MiB RSS.
- Kritische System-RAM-Reserve: unter 200 MiB
  in Verbindung mit Speicherdruck ab 5.
- Zwei aufeinanderfolgende Grenzwertueberschreitungen erforderlich.
- Messunterbrechung ueber 120 Sekunden setzt Zaehler zurueck.
- Ungueltige Messwerte setzen Grenzwertzaehler zurueck.
- Aktivierung nach gueltiger Bridge- und Prozesspruefung.
- Ueberwachung eines einzelnen Electron-Renderers.
- Erfassung von Renderer-RSS, Renderer-Swap,
  verfuegbarem System-RAM und Speicherdruck.

#### Automatische Speicherbereinigung

- Speicherbereinigung bei erhoehter oder kritischer
  Speichernutzung und aktivem Kamerastream.
- Mindestabstand zwischen Bereinigungsversuchen: 1800 Sekunden.
- Erfolgskontrolle fruehestens nach 60 Sekunden.
- Bereinigung erfolgreich, wenn Renderer-RSS unter
  500 MiB liegt oder mindestens 100 MiB reduziert wurde
  und kein kritischer Speicherzustand mehr vorliegt.
- Keine parallele Kamerabereinigung bei bereits
  laufender WebRTC-Neuverbindung.
- Keine zusaetzlichen Cronjobs.

#### Kamera-Ressourcenfreigabe V7.6

- Alte Video-Event-Listener vor Verbindungsabbau entfernen.
- First-Frame-Timer und Ueberwachungsintervalle beenden.
- WebRTC-Empfangstracks stoppen.
- RTCPeerConnection schliessen.
- Zugehoerige MediaStream-Tracks stoppen.
- Videoelement pausieren.
- srcObject und src des Videoelements zuruecksetzen.
- Videoelement ueber load() neu initialisieren.
- Referenzen auf alte Event-Listener entfernen.
- Alte WHEP-Sitzung serverseitig per DELETE beenden.
- Ressourcenfreigabezeit vor Watchdog-Neuverbindung:
  5 Sekunden (5000 ms).
- Normale Kamerawiederverbindung ohne zusaetzliche Freigabezeit.
- MediaMTX bleibt durchgehend aktiv.
- Bildschirmabschaltung soll Kamerastream nicht unterbrechen.

#### WebRTC-Verbindungsverwaltung

- Maximale Dauer des WHEP-Verbindungsaufbaus: 15 Sekunden.
- Timeout fuer WHEP-Session-DELETE: 5 Sekunden.
- First-Frame-Pruefung: 12 Sekunden nach Verbindungsaufbau.
- JitterBufferTarget: 50 ms, sofern technisch unterstuetzt.
- Eine WebRTC-Verbindung pro WHEP-Sitzung.
- Abbruch paralleler oder ueberholter Verbindungsversuche.
- Automatischer WHEP-Reconnect im Client deaktiviert;
  Wiederverbindung erfolgt ueber Modulsteuerung.
- Verbindungsversuche standardmaessig: maximal 5.
- Reconnect-Startverzoegerung standardmaessig: 2 Sekunden.
- Maximale exponentielle Reconnect-Verzoegerung: 30 Sekunden.
- Erneuter Versuch nach erschoepften Reconnect-Versuchen:
  60 Sekunden, sofern die Begrenzung aktiviert ist.
- Stream-Ueberwachungsintervall: Standard 10 Sekunden.
- Hang-Timeout: Standard 60 Sekunden.
- Stream-Ueberwachung nur bei aktivem whepAutoRefresh.
- Modulkonfiguration kann die Standardwerte ueberschreiben.

#### Neustart-Eskalation

- MagicMirror-Neustart bei wiederholt kritischem
  Speicherzustand nach erfolgloser Bereinigung
  beziehungsweise wenn keine Bereinigung verfuegbar ist.
- Maximale Anzahl an Schutzneustarts:
  2 innerhalb eines rollenden Zeitfensters von 3600 Sekunden.
- Erholungsfrist nach Neustart: 120 Sekunden.
- Erfolgreiche Erholung wird durch den Watchdog geprueft.
- Rechnerneustart als letzte Eskalationsstufe nach
  zwei fehlgeschlagenen Wiederherstellungspruefungen.
- Mindestabstand zwischen Rechnerneustart-Anforderungen:
  86400 Sekunden (24 Stunden).
- Unklare Wiederherstellungspruefungen fuehren nicht direkt
  zur naechsten Eskalationsstufe.
- Bestehender TUMM-Prozess-Watchdog bleibt aktiv.

#### Kommunikation und Sicherheit

- Kommunikation ueber geschuetzten lokalen Unix-Socket.
- Bridge-Statuspruefung vor Speicherbereinigung.
- Pruefung von Benutzer-ID und Prozess-ID des Socket-Partners.
- Bridge-Kommandos: status und refresh.
- Renderer-Antworttimeout: 5 Sekunden.
- Socket-Timeout: 8 Sekunden.
- Maximale gleichzeitige Bridge-Verbindungen: 4.
- Keine parallele Ausfuehrung von Renderer-Kommandos.

#### Protokollierung

- Watchdog-Journal: tumm-memory-watchdog.
- Messwerte in einem lokalen Watchdog-Protokoll.
- Rotiertes Protokoll: controller.log.1
- Watchdog-Zustand: state.json.
- Protokollierung der Bereinigungs- und Neustartergebnisse.
- Getrennte Erfassung von CLEANUP_SENT,
  CLEANUP_OK, CLEANUP_INSUFFICIENT,
  CLEANUP_NOT_CONFIRMED, RESTART_SENT und RECOVERED.

#### Bewertung und offene Pruefungen

- Grenzwerte gegenueber V7.5 unveraendert.
- Neu in V7.6: erweiterte Ressourcenfreigabe und
  fuenf Sekunden Wartezeit vor Kamera-Neuverbindung.
- Wirksamkeit der erweiterten Speicherbereinigung
  muss durch Messwerte im Langzeittest bestaetigt werden.
- Ein konkretes verursachendes Speicherleck ist
  bisher nicht zweifelsfrei einem Modul zugeordnet.

### Qualitätssicherung

- Syntaxprüfung aller drei geänderten Dateien erfolgreich.
- Wiederherstellungspunkt erstellt und SHA256-Prüfung bestanden.
- MagicMirror-Neustart erfolgreich bestätigt.
- MediaMTX-Prozess beim Neustart unverändert.
- Aktiver Kamerastream durch Watchdog erkannt.
- Freigabe auf Wunsch trotz laufender Langzeitprüfung.
- Historischer Prüfpunkt V7.6: Abschließender Kamera-Funktionstest und Speichervergleich waren zum damaligen Zeitpunkt noch offen.
- Kameraübertragung bei ausgeschaltetem Monitor erneut zu prüfen.
- Wirksamkeit der erweiterten Speicherbereinigung noch nachzuweisen.
- Langzeitstabilität weiterhin unter Beobachtung.

---

## V7.5 - 25.12.2026

### Partymodus und Bildschirmsteuerung

- Party-Button auf der Spotify-Seite integriert.
- Einheitliche blaue und grüne Statusdarstellung.
- Partymodus verhindert automatische Bildschirmabschaltung.
- Seitenwechsel und automatische Startseitenrückkehr bleiben erhalten.
- Partymodus bleibt bei MagicMirror-Neustart erhalten.
- Rechnerneustart deaktiviert den Partymodus.
- Reguläre Bildschirmzeiten bleiben unverändert.
- Feiertagsmodus und heutige Feiertagsregelung im Control Center sichtbar.
- Regulärer und effektiver Bildschirmstatus werden getrennt angezeigt.
- Speicherschutz bei unvollständigen API-Antworten.
- Cronjob-Verwaltung ohne doppelte Einträge.
- Geänderte Abschaltzeiten erfolgreich im Livebetrieb geprüft.

### Updateprozess und Systemstabilität

- Zentraler Neustartbefehl tumm-restart integriert.
- Neustart anhand der tatsächlichen Prozesshierarchie.
- Automatische Neustartprüfung mit neuer Server-PID.
- Automatischer Neustart nach erfolgreicher Modulinstallation vorgesehen.
- Zusätzliche Systemvalidierung vor dem Update-Neustart.
- Bestehende Pflichtsicherungen und Speicherreserve erhalten.
- Geprüfte Music-Sicherung weiterhin Bestandteil des Projektbackups.
- Keine zusätzlichen dauerhaften Hintergrundabfragen.

### Prüfstatus

- Partymodus und Bildschirmsteuerung erfolgreich live geprüft.
- Automatische Cron-Abschaltung erfolgreich geprüft.
- Zentraler Neustartbefehl erfolgreich live geprüft.
- Update-Neustart integriert und Syntax geprüft.
- Historischer Prüfpunkt V7.5: Vollständiger Update-Livetest war zum damaligen Zeitpunkt noch offen.
- Langzeitstabilität weiterhin unter Beobachtung.

---

## V7.4 - 25.12.2026

### Layoutstabilitaet und Performance

- Spotify: Stabilisierung der Darstellung aus V7.3 beibehalten.
- Skoda: Fahrleistungsdiagramm ohne zeitversetzten Aufbau.
- Skoda: Fahrzeugbild erst nach abgeschlossenem Zuschnitt anzeigen.
- Skoda: Bildbereich bei fehlendem Fahrzeugbild erhalten.
- Skoda: Zeitabhaengige Statusaktualisierung beibehalten.
- Handball: Skalierung vor sichtbarer Darstellung berechnen.
- Handball: Nachtraegliche Skalierungstimer entfernt.
- PV: Unnoetige Aktualisierungen bei identischen Daten reduziert.
- Schule: Unnoetige Aktualisierung nach Ladefrist reduziert.
- Anker: Zeitangabe ohne vollstaendigen DOM-Neuaufbau.
- Bestehende Fullscreen-Ladeanzeigen beibehalten.
- Bestehende API-Abfrageintervalle beibehalten.
- Neustart ueber TUMM-Watchdog erfolgreich.
- Skoda und Handball visuell abgenommen.

---

## TUMM V7.3 – 25.12.2026
- Stabile Spotify-Modulpositionen.
- Konstante Warteschlangenhoehe.
- Konstante Playlist-Flaeche.
- Reservierter Coverflow-Beschriftungsbereich.
- Platzhalter fuer fehlende Cover.
- Live-Synchronisierung unveraendert.

---

## TUMM V7.2 – 25.12.2026
- Erweiterte Spotify-Playlist-Kompatibilität.
- Bedingter Legacy-API-Abruf.
- Schutz vor unzulässigen Playlist-Abfragen.
- Verbesserte Fehlerbehandlung.
- Sechs automatische Funktionstests.

---

## TUMM V7.1 – 25.12.2026
- Spotify-Live-Synchronisierung.
- Wiedergabeabfrage alle zwei Sekunden.
- Titelbezogene Warteschlangenaktualisierung.
- Schutz vor veralteten Queue-Antworten.
- Dynamische Coverkorrektur und Ladeversuch.
- Reduzierte DOM-Aktualisierungen.
- Einheitliche Versionierung mit einer Nachkommastelle.

---

## TUMM V7.01 – 25.12.2026

## Änderungen seit V5.0.1

- Neues TUMM Control Center.
- Erweiterte Seiten-, Bildschirm-, Kalender- und Modulverwaltung.
- Modulübersicht mit Suche, Filter und Duplizierung.
- TUMM Newsfeed und Nachrichtenverwaltung.
- Backup Center mit Konfigurations-, Projekt- und Einzeldateisicherungen.
- Geprüfte Archivdownloads und Wiederherstellungssimulation.
- Pflichtsicherungen vor Updates.
- Zentrale Prozesssperre, Speicherreserve und Backup-Aufbewahrung.
- Konfliktprüfung und Schutz individuell angepasster Module.
- Škoda-Mehrfahrzeugverwaltung mit FIN-basierter Bilderkennung.
- Individuelle Fahrzeugfarben, Fahrzeughistorien und Touch-Fahrzeugwechsel.
- TUMM Music V3.0 als eigenständiges Teilprojekt.
- Music-Netzwerkverwaltung, HTTPS-Prüfung und automatische Sicherung.
- Touch-Administration und dynamischer VNC-Dienst für den Music-Pi.

## Historische offene Punkte – damaliger Entwicklungsstand

- Live-Abnahme aller Spiegel-Seiten.
- Bewertung der sieben blockierten Modulupdates.
- Langzeitstabilität und Speicherverbrauch.
- Mehrfahrzeug-Livetest bei Verfügbarkeit eines zweiten Fahrzeugs.
- DHCP-IP-Wechsel und mDNS-Prüfung.
- Vollständige Neuinstallation auf leerem Datenträger.
- Bereinigtes Open-Source-Veröffentlichungspaket.

---

### Historischer Versionshinweis

V7.01 ist die damalige Originalbezeichnung.
Sie bleibt aus Gruenden der Nachvollziehbarkeit
unveraendert erhalten.

---

## V7.0 - 25.12.2026

### Control Center und Administration

- Control Center neu gestaltet.
- Seitenplaner erweitert.
- Kalenderverwaltung und Kalenderbereinigung.
- Newsfeed-Verwaltung mit Logo- und Statusanzeige.
- Backup Center und Update Center integriert.
- Update-Recovery vorbereitet.
- Layout-Watchdog erweitert.
- HTTPS- und Zertifikatsverwaltung bearbeitet.
- Einzeldateisicherung und Dateitransfer erweitert.
- Backup-Inhaltsuebersicht integriert.
- Modul-Editor erweitert.

### Dokumentationsstatus

- Historisch rekonstruiert aus Projektverlauf
  und vorhandenen V700-Wiederherstellungspunkten.
- Aenderungen teilweise im spaeteren V7.01
  zusammengefasst dokumentiert.

---

## V6.0 - 25.12.2026

### Bildschirm- und Kalenderverwaltung

- Zentrale Bildschirmzeitsteuerung erweitert.
- Separate Zeiten fuer Werktage und Wochenende.
- Feiertagsabhaengige Bildschirmsteuerung.
- Kalenderverwaltung im Control Center erweitert.
- Acht Kalenderplaetze mit individuellen Intervallen.
- Aktualisierungsintervalle von 10 bis 120 Minuten.
- Kalender-URL- und JSON-Verarbeitung korrigiert.

### Dokumentationsstatus

- Historisch rekonstruiert aus Projektverlauf
  und vorhandenen V600-Wiederherstellungspunkten.
- Kein eigenstaendiger Versionsabschluss nachgewiesen.

---

## V5.0.1 – 25.12.2026

### Fehlerkorrekturen und Optimierungen

- Kamerastream auf dauerhaften MediaMTX-Betrieb umgestellt.
- RTSP-Transport auf TCP umgestellt.
- Kamera von der DPMS-Bildschirmabschaltung entkoppelt.
- Kamerawiederverbindung und First-Frame-Prüfung erweitert.
- Kamerazugriff im lokalen Browser verbessert.
- Überflüssige Spotify-Trennlinie entfernt.
- Skoda-Warnmodul auf lokale Abfragen begrenzt.

### Qualitätssicherung

- JavaScript-Syntaxprüfungen erfolgreich.
- MagicMirror-Anwendung erfolgreich neu gestartet.
- Kameraübertragung bei ausgeschaltetem Monitor bestätigt.
- Wiederverbindung bei ausgeschaltetem Monitor bestätigt.
- Langzeitstabilität und Speicherentwicklung weiterhin offen.
- Vereinzelte RTP-Paketverluste weiterhin beobachtet.

### Wiederherstellungspunkt

Lokaler Wiederherstellungspunkt erstellt (Pfad nicht veröffentlicht).

---

## V5.0 – 23.12.2026

### Verbindlicher Ausgangsstand

- Sechs Dashboard-Seiten
- Wetter, Kalender, Nachrichten und Verkehr
- Handball- und Schulübersicht
- Spotify- und Alexa-Multiroom-Steuerung
- TUMM Music V2.3
- Erweiterte Lautsprechererkennung
- PV- und Energiedashboard
- MySkoda-Fahrzeugseite
- Kennzeichnung veralteter Fensterdaten
- TUMM Control Center
- Einheitliches Dashboard-Design
- Neues TUMM-Logo: Dynamic Reflection
- Zentrale Versionsanzeige im Footer

### Qualitätssicherung

- RAM-Langzeittest läuft
- Spotify-Gruppenwechsel erfolgreich getestet
- Alexa-Ersatzaktivierung: abschließender Praxistest offen

### Wiederherstellungspunkt der Versionsanzeige

Lokaler Wiederherstellungspunkt erstellt (Pfad nicht veröffentlicht).

### Versionsregeln

- PATCH: Fehlerkorrekturen
- MINOR: Funktionserweiterungen
- MAJOR: grundlegende Systemänderungen

---


Historische Versionsaufarbeitung: 28.12.2026

Die ursprüngliche Entwicklungshistorie bleibt unterhalb dieser Versionsabschnitte vollständig erhalten.
Sicherungszeitpunkte sind nicht automatisch Freigabezeitpunkte.

## V4.0 - Historischer Stand

Die konkreten Einzelmaßnahmen und der genaue Freigabezeitpunkt sind derzeit nicht vollständig rekonstruierbar.

Siehe auch die erhaltene ursprüngliche Entwicklungsgeschichte.

## V3.0 - Historischer Stand

Die konkreten Einzelmaßnahmen und der genaue Freigabezeitpunkt sind derzeit nicht vollständig rekonstruierbar.

Siehe auch die erhaltene ursprüngliche Entwicklungsgeschichte.

## V2.0 - Historischer Stand

Die konkreten Einzelmaßnahmen und der genaue Freigabezeitpunkt sind derzeit nicht vollständig rekonstruierbar.

Siehe auch die erhaltene ursprüngliche Entwicklungsgeschichte.

## V1.0 - Historischer Stand

Die konkreten Einzelmaßnahmen und der genaue Freigabezeitpunkt sind derzeit nicht vollständig rekonstruierbar.

Siehe auch die erhaltene ursprüngliche Entwicklungsgeschichte.


## V1.0 bis V4.0 - Installation und Bugfixes

- Erstinstallation und Aufbau des MagicMirror-Systems.
- Installation und Konfiguration der Module.
- Entwicklung der Dashboard-Seiten.
- Einrichtung der Schnittstellen.
- Design- und Funktionsoptimierungen.
- Fehlerkorrekturen und Bugfixes.
- Performance- und Stabilitaetsoptimierungen.
- Vorbereitung der verbindlichen TUMM-Versionierung.

Historisch zusammengefasste Entwicklungsphase.
Eine exakte Zuordnung einzelner Aenderungen zu
V1.0, V2.0, V3.0 und V4.0 ist nicht dokumentiert.

---

## Entwicklungsgeschichte vor V5.0

Zeitraum: November bis Dezember 2026

Dokumentationsstatus:
Nachtraeglich aus Projektgespraechen rekonstruiert.
Keine verbindlich nachgewiesenen Gesamt-Releases
V1.x bis V4.x.
Modulversionen sind keine TUMM-Gesamtversionen.

### November 2026 - Technische Grundlage

- MagicMirror-Grundsystem auf dem Endgerät.
- Modulverwaltung und Updateverwaltung.
- Wetter-, Kalender- und Nachrichtenintegration.
- Handball-Dashboard.
- Aufbau der Touch-Bedienung.
- Erste Stabilitaets- und Performanceoptimierungen.

### Anfang Dezember 2026 - Dashboardentwicklung

- Erweiterung der bestehenden Dashboard-Funktionen.
- Spotify-Wiedergabesteuerung.
- Kalender- und Nachrichtenoptimierungen.
- Weiterentwicklung der Navigation.
- Modulbezogene Fehlerkorrekturen.

### 11.12.2026 - PV-Dashboard

- Eigene Seite fuer Photovoltaik und Energie.
- Anker-Akkustand und Energiehistorie.
- Tages-, Monats- und Jahresdarstellung.
- WLAN-QR-Code.
- Automatische Rueckkehr zur Startseite.
- Einheitliche visuelle Gestaltung.

### 12.12.2026 - Fahrzeugseite und TUMM-Projekt

- Integration der MySkoda-Fahrzeugdaten.
- Fahrzeugstatus und Reichweite.
- Kilometerstand und Fahrzeugwarnungen.
- Vorbereitung fuer Elektrofahrzeuge.
- Definition von TUMM als Open-Source-Projekt.
- Geplante V1.0 mit allen bestehenden Funktionen.
- Dokumentation verwendeter Module und Anpassungen.

### 13.-14.12.2026 - Systemintegration

- Erweiterung der Fahrzeughistorie.
- Dynamische Seitenverwaltung.
- Entwicklung des TUMM Control Centers V1.0.
- Zentrale Konfigurationsverwaltung.
- Verwaltung von API-Zugangsdaten.
- Einheitliche Fullscreen-Ladeanzeigen.
- Weiterentwicklung der Spotify-Steuerung.

### 15.-19.12.2026 - Stabilitaet und Design

- Optimierung der Dashboard-Darstellung.
- Dynamische Wettermodulhoehe.
- Optimierung der Nachrichtenanzeige.
- Verbesserte Darstellung der Verkehrsinformationen.
- CPU- und RAM-Analysen.
- Optimierung der automatischen Seitenwechsel.

### 20.-22.12.2026 - Administration und Musik

- Erweiterung des Control Centers.
- Verwaltung von Handball, PV und Skoda.
- Verwaltung von Spotify und Stundenplan.
- Alexa-Multiroom-Integration.
- Erweiterte Lautsprecherverwaltung.
- Entwicklung des eigenstaendigen TUMM-Music-Projekts.
- Music Assistant und Raspberry-Pi-Integration.
- Vorbereitung zentraler Musiksteuerung.

### 23.12.2026 - Verbindlicher Versionsstand

- TUMM V5.0 als dokumentierter Gesamtstand.
- Zentrale Versionsanzeige.
- Festlegung der Versionsregeln.
- Beginn der verbindlichen Gesamtversionshistorie.

### Historische Einordnung

Die fruehen Entwicklungsphasen werden bewusst
keinen nachtraeglich erfundenen Versionsnummern
zugeordnet.

Die geplante TUMM V1.0 und die Versionen einzelner
Module bleiben von der Gesamtversionshistorie getrennt.

