# Test und Veröffentlichung

## Lokal auf Unraid testen

Die separate Datei my-hoerspielbox-test.xml ist nur für den lokalen Test gedacht und gehört nicht in das öffentliche Repository. Sie verwendet hoerspielbox:latest, Containername hoerspielbox-test, Host-Port 13080 und /mnt/user/appdata/hoerspielbox-test/data.

1. Im Unraid-Terminal mit `docker image inspect hoerspielbox:latest --format '{{.Id}}'` prüfen, ob das lokale Image vorhanden ist. Falls es fehlt, im entpackten Hörspielbox-Projekt mit Dockerfile `docker build -t hoerspielbox:latest .` ausführen. Ein bereits vorhandenes Produktiv-Image nicht unbeabsichtigt ersetzen.
2. Kopiere die separate XML nach /boot/config/plugins/dockerMan/templates-user/ auf dem Unraid-Server. Eine vorhandene Testvorlage vorher sichern. Unter Docker → Add Container die Vorlage hoerspielbox-test auswählen. Bei abweichendem Image-Namen das Repository-Feld anpassen.
3. Prüfe Port und Datenpfad, fülle ABS_URL und ABS_API_KEY aus und starte den Container. Für einen isolierten Test auch einen eigenen Audiobookshelf-Benutzer verwenden, da die Hörspielbox den Wiedergabefortschritt synchronisieren kann.
4. Über http://SERVER-IP:13080 Cover und Wiedergabe prüfen. Favorit setzen, Container neu starten und prüfen, ob der Favorit erhalten bleibt. Optional LOUDNESS aktivieren und im Testdatenordner die Erzeugung von loudness.json prüfen.

## Katalogvorlage vorbereiten

1. Auf GitHub ein eigenes öffentliches Repository anlegen, zum Beispiel Timo2488/unraid-templates. Den Inhalt dieses Ordners direkt ins Hauptverzeichnis übernehmen. ca_profile.xml und LICENSE müssen auf der obersten Ebene liegen. Die MIT-Lizenz für die Vorlagen vor Veröffentlichung bestätigen.
2. Das geplante Image ghcr.io/timo2488/hoerspielbox:latest aus dem Anwendungsprojekt veröffentlichen oder Repository und Registry in templates/hoerspielbox.xml an das tatsächliche öffentliche Image anpassen. Das Template selbst baut kein Image. Die XML verweist auf die Bilder im main-Branch der App.
3. Auf einem Rechner ohne gespeicherte Registry-Anmeldung die öffentliche Verfügbarkeit testen. Das Kommando lädt das Image lokal herunter.

   ```sh
   docker pull ghcr.io/timo2488/hoerspielbox:latest
   ```

4. Die Katalogvorlage mit dem öffentlichen Image auf Unraid testen. Bei vorhandener Installation einen eigenen Testnamen, freien Host-Port und separaten Appdata-Pfad verwenden. Niemals die auf dem Server mit API-Schlüssel gespeicherte Benutzer-XML hochladen.
5. [Unraid Community Apps](https://ca.unraid.net/submit/new) öffnen, das öffentliche Template-Repository angeben, Validate und Scan ausführen. Vorschau, Bilder, Support und Kategorien prüfen. Erst nach bestandener Prüfung zur Freigabe einreichen.

[Builder Guide und XML-Referenz](https://ca.unraid.net/submit/help) · [Offizieller Starter](https://github.com/unraid/unraid-community-apps-starter)
