<div align="center">

# Mein Heimnetz mit Proxmox VE und OPNsense

**Glasfaser · VLANs · WLAN · Linux · ZFS · NAS**

[**Praxis vom Kabel bis zum Restore**](Betrieb.md) · [**Bestand und Nachbau**](Bestand-und-Nachbau.md) · [**Aufbauanleitung**](Nachbau.md) · [**Portplan**](Heimnetz.svg) · [**Server und Backups**](docs/proxmox.md) · [**Fehlersuche**](#fehlersuche)

</div>

![Glasfasermodem, separate OPNsense-Firewall und Switch mit Anschlüssen für Verwaltung, private Geräte, drei Access Points, Proxmox und NAS](Heimnetz.svg)

**Ein Gast soll im WLAN surfen können. Die Firewall verwalten oder meine Sicherungen öffnen darf er nicht.** An diesem Beispiel zeige ich, wie ich Anschlüsse, VLANs, Dienste und Zugriffsregeln aufeinander abstimme. Der [Aufbauplan](Nachbau.md) führt vom ersten Kabel bis zum Gegencheck am Gastgerät.

## Die erste Verbindung Schritt für Schritt prüfen

Für den Anfang reichen der [Portplan](Heimnetz.svg) und ein konkreter Fall. Ein Gerät im Gast-WLAN soll öffentliche Webseiten öffnen können. Die Verwaltungsoberfläche von Proxmox soll für dasselbe Gerät gesperrt bleiben.

1. Verfolge beide Wege im Bild. Das Gastgerät verbindet sich mit dem **Access Point**. Der **Switch** transportiert die Pakete im Gastnetz. **OPNsense** entscheidet, welche Ziele dieses Netz erreichen darf. Proxmox hängt am getrennten Verwaltungsnetz.
2. Baue zuerst nur den Verwaltungsweg über einen Wartungsanschluss, OPNsense und den Switch auf. Schließe einen eigenen Testrechner an. Prüfe, dass der Testrechner die Verwaltungsoberfläche über die im Plan vorgesehene Adresse erreicht. Nutze dafür die Schritte im [Betriebsleitfaden](Betrieb.md).
3. Ergänze danach das Gast-WLAN und prüfe auf einem zweiten eigenen Testgerät die bezogene Adresse. Frage zuerst einen normalen öffentlichen Namen ab und öffne eine Webseite. Prüfe dann den im Betriebsleitfaden beschriebenen Verbindungsversuch zur Verwaltung. Die Website soll erreichbar sein, der Verwaltungszugriff aus dem Gastnetz abgewiesen werden.
4. Funktioniert der erste Zugriff nicht, prüfe die Schritte in der Reihenfolge **WLAN → Clientadresse → DNS → Firewall-Regel**. Wenn der Gast die Verwaltungsseite erreicht, prüfe die Zuordnung der WLAN-SSID und die von OPNsense tatsächlich ausgewertete Regel.

Sobald der Unterschied reproduzierbar ist, folgen Proxmox, der erste Dienst und der isolierte Wiederherstellungstest. Die Adressen im [Aufbauplan](Nachbau.md) sind durchgängige Laborbeispiele.

## So betreibe ich das Netz

OPNsense läuft auf einem eigenen Mini-PC. Wenn ich einen Proxmox-Host warte, kann die Firewall weiter routen. Dienste auf dem gerade abgeschalteten Host, etwa ein DNS-Resolver, können dabei trotzdem ausfallen. Deshalb prüfe ich Routing und Namensauflösung getrennt.

Auf Proxmox VE betreibe ich Linux-Dienste in virtuellen Maschinen und LXC-Containern. Lokaler ZFS-Spiegel und SMB-Freigaben auf dem NAS erfüllen unterschiedliche Aufgaben. Ob eine Sicherung wirklich hilft, zeigt ein Wiederherstellungstest.

> **Praxis und Nachbau** · Zuletzt ist ein aktiver Internetanschluss dokumentiert. Die Dual-WAN-Analyse stammt aus einer früheren Konfiguration. Der Portplan zeigt einen vereinfachten Aufbau mit frei gewählten Laborwerten. Er enthält keine Originalkonfiguration.

## In welcher Reihenfolge baue ich das nach?

| Schritt | Anleitung | Kontrollpunkt |
| --- | --- | --- |
| 01 | [Firewall, Switch und WLAN](Nachbau.md) | Der Adminplatz erreicht die Firewall. Ein Wartungszugang bleibt erhalten. |
| 02 | [Proxmox VE und NAS](docs/proxmox.md) | VM und Container laufen. Eine isoliert wiederhergestellte Datei enthält die alte Version. |
| 03 | [DNS mit AdGuard Home und Unbound](https://github.com/Shanomac88/dns-adguard-unbound-dnscrypt-tor/blob/main/Nachbau.md) | Eine erlaubte Anfrage und eine Sperre lassen sich im Protokoll auseinanderhalten. |
| 04 | [Abnahme am Client](Nachbau.md#7-abnahme-am-testclient) | Gast-WLAN erreicht das Web. Der Zugriff auf Verwaltung und Speicher scheitert nachweisbar an der Regel. |

## Dienste ergänzen

- [Fernzugriff mit NetBird oder IKEv2](docs/fernzugriff.md) · Ein freigegebenes Gerät erreicht genau den vorgesehenen Dienst.
- [mailcow mit Docker](docs/mailcow.md) · Eine lokale Nachricht vom ersten Testpostfach bis zur Zustellung im zweiten verfolgen.
- [HAProxy und HTTPS](docs/haproxy.md) · Den Ausfall eines internen Webdienstes von einem Zertifikatsfehler unterscheiden.
- [Dual-WAN im Labor](docs/dual-wan.md) · Einen zweiten Anschluss ergänzen und die Umschaltung mit neuen Verbindungen testen.

## Fehlersuche

| Frage aus dem Betrieb | Arbeitsprobe |
| --- | --- |
| Warum bricht die Verbindung sporadisch ab? | [OPNsense und Schnittstellenprotokolle](docs/opnsense.md) · frühere Fehleranalyse mit Beispielzeiten |
| Warum bleibt die Warnung trotz erfolgreichem Backup? | [Infrastruktur-Dashboard](docs/dashboard.md) · interaktive Übung mit künstlichen Sicherungsaufträgen |
| Lässt sich die Sicherung wirklich nutzen? | [Prüfliste für eine isolierte Wiederherstellung](docs/restore.md) |
| Was passiert bei doppelter Zustellung? | [Second Brain](docs/second-brain.md) · Postgres-Übung mit Testdaten |
| Wohin gehört diese Datei? | [Paperless und NAS](docs/datenverwaltung.md) · Zuordnungsregeln für Testdokumente und rechtmäßig verfügbare lokale Medien |

[Netzplan in voller Größe](Heimnetz.svg) · [Zum Portfolio](https://github.com/Shanomac88)
