# Hörspielbox auf Unraid

Stand der Vorlage ist [Hoerspielbox v1.18.0](https://github.com/Timo2488/Hoerspielbox/tree/v1.18.0). Das öffentliche Template ist auf Englisch beschriftet. Die Oberfläche der Hörspielbox ist wahlweise deutsch oder englisch (`UI_LANGUAGE`, ab v1.17.0).

## Einrichtung

- Trage die vom Container aus erreichbare Audiobookshelf-Adresse ein, beispielsweise `http://192.168.1.20:13378`. Im Bridge-Netz bezeichnet `localhost` den Container selbst.
- Verwende einen eigenen Audiobookshelf-Benutzer mit Zugriff nur auf die gewünschten Inhalte. Trage seinen Schlüssel ohne das Präfix `Bearer` ein. Die Bibliotheksauswahl ersetzt keine Berechtigungen.
- Gib als Appdata-Pfad einen eigenen Ordner an. Der Container kann beim Start die Eigentümer im gesamten Datenordner ändern. Niemals den gesamten Share oder die Hörspielbibliothek dort einhängen.
- Beschränke den Zugriff auf das vertrauenswürdige Heimnetz. Die Maskierung des Schlüssels schützt nur vor dem Mitlesen im Formular. Konfigurierte Vorlagen und Sicherungen vertraulich behandeln.

## Unraid-Zuordnungen

| Zuordnung | Host | Container |
|---|---|---|
| Weboberfläche | 3080 | 3080/TCP |
| Schreibbarer Datenordner | /mnt/user/appdata/hoerspielbox/data | /data |

Bei Portkonflikten nur den **Host-Port** ändern. Der interne PORT muss zum Container-Port und zum WebUI-Platzhalter passen. DATA_DIR muss dem Containerpfad entsprechen. Ein Wechsel des Hostpfads allein verschiebt keine Daten. Vor einer Migration den Datenordner sichern, einschließlich favorites.json, covers-v1 und loudness.json.

## Alle 25 Umgebungsvariablen

Die Werte gelten für die Katalogvorlage. Weitere Optionen erscheinen in der erweiterten Ansicht. Die Zahlenbereiche beschreiben die App, das Unraid-Formular prüft sie nicht automatisch.

| Variable | Vorgabe | Bedeutung |
|---|---|---|
| ABS_URL | Pflichtfeld | Basisadresse von Audiobookshelf |
| ABS_API_KEY | Pflichtfeld | Maskierter API-Schlüssel |
| LIBRARY_ID | leer | Optional eine Bibliothek auswählen. Leer zeigt alle zugänglichen Bibliotheken. |
| CHILD_NAME | leer | Optionaler Name für Titel, Überschrift und Gute-Nacht-Gruß |
| UI_LANGUAGE | de | Sprache der Oberfläche und der Docker-Logs, de oder en |
| GROUP_BY | off | off zeigt alle Cover einzeln, series, author oder folder fasst ab zwei Titeln nach Serie, Autor oder Ordner zu einem Stapel zusammen. Ab v1.18.0. |
| ALPHABET | off | Alphabetische Unterteilung mit Buchstabenleiste: tabs für Karteireiter, sections für Abschnitte mit Linie. Ab v1.18.0. |
| STACK_NAMES | false | true zeigt die Namen unter den Stapeln und im geöffneten Stapel. Ab v1.18.0. |
| LOUDNESS | false | true aktiviert die Messung mit FFmpeg und senkt laute Titel ab. Die erste Messung benötigt CPU und Netzwerk. |
| LOUDNESS_TARGET | -23 | Ziel in LUFS, -40 bis -10. Kleinere Werte sind leiser. |
| REFRESH_MINUTES | 5 | Aktualisierung in ganzen Minuten, 1 bis 1440. 0 schaltet sie aus. |
| SLEEP_SCREEN_END | off | off blendet auf Schwarz, keep behält den Sternenhimmel bei. |
| STAR_COUNT | 0 | 1 bis 200 setzt die Anzahl fest. 0 nutzt MIN und MAX. |
| STAR_COUNT_MIN | 30 | Untergrenze von 0 bis 200 |
| STAR_COUNT_MAX | 60 | Obergrenze von 0 bis 200 |
| STAR_BRIGHTNESS | 7 | Helligkeit 1 bis 10. 0 deaktiviert Sterne und Sternschnuppen. |
| STAR_SIZE | 1 | Größenfaktor bis 4. 0 entspricht 1. Dezimalpunkt verwenden. |
| STAR_SHOOTING | true | false deaktiviert Sternschnuppen. |
| STAR_SHOOTING_MIN | 30 | Mindestpause, 5 bis 3600 Sekunden |
| STAR_SHOOTING_MAX | 90 | Höchstpause, 5 bis 3600 Sekunden |
| PUID | 99 | Unraid nobody, im Originalimage 1000 |
| PGID | 100 | Unraid users, im Originalimage 1000 |
| DEBUG | false | true aktiviert Diagnoseausgaben in den Docker-Logs. |
| PORT | 3080 | Interner HTTP-Port. Für übliche Installationen unverändert lassen. |
| DATA_DIR | /data | Interner Datenpfad. Für übliche Installationen unverändert lassen. |

Bei beiden Wertepaaren MIN höchstens so groß wie MAX wählen. Die numerischen IDs müssen zu den gewünschten Dateirechten passen. Kein festes --user setzen, wenn der Entrypoint die Rechte vorbereiten soll.
