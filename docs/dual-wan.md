# Dual-WAN mit OPNsense testen und Abbrüche eingrenzen

[Netzplan](../Nachbau.md) · [Frühere Fehleranalyse](opnsense.md)

**Ausgangslage** · Bei früheren Verbindungsabbrüchen habe ich Gateway-Meldungen, DHCP-Leases und Schnittstellenprotokolle verglichen und ein Treiberproblem eingegrenzt. Der jüngste dokumentierte Aufbau verwendet einen Anschluss. Hier lässt sich das Verhalten zweier Leitungen separat üben.

## 1. Zwei unabhängige Wege aufbauen

Voraussetzung ist die funktionierende [Basisinstallation](../Nachbau.md) mit zusätzlicher vierter Netzwerkkarte oder virtueller Schnittstelle. Zwei voneinander getrennte Laborrouter stellen den Uplink bereit. Bei gemeinsamer Leitung hinter beiden Routern kann man den Ausfall eines Routerpfads prüfen. Ein Providerausfall ist damit nicht simuliert.

| Verbindung | Beispielnetz | Router | OPNsense |
| --- | --- | --- | --- |
| WAN A | 192.168.201.0/24 | .1 | .2/24 |
| WAN B | 192.168.202.0/24 | .1 | .2/24 |

1. Konfiguration exportieren, Referenztest von HOME aus durchführen. Einem einzelnen Test-PC `192.168.20.25/24`, Gateway `192.168.20.1` und DNS `192.168.30.53` geben. Die übrigen Geräte behalten ihren bisherigen Weg.
2. Unter **Interfaces → Assignments** WAN B ergänzen. Je Interface Adresse und passendes IPv4-Upstream-Gateway setzen. Die Sperre privater Quellen kann auf diesen beiden **privaten Labor-Uplinks** benötigte Antworten verhindern. Nur dort bei Bedarf anpassen, keine eingehenden Verwaltungsregeln anlegen.
3. Unter **System → Gateways → Configuration** für jeden Weg ein eigenes stabiles, auf ICMP antwortendes Monitorziel **hinter** dem jeweiligen Router festlegen. An den Routen prüfen, dass jedes Ziel nur über sein Gateway überwacht wird. Nur die beiden Router selbst anzupingen prüft den Weg bis zum Router.
4. Über **Interfaces → Diagnostics → Ping** nacheinander beide Quellinterfaces und zugehörigen Ziele prüfen. Unter **Firewall → NAT → Outbound** für HOME und DNS auf beiden WANs die Quellübersetzung kontrollieren. Erst fortfahren, wenn beide Wege unabhängig funktionieren.

## 2. Nur den gewünschten Verkehr umschalten

1. Unter **System → Gateways → Group** die Gruppe `LAB_FAILOVER` anlegen. A bekommt Tier 1, B Tier 2. Einen Auslöser wählen, etwa **Member Down**. Zustände vor Testbeginn im Gateway-Status prüfen.
2. Unter **Firewall → Rules → HOME** die lokale DNS-Ausnahme ohne Gateway beibehalten, ebenso die Sperren zu Firewall und internen Netzen. Danach vor der normalen Webfreigabe eine eigene Regel nur für den Test-PC einfügen. Ziel außerhalb `NICHT_INTERNET`, TCP 80/443, Gateway `LAB_FAILOVER`. Für den Test die Regel protokollieren.
3. Der DNS-Server baut eigene Verbindungen auf. In VLAN 30 den erlaubten externen Resolververkehr ebenfalls über die Gruppe führen, lokale Ausnahmen behalten. Selbst erzeugter Verkehr der Firewall folgt ihrem Standardgateway. Bei Bedarf dessen Umschaltung separat konfigurieren und testen.
4. Ein anderes Experiment ist **Lastverteilung**. Hier erhalten beide Gateways die gleiche Stufe. Die OPNsense-Dokumentation verlangt dafür deaktiviertes Shared Forwarding unter **Firewall → Settings → Advanced**. Auswirkungen auf andere Dienste vorher prüfen. Sticky Connections können verwandte Verbindungen eines Clients zusammenhalten. Eine einzelne Übertragung wird dadurch nicht doppelt so schnell.

## 3. Kontrollierten Ausfall messen

Am Test-PC die Uhrzeit und den aktiven Pfad im Firewall-Status erfassen. Für die wiederholten Webaufrufe eignet sich ein eigener externer Testdienst. Als einfacher Einzeltest unter Windows genügen folgende Befehle.

```powershell
Get-Date -Format o
Resolve-DnsName example.org -Server 192.168.30.53 -DnsOnly
curl.exe --connect-timeout 5 --max-time 10 --head https://example.org/
```

| Phase | Aktion | Nachweis |
| --- | --- | --- |
| Ausgang | Neue HTTPS-Verbindung herstellen | Zustand über A, beide Gateways online |
| Fehler | Nur den Uplink A im Labor trennen | Zeitpunkt des Link-Ereignisses und der Gateway-Meldung |
| Umschaltung | Neue Verbindung aufbauen | über B erfolgreich, DNS separat geprüft |
| Rückkehr | A wieder verbinden, stabilen Status abwarten | Pfad einer neuen Verbindung dokumentieren |

Unter **Firewall → Diagnostics → States** nach dem Test-PC filtern. Bestehende Sitzungen können auf dem alten Weg verbleiben oder abbrechen. Keine globale Zustandstabelle löschen. Für die Messung einen neuen Verbindungsaufbau verwenden. Die Zeit vom ersten Fehlschlag bis zum ersten Erfolg über B ist die beobachtete Unterbrechung für diesen Test.

## 4. Fehler unterscheiden und zurückbauen

- **Link fällt zuerst aus** · Schnittstellenstatistik, Kabel, Port, Treiber und Zeitpunkt der DHCP-Erneuerung prüfen. Je Versuch nur eine Variable ändern.
- **Gateway meldet Verlust bei stabilem Link** · Monitorziel und zweiten bekannten Dienst über denselben Weg vergleichen. Ein einzelnes nicht antwortendes Ziel kann einen Fehlalarm auslösen.
- **HTTPS über bekannte Verbindung läuft, neue Namen scheitern** · DNS-Protokoll und Pfad des DNS-Servers prüfen. Ein Cachetreffer allein reicht nicht aus.
- **Lokale Dienste fallen aus** · Reihenfolge vor der Gateway-Regel und fehlende Ausnahmen für interne Netze untersuchen.

Zum Abschluss Testregeln für HOME und DNS auf den gesicherten Stand setzen, danach die Gruppe entfernen, WAN B zurückbauen und den ursprünglichen Einzelpfad prüfen. Den Test-PC wieder auf DHCP stellen.

[OPNsense Multi WAN](https://docs.opnsense.org/manual/how-tos/multiwan.html)
