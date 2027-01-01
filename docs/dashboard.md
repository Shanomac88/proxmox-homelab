# Infrastruktur-Dashboard · Welche Sicherung gehört zu welchem Gast?

**Praxis** · Mein Dashboard liest Status, Auslastung und Sicherungsaufträge aus Proxmox VE. Es stellt virtuelle Maschinen und Container gemeinsam dar. Den Betrieb mit Version 2.2 und die isolierten Tests der erweiterten Warnlogik für 2.3 dokumentiere ich getrennt.

> **Umfang** · Die folgende Lernübung wurde für diese Anleitung mit künstlichen Daten erstellt. Sie zeigt eine einzelne Entscheidung der Warnlogik. Der Quellcode des betriebenen Dashboards und seine Messdaten bleiben privat.

**Frage aus dem Support** · Ein Backup war um 07:00 Uhr fehlerhaft. Um 08:00 Uhr taucht ein grüner Eintrag auf. Gehört dieser Lauf überhaupt zum betroffenen Gast?

## Übung ohne Proxmox

1. [dashboard.html](dashboard.html) über die Download-Schaltfläche der GitHub-Dateiansicht speichern. Die heruntergeladene HTML-Datei lokal im Browser öffnen. Weder Konto noch Webserver sind nötig.
2. Ausgangslage festhalten. **Web** ist erfolgreich gesichert, **Datenbank** zeigt einen Fehler und **Archiv** hat keine Daten.
3. **Nur Web sichern** anklicken. Ein Erfolg erscheint im Protokoll. Die Datenbank muss weiterhin einen Fehler melden.
4. **Gruppe unbekannt** wählen. Der Auftrag ist erfolgreich beendet, aber keinem Gast verlässlich zuzuordnen. Alle drei Anzeigen bleiben gleich.
5. **Datenbank erneut sichern** anklicken. Erst jetzt wechselt die Datenbank auf OK. Das Archiv bleibt ohne Daten.
6. Mit **Neustart** die Ausgangslage wiederherstellen. Schließen verwirft alle Änderungen.

## So baust du die Auswertung selbst

Erfasse für jeden Lauf Ende, Host, eindeutige Auftragskennung, Ergebnis und die nachweislich enthaltenen Gäste. In der Demo liegen die Läufe in zeitlicher Reihenfolge vor. `auswerten` verwirft Einträge ohne passende Zuordnung und verwendet pro Gast den letzten passenden Lauf. Die Oberfläche zeigt fehlende Daten als eigenen Zustand.

Für eine eigene Testinstallation folgende Schritte getrennt umsetzen.

1. Im Proxmox-Labor eine eigene Identität mit reinen Leserechten für das benötigte Inventar und die Auftragsübersicht anlegen. Nur serverseitig abfragen. Keine Zugangsdaten in die HTML-Datei eintragen.
2. Im [Proxmox API Viewer](https://pve.proxmox.com/pve-docs/api-viewer/) die Berechtigungen der Ressourcenansicht und der Knotenaufträge prüfen. Erst ein kleines Testinventar abrufen. Eine ausgefallene Datenquelle darf keinen leeren erfolgreichen Lauf erzeugen.
3. Nur abgeschlossene Backup-Aufträge vergleichen. Die Gastliste eines Gruppenauftrags aus dem bestätigten Lauf ableiten. Kann die Zugehörigkeit nicht nachgewiesen werden, den Auftrag als unklar markieren. Bei parallelen Läufen zusätzlich Zeitfenster und Auftragskennung berücksichtigen.
4. Für den Support zwischen letztem Erfolg, letztem Fehler und Aktualität der Messung unterscheiden. Eine alte Warnung kann in der Ansicht archiviert sein, obwohl ein aktueller Erfolgsnachweis fehlt.
5. Das Ergebnis mit dem Proxmox-Auftragsprotokoll und danach mit einer [isolierten Wiederherstellung](proxmox.md) abgleichen. Für einen Rückbau nur die eigene Testidentität und deren Freigaben entfernen.

**Grenze** · Die lokale Demo prüft die Zuordnung bei nacheinander abgeschlossenen Läufen. Sie verwendet keine Live-Daten, löst keine Backups aus und bildet weder die Zeitsteuerung noch parallele Aufträge der größeren Anwendung ab.
