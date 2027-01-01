# Homelab · Bestandsaufbau und öffentlicher Testaufbau

Diese Seite verbindet die Bestandsaufnahme des aufgebauten Heimnetzes mit dem [öffentlichen Betriebsleitfaden](Betrieb.md). Die Hardware- und Dienstrollen lassen sich nachvollziehen. Netzwerkbezeichnungen und Adressen im [Port- und Adressplan](Nachbau.md) sind Werte für einen neuen Laboraufbau. Verwende sie zusammen mit den dortigen Firewallregeln.

## Welche Schicht macht was?

```mermaid
flowchart TB
  WAN[Anschluss und Internet-Uplink] --> FW[OPNsense: Gateway und Regeln]
  FW -->|getaggter Uplink| SW[VLAN-fähiger Switch]
  SW -->|Access-Port| M[Administrationsplatz]
  SW -->|WLAN-Netze nach Tags getrennt| AP[Access Points]
  AP --> G[Privat, Geräte und Gast]
  SW -->|Trunk zur Laborbridge| P[Proxmox VE]
  P --> D[DNS-Gast]
  P --> A[Anwendungs-Gast]
  SW -->|Storage-Port| NAS[Separates NAS]
  P -. Sicherung über Firewall .-> NAS
```

*Durchgezogene Linien zeigen die physischen oder virtuellen Anschlüsse. Die Sicherung ist ein eigener Datenweg über die gerouteten Netze. Für kabelgenaue Portnummern gilt der öffentliche [Portplan](Heimnetz.svg).*

