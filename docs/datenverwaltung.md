# Ordnung im Heimnetz · Dokumente und lokale Medien

Zwei getrennte Übungen zeigen, wie man automatische Zuordnungen überprüft. Die Testdaten sind erfunden. Die Beispiele benötigen weder persönliche Unterlagen noch einen Zugriff auf ein produktives NAS.

## A. Paperless-ngx mit künstlichen Belegen erproben

**Stand** · Versuchsplan zur Klassifizierung. Für einen produktiven Einsatz ist eine eigene Prüfung notwendig.

1. Eine getrennte [Paperless-ngx-Testinstanz](https://docs.paperless-ngx.com/setup/) mit leerem Datenbestand starten. Keinen produktiven Importordner einbinden. Für die Übung genügt die manuelle Dateiübernahme.
2. Drei einseitige PDFs aus selbst geschriebenem Text erzeugen. Für Blatt A „Musterwerk · Rechnung · Testbetrag 15 EUR“, für B „Musterwerk · Einladung zum Infotag“ und für C „Werkstatt · Rückfrage zur Rechnung“. Jeweils eine andere Überschrift und einen kurzen Fließtext verwenden.
3. In der Verwaltung einen Korrespondenten **Musterwerk**, den Dokumenttyp **Rechnung** und den Tag **Manuell prüfen** anlegen. Für den Korrespondenten eine wörtliche Übereinstimmung mit „Musterwerk“ konfigurieren. Für den Typ zunächst „Rechnung“ als einfachen Suchbegriff verwenden. Automatisches Lernen für diesen Test ausschalten.
4. A und B einzeln hochladen. Nach der Verarbeitung den erkannten Text und die Zuordnung vergleichen. A muss den Korrespondenten und den Dokumenttyp bekommen, B nur den Korrespondenten.
5. C ist die Gegenprobe. Der Text enthält „Rechnung“, ist aber eine Rückfrage. Einen falschen Treffer festhalten. Den Typ auf eine eindeutigere Kombination wie „Rechnung“ **und** „Testbetrag“ begrenzen. Einen neuen künstlichen Beleg mit abweichender Testnummer verwenden, damit die Duplikaterkennung nicht den Versuch verhindert.
6. Bei unklarer Zuordnung den Tag **Manuell prüfen** verwenden. Zum Rückbau nur die Testinstanz verwerfen. Vor einer Übertragung auf reale Dokumente getrennt prüfen, wie mit Zugriffsrechten und Fehlzuordnungen umgegangen wird.

[Paperless-Matching](https://docs.paperless-ngx.com/matching/)

## B. Lokalen Medienbestand lesen und Lücken prüfen

**Stand** · Verwaltungsbeispiel für eigene oder rechtmäßig verfügbare lokale Dateien. Die Übung verarbeitet nur Dateinamen und funktioniert ohne Medienserver. Sie verschiebt und lädt keine Mediendateien.

1. In PowerShell eine künstliche Dateiliste anlegen. Die erwarteten Folgen 1 bis 4 sind eine Vorgabe für diese Übung.
2. Die Kennungen aus den Dateinamen lesen und Dateien ohne verwertbare Zuordnung getrennt ausgeben.

```powershell
$namen = @('Probe S01E01.mp4','Probe S01E03.mkv','Probe S01E03 Kopie.mkv','Probe Extra.mp4')
$index = foreach ($name in $namen) {
    $nummer = if ($name -match '(?i)S01E(\d{2})(?!\d)') { [int]$Matches[1] } else { $null }
    [pscustomobject]@{ Datei = $name; Folge = $nummer }
}
$index | Where-Object { $null -eq $_.Folge }
$index | Where-Object { $null -ne $_.Folge } | Group-Object Folge | Where-Object Count -GT 1
1..4 | Where-Object { $_ -notin $index.Folge }
```

3. Erwartet werden **ein** Extra ohne Zuordnung, **zwei** Dateien mit Kennung 03 und die fehlenden Nummern **02 und 04**. Eine doppelte Kennung beweist keine identische Datei. Andere Fassungen und Sonderfolgen müssen manuell geprüft werden.
4. Für den eigenen Bestand nur den freigegebenen lokalen Testordner lesen. Bei mehr als einer Serie und Staffel zusätzlich nach Serie und Staffel gruppieren. Erst nach manueller Prüfung die Metadaten einer eigenen Testbibliothek aktualisieren. Keine Dateiliste mit privaten Namen veröffentlichen.
5. Das Terminal schließen. Es wurden weder Dateien geschrieben noch Umbenennungen durchgeführt.
