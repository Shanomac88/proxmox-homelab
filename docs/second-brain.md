# Second Brain · Nachrichten nach einem Neustart genau einmal ablegen

**Praxis** · Das Projekt verbindet eine lokale Warteschlange mit einer PostgreSQL-Ablage. Für den Transport wurden synthetische Nachrichten verwendet. Gesonderte Wiederherstellungsprüfungen kontrollieren die Sicherungen. Ob ein bestimmter externer Dienst vollständig eingebunden ist, lässt sich aus einem erfolgreichen Warteschlangentest allein nicht ableiten.

**Übung** · Simuliere einen Abbruch nach dem Speichern und vor der Empfangsbestätigung. Beim zweiten Zustellversuch soll dieselbe Nachricht kein Duplikat erzeugen. Das Labor demonstriert den Datenbankteil. Es benötigt keine echten Unterhaltungen, Konten oder Schnittstellen.

## 1. Leere Datenbanken vorbereiten

Eine isolierte PostgreSQL-Testinstanz und einen Benutzer mit Rechten zum Erzeugen eigener Testdatenbanken verwenden. Die Kommandos setzen lokal konfigurierte PostgreSQL-Werkzeuge voraus. Vorher mit `psql -d postgres -c "SELECT current_database(), current_user;"` die Zielinstanz kontrollieren. Bei bereits belegten Datenbanknamen abbrechen und neue Namen wählen.

```sh
createdb notiz_labor
psql -X -v ON_ERROR_STOP=1 -d notiz_labor
```

In der SQL-Konsole ausführen.

```sql
CREATE TABLE eingang (
  quelle text NOT NULL,
  nachricht_id text NOT NULL,
  inhalt text NOT NULL,
  eingang timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (quelle, nachricht_id)
);
INSERT INTO eingang (quelle, nachricht_id, inhalt)
VALUES ('demo', 'A', 'Testfrage') ON CONFLICT DO NOTHING;
SELECT quelle, nachricht_id, inhalt FROM eingang;
```

Die erste Nachricht muss genau einmal erscheinen. Die Verbindung mit `\q` schließen. Damit simulieren wir, dass der Sender keine Empfangsbestätigung mehr erreicht hat.

## 2. Erneut zustellen und Konsistenz prüfen

Die gleiche Datenbank wieder öffnen. Die erste Zeile hat weiterhin die Kennung A. Nur die Antwort erhält eine neue Kennung.

```sql
INSERT INTO eingang (quelle, nachricht_id, inhalt)
VALUES ('demo', 'A', 'Testfrage'), ('demo', 'B', 'Testantwort')
ON CONFLICT DO NOTHING;
SELECT quelle, nachricht_id, inhalt FROM eingang ORDER BY nachricht_id;
SELECT count(*) FROM eingang;
```

Erwartet werden **zwei** unterschiedliche Zeilen. Bei drei Zeilen Schlüssel und Herkunft prüfen. Bei einer einzigen Zeile wurde möglicherweise eine ID erneut für eine andere Nachricht verwendet. Im realen Empfänger zusätzlich vergleichen, ob bei gleichem Schlüssel der Inhalt übereinstimmt. Abweichungen separat melden und nicht stillschweigend quittieren. Die vereinfachte SQL-Übung ignoriert Konflikte und prüft keinen Transport.

## 3. Wiederherstellung getrennt testen

Mit `\q` zum Terminal zurückkehren. Einen neuen leeren Arbeitsordner ohne vorhandene Dump-Dateien verwenden.

```sh
pg_dump -Fc -f notiz-test.dump notiz_labor
pg_restore --list notiz-test.dump
createdb notiz_kopie
pg_restore --exit-on-error --no-owner --no-acl -d notiz_kopie notiz-test.dump
psql -X -d notiz_kopie -c "SELECT quelle, nachricht_id, inhalt FROM eingang ORDER BY nachricht_id;"
```

Nur nach erfolgreichem Erstellen der frischen Zieldatenbank fortfahren. Beide Zeilen und Texte vergleichen. Quelle und Kopie getrennt halten. Dieser Versuch umfasst keine Clusterrollen. Eine produktive Sicherung benötigt auch eine geregelte Aufbewahrung, geschützte Schlüssel, Rollen und einen dokumentierten Wiederanlauf.

## 4. Von der Übung zum Betriebsablauf

1. Auftrag lokal dauerhaft speichern. Der Sender behält die ursprüngliche Kennung bei jedem neuen Versuch.
2. Der Empfänger prüft Herkunft, Berechtigung und Inhalt. Er speichert die Nachricht in einer Transaktion und quittiert erst nach erfolgreichem Commit.
3. Bei ausbleibender Bestätigung mit Verzögerung erneut versuchen. Konflikte mit verändertem Inhalt getrennt zur Prüfung halten.
4. Nach erfolgreicher Abnahme beide Übungsdatenbanken in der isolierten Testinstanz anhand ihrer Namen identifizieren und über deren Verwaltung entfernen. Den Test-Dump separat ausmustern.

[PostgreSQL pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html) · [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html)