| Baustein | Was aus dem Bestandsaufbau belegt ist | Wo es im Nachbau umgesetzt wird |
| --- | --- | --- |
| OPNsense | Eigener Edge-Router, Trennung mehrerer Netze und schrittweise geprüfte Firewallregeln | [Firewall und Switch verbinden](Betrieb.md). Erst Wartungszugang, dann VLANs und Regeln. |
| Verwaltung, private Geräte, separates Labor | Eigene Netze mit zugewiesenen Ports oder Tags. Der konkrete VLAN-Zuschnitt unterscheidet sich vom öffentlichen Plan. | [Port- und Adressplan](Nachbau.md). Für ein neues Labor eine vollständige Zuordnung verwenden. |
| Proxmox | VLAN-fähige Bridge. Ein temporärer Gast mit Tag diente als Sonde für einen einzelnen Netzabschnitt. | [Proxmox einrichten](docs/proxmox.md). Management steht auf einem anderen Segment als die Gastdienste. |
| WLAN | Drei Access Points sind dokumentiert. Im Bestand wurde auch eine getaggte AP-Verwaltung beschrieben. | Im Laborbeispiel nutzt der AP am Switch eine ungetaggte Verwaltung und getaggte SSIDs. Die beiden Anschlussvarianten verlangen passende Gegenstellen. |
| DHCP und DNS | Adressvergabe und Auflösung über das vorgesehene Gateway wurden in einem begrenzten Test beobachtet. Sichtbare DNS-Filterkonfiguration ist ein eigener Befund. | Ein DHCP-Dienst pro Testnetz. Den separaten [Resolver](https://github.com/Shanomac88/dns-adguard-unbound-dnscrypt-tor) zuerst gezielt abfragen und dann verteilen. |
| NAS und Dienste | Ein eigenes Speichernetz und mehrere Anwendungsdienste sind im Bestand dokumentiert. | [Anwendungs- und Sicherungsweg](Betrieb.md), anschließend [Wiederherstellung](docs/restore.md) in einem getrennten Segment. |
| Erweiterungen | Erkennungsdienste, DNS-Filter und Zertifikatsverwaltung gehören zu getrennten Betriebsbereichen. Ein aktiver Dienststatus belegt noch keine Schutzwirkung. | Erst die Grundregeln und Rückwege abnehmen. Zusätzliche Unterstützungsdienste jeweils getrennt dokumentieren und testen. |

## Angefangen beim ersten Kabel

1. **Portbelegung aufschreiben.** Trage für den eigenen Switch den Uplink zur Firewall, den Wartungsanschluss, den Adminplatz, den ersten AP, Proxmox und den NAS-Port ein. Nutze das Beispiel aus [Nachbau](Nachbau.md) als zusammenhängenden Satz. Schließe zuerst nur Wartung, Uplink und Adminplatz an.
2. **Beide Seiten des Uplinks abgleichen.** Tag 10 muss im öffentlichen Beispiel vom Switch bis zum zugeordneten OPNsense-Interface durchgängig erlaubt sein. Am Adminport gelangen Frames ungetaggt ins Verwaltungs-VLAN. Prüfe von dort sowohl das Firewall-Gateway als auch den Switchzugang. Wenn eine Seite ausfällt, behalte die separate Wartungsverbindung.
3. **Proxmox-Verwaltung und Gäste auseinanderhalten.** Der Proxmox-Port führt Verwaltung, DNS und Anwendungen in getrennten VLANs. Der Gast bekommt sein Tag am virtuellen Adapter zugewiesen. Im Gast wird in diesem Fall kein zweites Tag gesetzt. Vor Änderungen einen Konsolenrückweg prüfen.
4. **AP und Switch aufeinander abstimmen.** Der öffentliche Portplan setzt für die AP-Verwaltung ungetaggtes VLAN 10 und für die SSIDs getaggte Netze voraus. Ist dein AP auf getaggte Verwaltung eingestellt, muss der Switchport VLAN 10 ebenso getaggt führen. DHCP-Lease und Gateway erst auf dem jeweiligen WLAN-Client kontrollieren.
5. **DNS vor dem Umschalten prüfen.** Verteile den DNS-Gast erst nach einer direkten Abfrage aus dem vorgesehenen Clientnetz. Prüfe dann am Client eine gewöhnliche Abfrage ohne Angabe eines expliziten Servers. Die erhaltene Adresse und der verwendete Server belegen unterschiedliche Dinge.
6. **Erlaubten und gesperrten Zugriff prüfen.** Öffne vom Gast eine öffentliche Website. Versuche anschließend eine neue Verbindung zum Verwaltungseingang. Vergleiche die erwartete Sperre mit der zutreffenden Regel im Live-Protokoll. Prüfe die Verwaltung separat vom Adminnetz, damit du einen Dienstausfall erkennen kannst.

## Einen kleinen Netztest dokumentieren

Die Bestandsaufnahme belegt einen abgegrenzten Versuch mit einem temporären Gast. Dort waren ein DHCP-Lease und DNS über das erwartete Gateway sichtbar. Zugriffe zu ausgewählten nicht vorgesehenen Zielen scheiterten. Beim Test der Gegenrichtung musste zunächst ein deaktivierter Alias korrigiert werden. Erst danach lieferte die Wiederholung den erwarteten Befund. Ein zulässiger Dienstzugriff aus dem vorgesehenen Netz blieb möglich.

| Prüfung für deinen Aufbau | Soll | Nachweis |
| --- | --- | --- |
| Temporärer Gast im zu prüfenden Netz | Lease und Gateway gehören zum vorgesehenen Segment. | Adapter-Tag, Lease und Router lokal kontrollieren. |
| Zulässige DNS-Abfrage | Resolver antwortet über den vorgesehenen Weg. | Explizite Anfrage und danach die normale Clientabfrage vergleichen. |
| Gesperrtes Ziel | Eine neue Verbindung scheitert. | Treffer am zutreffenden Firewall-Eingang mit Quelle und Ziel prüfen. |
| Zulässiger Dienstzugriff als Referenz | Derselbe Dienst reagiert aus dem freigegebenen Netz. | Neue Verbindung von erlaubter Quelle und Anwendungsantwort prüfen. |
| Gegenrichtung | Ein eigener Versuch liefert die erwartete Sperre oder Freigabe. | Am anderen Eingangsinterface protokollieren und Zustände berücksichtigen. |
| Geroutetes IPv6 und Geräte im gleichen VLAN | Eigenes Soll und eigener Prüfweg. | IPv6-Pfade gesondert testen. Bei Teilnehmern im selben VLAN die Layer-2-Isolation am Switch oder AP prüfen. |

Die Ergebnisse im Bestand beziehen sich auf die tatsächlich geprüften Richtungen und Protokolle. Für den vollständigen Nachbau folgen anschließend die Phasen für [Anwendungsdienst, Sicherung und Restore](Betrieb.md). Veröffentliche nur Testrolle, Richtung, Soll und Ergebnis. Screenshots mit privaten Adressen, Gerätenamen, Clients oder Zugängen bleiben im persönlichen Prüfprotokoll.

[Übersicht](README.md) · [Aufbau und Portbelegung](Nachbau.md) · [Durchgehender Betriebsleitfaden](Betrieb.md)
