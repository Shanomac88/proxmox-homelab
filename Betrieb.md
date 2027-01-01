# Vom ersten Kabel bis zur Wiederherstellung

[Übersicht](README.md) · [Netzplan und Portbelegung](Nachbau.md) · [Proxmox installieren](docs/proxmox.md) · [Zur Abnahme](#abnahme)

**Der praktische Auftrag** · Ein privater Rechner und ein Gast nutzen dieselbe Internetleitung. Beide können Namen auflösen. Der Gast darf weder auf Sicherungen noch auf Verwaltungsoberflächen zugreifen. Ein interner Webdienst soll sich nach einem Ausfall wieder starten lassen. Anschließend wird eine ältere Version seiner Daten aus einer Sicherung zurückgeholt.

Dieses Kapitel verbindet die einzelnen Anleitungen zu einem durchgehenden Versuch. Es verwendet die Laboradressen des [Portplans](Heimnetz.svg). Die getrennte OPNsense-Firewall, Proxmox, VLANs, WLAN und NAS gehören zum dokumentierten Heimnetz. Die folgenden Störungen, Messungen und Wiederherstellungen sind Übungen mit künstlichen Daten. Die tatsächlichen Ergebnisse trägst du beim Nachbau selbst ein.

## 1. Was bei einem Ausfall weiterlaufen soll

```mermaid
flowchart TB
    WAN["Internet oder Labor-Uplink"] --> FW["OPNsense<br/>Routing und Firewall"]
    M["Wartungslaptop<br/>direkter Anschluss"] --- FW
    FW <-->|"Port 1 · VLAN-Trunk"| SW["Managed Switch"]
    SW ---|"Port 2 · VLAN 10"| A["Adminplatz<br/>192.168.10.10"]
    SW ---|"Port 3 · VLAN 20"| H["Privater PC"]
    SW ---|"Port 4 · SSIDs mit Tags"| AP["Access Point"]
    AP --- G["Gast · VLAN 60"]
    SW ---|"Port 8 · VLAN 70"| N["NAS<br/>192.168.70.10"]
    SW <-->|"Port 7 · VLAN 10, 30, 40"| B
    subgraph P["Proxmox VE · 192.168.10.11"]
        B["vmbr0 · VLAN-fähig"]
        B ---|"Tag 30"| D["VM 130 · DNS<br/>192.168.30.53"]
        B ---|"Tag 40"| C["CT 140 · Webdienst<br/>192.168.40.20"]
        R["vmbr9 · kein Uplink"] --- K["CT 940 · Wiederherstellung"]
    end
    classDef control fill:#163b56,color:#fff,stroke:#367796
    classDef service fill:#11675e,color:#fff,stroke:#269585
    classDef isolated fill:#74451b,color:#fff,stroke:#c58246
    class FW,SW,A,M control
    class D,C,N service
    class R,K isolated
```

Die Zeichnung zeigt die physische Verbindung und die virtuellen Netzadapter. Die Firewall entscheidet über den Verkehr zwischen den VLANs. Der Switch transportiert die Pakete. Proxmox stellt die virtuellen Rechner bereit.

Wenn nur der Webdienst ausfällt, müssen DNS und die Verwaltungsoberfläche weiter erreichbar sein. Bei einem Neustart des gesamten Proxmox-Hosts fallen dagegen auch seine DNS-VM und weitere dort laufende Dienste aus. Die separate Firewall kann weiterhin routen. Diese Unterscheidung hilft später bei der Fehlersuche.

## 2. Den Arbeitsplatz vorbereiten

Für den vollständigen Versuch benötigst du folgende Ausstattung.

| Gerät | Für diesen Nachbau | Vor dem Einschalten prüfen |
| --- | --- | --- |
| Firewall | x86-64-Gerät mit drei Ethernet-Anschlüssen | Anschlusszuordnung, lokale Konsole, unterstützte Netzwerkkarten |
| Switch | Verwaltetes Modell mit 802.1Q und mindestens acht Ports | VLAN-Unterstützung, Rücksetzverfahren und Konfigurationssicherung |
| Proxmox-Host | 16 GiB RAM als Startwert, zwei leere Laufwerke für ZFS RAID1 | Hardwarevirtualisierung, Kühlung, Laufwerkszustand |
| NAS | Separates SMB-Ziel mit ausreichend freiem Platz | Eigene Testfreigabe und unabhängiger Zugriff auf die Bedienoberfläche |
| Access Point | Mehrere SSIDs mit VLAN-Zuordnung | Verwaltung über ungetaggtes VLAN und Stromversorgung |
| Arbeitsplätze | Adminplatz, Testclient und Wartungszugang | Ethernet, lokale Administratorrechte und funktionierende Konsole |

Für den Einstieg genügt ein Access Point. Die weiteren beiden kommen nach dem ersten erfolgreichen WLAN-Test hinzu. Für ZFS müssen die Laufwerke direkt erreichbar sein. Die [Hardwareempfehlungen von Proxmox](https://proxmox.com/en/products/proxmox-virtual-environment/requirements) erläutern die Anforderungen an Speicher und Controller.

### Vor dem Umbau

1. Zeichne auf, welche Geräte aktuell über welchen Anschluss erreichbar sind. Notiere das bisherige Gateway und die DNS-Einstellungen des Testclients.
2. Prüfe, ob die vorgesehenen Netze mit Heimnetz, VPN, virtuellen Switches oder dem Router vor dem Labor kollidieren. Passe bei einer Überschneidung den gesamten Adressplan an.
3. Beschrifte beide Enden jedes Kabels. Beginne mit `WAN`, `WARTUNG`, `TRUNK`, `ADMIN`, `PVE` und `NAS`.
4. Sichere vorhandene Konfigurationen von Firewall, Switch und Access Point. Bewahre die Dateien geschützt außerhalb des Git-Verzeichnisses auf.
5. Lege Installationsmedien und benötigte Treiber lokal bereit. Vergleiche die Prüfsummen mit den Herstellerangaben.
6. Stelle sicher, dass du Firewall und Proxmox direkt mit Bildschirm und Tastatur oder über eine bereits getestete unabhängige Konsole bedienen kannst.

**Abbruchbedingung** · Wenn sich der letzte funktionierende Zustand nur über genau die Netzwerkverbindung wiederherstellen ließe, die du ändern möchtest, verschiebe die Umstellung und richte zuerst einen unabhängigen Rückweg ein.

## 3. OPNsense und Switch schrittweise verbinden

### Zuerst einen sicheren Wartungszugang schaffen

Installiere OPNsense auf einem leeren Testgerät. Prüfe vor der Laufwerksauswahl, dass keine benötigten Daten überschrieben werden. Ordne nach dem Start an der Konsole die drei Netzwerkkarten einzeln zu. Ziehe bei unklarer Beschriftung jeweils nur ein Testkabel ab und beobachte den Linkstatus.

| Firewall-Anschluss | Verbindung | Konfiguration |
| --- | --- | --- |
| WAN | Laborrouter oder zugelassener Internetanschluss | Beim Laborrouter üblicherweise DHCPv4 |
| LAN | Direkt zum Wartungslaptop | `192.168.250.1/24` |
| Dritter Anschluss | Switchport 1 | VLAN-Parent ohne eigene Adresse |

Setze am Wartungslaptop `192.168.250.2/24`. Lasse Gateway und DNS für diese direkte Verbindung leer und trenne dessen WLAN. Öffne `https://192.168.250.1`, vergleiche die Zertifikatsidentität lokal und ändere das Administratorkennwort.

Unter **System → Configuration → Backups** den ersten Zustand sichern. Die [OPNsense-Dokumentation](https://docs.opnsense.org/manual/backups.html) beschreibt den kennwortgeschützten Export. Die Schutzregel gegen Aussperren auf dem Wartungs-LAN bleibt aktiv.

### Dann die ersten beiden VLANs einrichten

1. Unter **Interfaces → Devices → VLAN** den dritten Anschluss als Parent auswählen. VLAN 10 und VLAN 20 erstellen.
2. Unter **Interfaces → Assignments** beide VLANs zuweisen, aktivieren und `MGMT` sowie `HOME` nennen. Trage `192.168.10.1/24` beziehungsweise `192.168.20.1/24` ein. Auf beiden internen Interfaces bleibt das Upstream-Gateway leer.
3. Unter **Firewall → Rules → MGMT** HTTPS vom späteren Adminplatz `192.168.10.10` an die MGMT-Adresse der Firewall erlauben.
4. Über den bisherigen lokalen Zugang des Switches VLAN 10 und 20 anlegen. Port 1 führt beide getaggt. Port 2 erhält ausschließlich VLAN 10 ungetaggt mit PVID 10. Port 3 erhält VLAN 20 ungetaggt mit PVID 20.
5. Erst jetzt die Verwaltung des Switches auf VLAN 10 mit `192.168.10.2/24` und Gateway `192.168.10.1` umstellen. Den Adminplatz mit `192.168.10.10/24` an Port 2 anschließen.

Öffne am Adminplatz in neuen Sitzungen die Verwaltung von Switch und Firewall. Beide müssen erreichbar sein. Speichere die Switchkonfiguration dauerhaft, sobald dieser Test erfolgreich war.

**Typisches Problem** · Der Switch ist erreichbar, die Firewall bleibt unsichtbar. Beide Geräte des ersten Tests kommunizieren direkt in VLAN 10. Die Verbindung zur Firewall benötigt zusätzlich die richtige getaggte Mitgliedschaft auf Port 1. Kontrolliere dort Tag 10 und anschließend den ausgewählten Parent in OPNsense.

Die [VLAN-Anleitung von OPNsense](https://docs.opnsense.org/manual/how-tos/vlan_and_lagg.html) erläutert den Umgang mit ungetaggten Paketen und reinen Trunks.

### Die restlichen Anschlüsse ergänzen

Übernimm nun die vollständige [Port- und Regeltabelle](Nachbau.md#3-adressen-und-ports-planen). Die Ports 4 bis 6 bedienen die Access Points. Port 7 führt später VLAN 10, 30 und 40 getaggt zu Proxmox. Port 8 führt ausschließlich VLAN 70 ungetaggt zum NAS.

Richte DHCP für HOME, IOT und GUEST ein. Prüfe, dass pro Netz genau ein DHCP-Dienst antwortet. Wenn Dnsmasq ausschließlich DHCP übernehmen soll, lässt sich seine DNS-Funktion über den Listen-Port `0` abschalten. Die [Dnsmasq-Dokumentation](https://docs.opnsense.org/manual/dnsmasq.html) beschreibt diese Einstellung.

Verteile die Adresse des neuen DNS-Servers erst nach dessen erfolgreicher Direktprüfung. Bis dahin mit einem ausdrücklich ausgewählten Testresolver arbeiten.

## 4. Proxmox installieren, ohne den Verwaltungsweg zu verlieren

Für die Installation verwende Port 7 vorübergehend als ungetaggten Access-Port in VLAN 10. Das erleichtert die Einrichtung des ersten Verwaltungszugangs.

1. Proxmox VE vom geprüften Installationsmedium starten. Nur die beiden vorgesehenen leeren Laufwerke auswählen und den ZFS-Spiegel einrichten.
2. `pve1.home.arpa` als Hostnamen, `192.168.10.11/24` als Verwaltungsadresse und `192.168.10.1` als Gateway eintragen. Für den ersten Start einen erreichbaren Resolver vorsehen.
3. Nach dem Neustart am Adminplatz `https://192.168.10.11:8006` öffnen. Zertifikat am Host vergleichen und anmelden. Die passenden Paketquellen einrichten und den Host aktualisieren.
4. Am Host die Ausgangslage dokumentieren.

```sh
ip -br link
ip -br address
ip route
zpool status
zfs list
```

Prüfe, welche physische Schnittstelle wirklich angeschlossen ist. Im ZFS-Status müssen beide ausgewählten Laufwerke im Spiegel erscheinen. Bei unerwarteten Speicherfehlern keine Gastinstallation beginnen.

### Die Verwaltung auf das getaggte VLAN verschieben

Öffne die [vollständige Bridge-Konfiguration](docs/proxmox.md#2-den-server-an-den-trunk-anschließen). Sichere die vorhandene Netzkonfiguration vor der Änderung. Arbeite an der lokalen Konsole.

- `vmbr0` wird VLAN-fähig und transportiert die Tags 10, 30 und 40.
- Die Verwaltungsadresse und das einzige Standardgateway wandern auf `vmbr0.10`.
- Port 7 am Switch wechselt von Access 10 auf einen Trunk mit den drei getaggten VLANs.
- `vmbr9` erhält keinen physischen Anschluss, keine Adresse und kein Gateway. Diese Bridge bleibt dem Wiederherstellungsversuch vorbehalten.

Wende die vorbereitete Konfiguration über die Weboberfläche oder bei installiertem ifupdown2 an der Konsole mit `ifreload -a` an. Prüfe anschließend erneut.

```sh
ip -br address
ip route
bridge vlan show
```

Die Adresse `192.168.10.11/24` soll nur an `vmbr0.10` stehen. Vom Adminplatz eine neue Verbindung zum Port 8006 öffnen. Bei einem Fehler die gesicherte Konfiguration an der Hostkonsole wiederherstellen und Port 7 auf Access 10 zurücksetzen.

Das [Netzwerkkapitel von Proxmox](https://github.com/proxmox/pve-docs/blob/master/pve-network.adoc) zeigt die Managementadresse auf einem VLAN einer VLAN-fähigen Linux-Bridge.

## 5. Verwaltung zusätzlich am Gerät absichern

Ein häufig übersehener Punkt ist die direkte Verbindung zwischen Geräten im selben VLAN. Adminplatz, Switch, Access Points und Proxmox liegen gemeinsam in VLAN 10. Eine Verbindung von einem anderen Gerät in diesem VLAN zum Proxmox-Host kann direkt über den Switch laufen. Die Regeln von OPNsense sehen diesen Verkehr nicht.

### Firewall, Switch und Access Points

- Die Webverwaltung von OPNsense nur über die vorgesehenen Verwaltungswege erreichbar machen. Die Bindung an ausgewählte Schnittstellen erst nach erfolgreichem Test beider Zugänge ändern. Die [Systemeinstellungen](https://docs.opnsense.org/manual/settingsmenu.html) beschreiben diese Einschränkung.
- Auf Switch und Access Points die Verwaltungszugriffe nach Möglichkeit auf den Adminplatz begrenzen. Nicht benötigte Dienste und unverschlüsselte Verwaltungsprotokolle deaktivieren.
- Eindeutige Administratorkonten einrichten und für unterstützte Oberflächen einen zweiten Faktor aktivieren. Vor der Umstellung Zeitabgleich und Wiederherstellungszugang prüfen. OPNsense erläutert die [Einrichtung mit TOTP](https://docs.opnsense.org/manual/how-tos/two_factor.html).
- Die ungetaggten Verwaltungsanschlüsse der Access Points physisch schützen. Ungenutzte Switchports deaktivieren.

### Proxmox als Einzelhost

1. Im Rechenzentrum unter **Permissions** ein persönliches Verwaltungskonto anlegen. Für reine Zustandskontrollen reichen entsprechend begrenzte Leserechte. Die administrative Anmeldung und den [zweiten Faktor](https://github.com/proxmox/pve-docs/blob/master/pveum.adoc) vor weiteren Einschränkungen prüfen.
2. An der lokalen Konsole mit `pve-firewall localnet` kontrollieren, welches lokale Netz die klassische Proxmox-Firewall automatisch erkannt hat. Dokumentiere den Wert vor der Änderung.
3. Bei diesem einzelnen Laborhost den Alias `local_network` auf die eigene Hostadresse `192.168.10.11/32` begrenzen. Prüfe die vorhandenen Regeln und das besondere IP-Set `management`. Zusätzliche breite Freigaben können die gewünschte Einschränkung aufheben.
4. Vor der Aktivierung eine eingehende TCP-Freigabe vom Adminplatz `192.168.10.10/32` auf Port 8006 einrichten. SSH auf Port 22 nur bei tatsächlichem Bedarf aus derselben Quelle erlauben. Die ausgehende Kommunikation zu DNS und zum NAS muss erhalten bleiben.
5. Die Eingangsrichtlinie für übrige unerwünschte Verbindungen auf `DROP` setzen und die Firewall auf Datacenter- und Knotenebene kontrolliert aktivieren. Die unabhängige Hostkonsole währenddessen geöffnet halten.

Die [Proxmox-Firewalldokumentation](https://github.com/proxmox/pve-docs/blob/master/pve-firewall.adoc) beschreibt automatische Ausnahmen für Verwaltungs- und Clusterverkehr. Die Einschränkung von `local_network` ist hier für einen einzelnen Laborhost vorgesehen. Für einen Cluster müssen vorab sämtliche benötigten Verbindungen zwischen den Knoten berücksichtigt werden.

**Gegenprobe** · Einen freien Reserveport vorübergehend als Access 10 einrichten. Ein eigenes Testgerät mit der freien Adresse `192.168.10.12/24` anschließen. Von diesem Gerät muss eine neue TCP-Verbindung zu `192.168.10.11:8006` scheitern, während sie vom Adminplatz gelingt. Kontrolliere die Proxmox-Firewall und deren Protokoll. Deaktiviere den Reserveport nach dem Test wieder.

Bei unerwartetem Zugriff keine Abnahme erteilen. Prüfe insbesondere automatisch erkannte lokale Netze, vorhandene Ausnahmen und bereits bestehende Verbindungen.

## 6. DNS, Anwendung und Sicherung vorbereiten

Lege die Gäste nach der [Serveranleitung](docs/proxmox.md) an.

| Gast | Netzadapter | Adresse | Aufgabe |
| --- | --- | --- | --- |
| VM 130 | `vmbr0`, Tag 30 | `192.168.30.53` | DNS-Auflösung |
| CT 140 | `vmbr0`, Tag 40 | `192.168.40.20` | Temporärer Webdienst |
| CT 940 | Später ausschließlich `vmbr9` oder ohne Adapter | Keine erreichbare Laboradresse | Wiederherstellung |

### DNS zuerst direkt prüfen

Richte die VM nach der [Anleitung für AdGuard Home, Unbound und dnscrypt-proxy](https://github.com/Shanomac88/dns-adguard-unbound-dnscrypt-tor/blob/main/Nachbau.md) ein. Erlaube im Resolver auch das Verwaltungsnetz, bevor du den Adminplatz umstellst.

Am Adminplatz eine PowerShell öffnen.

```powershell
Resolve-DnsName status.home.arpa -Type A -Server 192.168.30.53 -DnsOnly
Resolve-DnsName example.org -Type A -Server 192.168.30.53 -DnsOnly
```

Die interne Antwort muss `192.168.40.20` enthalten. Eine erfolgreiche öffentliche Antwort bestätigt zusätzlich den Weg zum vorgeschalteten Resolver. Verteile anschließend `192.168.30.53` über DHCP-Option 6 zunächst nur in HOME. Nach einem neuen Lease erneut ohne explizite Serverangabe prüfen.

### Den Ausgangsstand sichern

Prüfe zuerst die befristete Freigabe vom Adminplatz auf TCP 8080 zum CT gemäß [Regeltabelle](Nachbau.md). Im unprivilegierten CT 140 Python 3 aus der Distribution installieren. Einen eigenen leeren Testordner verwenden.

```sh
mkdir /srv/lab-web
printf 'Stand A\n' > /srv/lab-web/status.txt
sha256sum /srv/lab-web/status.txt
```

Halte den angezeigten SHA-256-Wert getrennt vom Container fest. Binde den NAS-Speicher `nas-lab` nach der [Sicherungsanleitung](docs/proxmox.md#4-vom-zfs-spiegel-zum-getrennten-backup) ein. Prüfe mit `pvesm status`, ob der Speicher aktiv ist und ausreichend Platz besitzt.

Sichere CT 140 im Modus **Stop** auf das NAS. Plane die kurze Unterbrechung ein. Prüfe im Aufgabenprotokoll den erfolgreichen Abschluss und notiere Archivzeit, Dateiname und Größe. Starte den Container bei Bedarf wieder.

Erst nach erfolgreicher Sicherung im Original ändern.

```sh
printf 'Stand B\n' > /srv/lab-web/status.txt
cat /srv/lab-web/status.txt
runuser -u nobody -- python3 -m http.server 8080 --bind 192.168.40.20 --directory /srv/lab-web
```

Das Beispiel startet aus der Root-Konsole des neuen Debian-Gastes den Webdienst als unprivilegierten Benutzer. Prüfe Leserechte am Testordner und an der Datei. Die letzte Zeile lässt den Testdienst im Vordergrund laufen. Halte die Konsole geöffnet. Der kleine [Python-Testserver](https://docs.python.org/3/library/http.server.html) eignet sich für diese isolierte Übung mit künstlichen Daten.

## 7. Die Trennung der Netze nachweisen

Prüfe vor jedem Netzwechsel mit `Get-NetIPConfiguration`, welches Interface aktiv ist. Trenne ungenutzte Verbindungen am Testgerät. Ein gleichzeitig verbundenes Ethernet-Kabel kann den WLAN-Test verfälschen.

| Ausgangspunkt | Ziel | Erwartung |
| --- | --- | --- |
| Adminplatz | Firewall TCP 443, Proxmox TCP 8006 | Erlaubt |
| Adminplatz | `192.168.40.20:8080/status.txt` | `Stand B` |
| HOME | Resolver und öffentliches HTTPS | Erlaubt |
| HOME | Direkter Zugriff auf CT 140, TCP 8080 | Gesperrt |
| GUEST | Resolver und öffentliches HTTPS | Erlaubt |
| GUEST | Firewall-Verwaltung, Proxmox und NAS | Gesperrt |
| IOT | Resolver | Erlaubt |
| IOT | Allgemeines Internet und interne Verwaltung | Gesperrt |
| Proxmox | NAS, TCP 445 | Erlaubt |

Auf dem Gastgerät nacheinander prüfen.

```powershell
Resolve-DnsName status.home.arpa -DnsOnly
Test-NetConnection example.org -Port 443
Test-NetConnection 192.168.10.1 -Port 443
Test-NetConnection 192.168.10.11 -Port 8006
Test-NetConnection 192.168.70.10 -Port 445
```

Ein Gast darf in diesem Beispiel den internen Testnamen auflösen. Daraus entsteht kein Recht, den dahinterliegenden Dienst zu öffnen.

Öffne in OPNsense **Firewall → Log Files → Live View** und filtere nach der Gastadresse. Vergleiche Uhrzeit, Zielport und tatsächlich getroffene Sperrregel. Stelle vorher sicher, dass der Zielservice von der erlaubten Quelle funktioniert. Bei geänderten Regeln können bestehende Verbindungen noch gültige Zustände besitzen. Entferne bei Bedarf nur die eindeutig zugeordneten Testzustände unter **Firewall → Diagnostics → States**. Die [OPNsense-Regeldokumentation](https://docs.opnsense.org/manual/firewall.html) erläutert die Zustandsverwaltung.

Prüfe mit zwei eigenen Geräten zusätzlich die Client-Isolation im Gast-WLAN. Verkehr zwischen Teilnehmern desselben WLANs erreicht die Routing-Firewall unter Umständen gar nicht.

### Vom ersten DHCP-Lease bis zur passenden Firewall-Regel

Nutze einen eigenen Testclient. Wechsle zuerst ins HOME-Netz und danach ins Gast-WLAN. Deaktiviere für diese Messung am Testclient andere aktive Netzwerkpfade wie ein zweites WLAN, ein Netzwerkkabel oder ein VPN. Dadurch wird klar, welche Verbindung du gerade beobachtest. Lass Wartungszugang und Konsolenverbindung zu Firewall und Proxmox verfügbar.

```mermaid
flowchart LR
  C[Testclient] --> A[Access-Port oder Gast-SSID]
  A --> T[Switch: VLAN 20 oder 60]
  T --> F[OPNsense: Eingang am Quell-VLAN]
  F -->|DNS zu Port 53| D[DNS-Gast: VLAN 30]
  F -->|Web nach außen| W[Öffentliches Testziel]
  F -->|Verwaltung gesperrt| X[Proxmox: VLAN 10]
```

*Die Zeichnung zeigt vier getrennte Prüfpunkte. Das Gastgerät verwendet im öffentlichen Plan VLAN 60. Die DNS-Abfrage geht zum vorgesehenen Resolver und der Webverkehr zu einem anderen Ziel.*

**1. Prüfe Adresse und Gateway.** Öffne am Windows-Testclient PowerShell und lies die aktive Konfiguration aus.

```powershell
Get-NetIPConfiguration |
    Select-Object InterfaceAlias, IPv4Address, IPv4DefaultGateway, DNSServer
```

Im öffentlichen Plan erhältst du in HOME eine Adresse aus `192.168.20.100–199` mit Gateway `192.168.20.1`. Im Gast-WLAN ist es `192.168.60.100–199` mit Gateway `192.168.60.1`. Bei einer Adresse aus einem anderen Bereich prüfe zuerst SSID-Zuordnung, PVID oder Port-Tag. Bei `169.254.x.x` kontrolliere, ob DHCP auf dem erwarteten Segment erreichbar ist. Prüfe DNS erst nach einem passenden Lease.

**2. Prüfe die DNS-Abfrage auf zwei Wegen.** Führe erst die direkte Abfrage an den Resolver und danach die normale Clientabfrage aus. Verwende den Testnamen, den du beim DNS-Aufbau angelegt hast.

```powershell
Resolve-DnsName status.home.arpa -Server 192.168.30.53 -Type A -DnsOnly
nslookup status.home.arpa
```

Für `status.home.arpa` soll die Testadresse aus der DNS-Anleitung kommen. Falls nur die direkte Abfrage klappt, prüfe DHCP-Option 6, die DNS-Server des aktiven Adapters und einen eventuell noch gültigen alten Lease. Wenn beide Abfragen scheitern, prüfe die Freigabe am **Quellinterface** und anschließend den Dienst im DNS-Gast.

**3. Vergleiche erlaubt und gesperrt.** Öffne am Gastgerät eine öffentliche Website. Prüfe separat, ob dieselbe Gastquelle den Proxmox-Port erreicht. Führe die Kontrolle zum Proxmox-Port auch vom dafür vorgesehenen Adminrechner aus.

```powershell
Test-NetConnection 192.168.10.11 -Port 8006
```

Im Gastnetz ist `TcpTestSucceeded: False` vorgesehen, vom Adminplatz `True`. Sind beide Verbindungen fehlgeschlagen, prüfe zunächst die Proxmox-Konsole und den Verwaltungsport. Der positive Test zeigt, dass der Zielservice zum Zeitpunkt der Gegenprobe erreichbar ist. Danach die neue Gastverbindung anhand von Quelladresse, Zieladresse und Port im Live-Protokoll von OPNsense suchen.

**4. Isoliere Fehler am Proxmox-Trunk.** Wenn ein DNS-Gast keine Verbindung erhält, kontrolliere an der Proxmox-Konsole die Bridge und das Gast-Tag. Im Beispiel ist der DNS-Gast eine VM mit ID `130`. Falls du eine andere ID oder einen Container verwendet hast, ersetze die ID und nutze `pct config` für den Container.

```sh
bridge vlan show
qm config 130 | grep '^net[0-9]'
```

Beim öffentlichen Beispiel soll die Netzkarte des DNS-Gasts an `vmbr0` mit `tag=30` hängen. Gleiche mit dem tatsächlichen Uplink-Port und dessen erlaubten Tags am Switch ab. Im Gast bleibt die Schnittstelle dabei ungetaggt. Stimmen die Einträge, prüfe als Nächstes das Gateway und den Dienst am Gast. Die Referenz zum VLAN-Tag am virtuellen Adapter steht im [Proxmox-Netzwerkkapitel](https://pve.proxmox.com/pve-docs/chapter-sysadmin.html#sysadmin_network_configuration).

## 8. Einen Dienstausfall messen

Dieser Versuch stoppt ausschließlich den temporären Webdienst. DNS-VM, Container, Firewall und Switch bleiben eingeschaltet. Ziel ist eine nachvollziehbare Zeitmessung aus Sicht des Adminplatzes.

### Vorbereitung

Öffne am Adminplatz zwei PowerShell-Fenster und die Proxmox-Konsole des Containers. Im ersten Fenster kontrollieren.

```powershell
curl.exe --noproxy "*" http://192.168.40.20:8080/status.txt
Resolve-DnsName status.home.arpa -Server 192.168.30.53 -DnsOnly
Test-NetConnection 192.168.10.11 -Port 8006
```

Die Datei muss `Stand B` liefern. Die Namensauflösung und der Verwaltungszugang müssen funktionieren. Bei einer Abweichung die Messung verschieben.

### Messreihe starten

Der folgende Block führt 60 einzelne HTTP-Anfragen durch. Er prüft den erwarteten Inhalt und den HTTP-Status. Die Zieladresse ist bewusst eine IP-Adresse, damit ein DNS-Fehler das Messergebnis des Webdienstes nicht verfälscht.

```powershell
$uhr = [Diagnostics.Stopwatch]::StartNew()
$url = 'http://192.168.40.20:8080/status.txt'

$proben = foreach ($nr in 1..60) {
    $start = $uhr.ElapsedMilliseconds
    $antwort = @(curl.exe --noproxy '*' -s --connect-timeout 1 --max-time 2 -w '|%{http_code}' $url)
    $rc = $LASTEXITCODE
    $ende = $uhr.ElapsedMilliseconds
    $ok = ($rc -eq 0 -and ($antwort -join '') -ceq 'Stand B|200')

    $zeile = [pscustomobject]@{
        Nr = $nr
        StartMs = $start
        EndeMs = $ende
        Curl = $rc
        OK = $ok
    }

    Write-Host "$nr  $ende ms  curl=$rc  OK=$ok"
    $zeile
    Start-Sleep -Seconds 1
}

$proben | Format-Table -AutoSize
```

Die [curl-Dokumentation](https://curl.se/docs/manpage.html) beschreibt Zeitlimits und die Ausgabe des HTTP-Status. Die Messung dauert wegen der Antwortzeiten gegebenenfalls länger als eine Minute.

1. Warte mindestens fünf erfolgreiche Anfragen ab.
2. Beende in der Container-Konsole ausschließlich den zuvor gestarteten Python-Prozess mit **Strg+C**.
3. Beobachte mindestens drei fehlgeschlagene Anfragen.
4. Prüfe im zweiten PowerShell-Fenster erneut die DNS-Auflösung und den Proxmox-Zugang. Beide sollen weiter funktionieren.
5. Starte im Container denselben Python-Befehl erneut. Warte auf mindestens drei aufeinanderfolgende erfolgreiche Anfragen.
6. Lass die Messreihe vollständig durchlaufen und prüfe die Tabelle.

### Die Messung auswerten

```powershell
$proben | Where-Object { -not $_.OK }
```

Notiere den Endzeitpunkt der letzten erfolgreichen Anfrage vor der Störung und den Endzeitpunkt der ersten wieder erfolgreichen Anfrage. Ziehe den ersten Wert vom zweiten ab und teile durch 1000.

**Rechenbeispiel mit künstlichen Werten** · Die letzte erfolgreiche Antwort endet nach 5.040 ms. Die erste wieder erfolgreiche Antwort endet nach 17.320 ms. Zwischen diesen beiden beobachteten Erfolgen liegen 12,28 Sekunden.

Die tatsächliche Unterbrechung kann kürzer sein. Zwischen den Anfragen liegen Pausen und einzelne Anfragen können bis zum Zeitlimit laufen. Die Messreihe zeigt außerdem, ob der Webserver zwar erreichbar ist, aber eine veraltete oder falsche Datei ausliefert. Auch dieser Fall wird als Fehler gewertet.

## 9. Die ältere Dateiversion isoliert zurückholen

Nach dem Wiederanlauf liefert das Original weiterhin `Stand B`. Jetzt soll ausschließlich die Sicherung den früheren Inhalt `Stand A` zurückbringen.

1. Kontrolliere im Proxmox-Storage die Archivzeit von CT 140. Prüfe den freien lokalen Speicher und die Verfügbarkeit der vorgesehenen ID 940.
2. Starte die Zeitmessung für die Wiederherstellung. Wähle das passende Archiv und **Restore**. Verwende einen neuen lokalen Gast mit der freien ID. Automatischen Start deaktivieren.
3. Kontrolliere vor dem ersten Start der Kopie sämtliche Netzwerkadapter. Entferne sie oder ordne sie ausschließlich `vmbr9` zu. Die Bridge darf keinen Uplink und keinen Zugang zum normalen Netz besitzen.
4. Prüfe externe Mounts, eingebundene Hostverzeichnisse und Geräte. Die [Proxmox-Sicherungsdokumentation](https://github.com/proxmox/pve-docs/blob/master/vzdump.adoc) erklärt, welche zusätzlichen Volumes gesichert werden. Bind-Mounts und Geräteeinbindungen benötigen eine gesonderte Betrachtung.
5. Starte die isolierte Kopie und öffne ihre Proxmox-Konsole.

```sh
ip -br address
ip route
cat /srv/lab-web/status.txt
sha256sum /srv/lab-web/status.txt
```

Der Inhalt muss `Stand A` entsprechen. Vergleiche den SHA-256-Wert mit der vor der Sicherung notierten Referenz. Prüfe gleichzeitig vom Adminplatz, dass der ursprüngliche Webdienst weiterhin `Stand B` liefert.

Stoppe die Zeitmessung nach dem erfolgreichen Vergleich. Halte die Zeit für die Wiederherstellung und das Alter der verwendeten Sicherung getrennt fest.

| Größe | Was gemessen wird |
| --- | --- |
| Beobachtete Dienstunterbrechung | Zeit zwischen den erfolgreichen HTTP-Proben |
| Wiederherstellungsdauer | Start des Restores bis zum bestätigten Dateiinhalt |
| Alter der Sicherung | Zeit zwischen Archivstand und angenommenem Schaden |
| Datenintegrität | Vergleich von Dateiinhalt und Referenzprüfsumme |

Ein erfolgreicher Dateitest belegt die Wiederherstellbarkeit dieser Datei aus diesem Archiv. Für Datenbanken, DNS und weitere Anwendungen werden eigene Funktionsprüfungen benötigt. Die [Restore-Prüfliste](docs/restore.md) hilft bei der Dokumentation.

## 10. Fehlerbilder aus dem Betrieb einordnen

| Beobachtung | Wahrscheinlicher Bereich | Nächster konkreter Prüfschritt |
| --- | --- | --- |
| Der PC erhält eine Adresse aus dem falschen Netz | VLAN oder DHCP | PVID und ausgehende Mitgliedschaft am betreffenden Port vergleichen |
| WLAN funktioniert, der Gast erreicht aber die Verwaltung | SSID-Zuordnung oder Regeln | Tatsächliche Clientadresse und die erste passende Firewall-Regel kontrollieren |
| Proxmox ist direkt nach dem Trunkwechsel verschwunden | Management-VLAN | An der Konsole `ip -br address` und `bridge vlan show` prüfen |
| DNS antwortet intern, öffentliche Namen fehlen | Weiterleitung oder Internetzugriff | Unbound und den vorgeschalteten Resolver einzeln prüfen |
| Nach einer Sperrregel funktioniert eine alte Sitzung weiter | Zustandsverwaltung | Neue Verbindung herstellen und den passenden Zustand kontrollieren |
| Das NAS ist erreichbar, das Backup scheitert | SMB oder Speicherplatz | Freigaberechte, `pvesm status` und Aufgabenprotokoll vergleichen |
| Der wiederhergestellte Container startet, Daten fehlen | Sicherungsumfang | Gesicherte Volumes, Bind-Mounts und das gewählte Archiv prüfen |
| Mehrere Geräte verlieren gleichzeitig die Verbindung | Gemeinsamer Netzweg | Linkmeldungen, Gateway-Monitoring und DHCP-Zeitpunkte zusammenführen |

Im früheren Dual-WAN-Aufbau habe ich bei sporadischen Verbindungsproblemen auch die Netzwerktreiber untersucht. Ein Gateway-Alarm allein reicht zur Ursachenbestimmung nicht aus. Die [dokumentierte Fehleranalyse](docs/opnsense.md) zeigt den Zusammenhang. Der [separate Dual-WAN-Versuch](docs/dual-wan.md) erweitert den hier beschriebenen Aufbau um einen zweiten Uplink.

<a name="abnahme"></a>

## 11. Abnahme und Rückbau

Trage nur tatsächlich beobachtete Ergebnisse ein. Bei einem fehlgeschlagenen Test dokumentiere die Abweichung vor der Korrektur und wiederhole anschließend denselben Versuch.

| Prüfung | Soll | Ist / Zeitpunkt |
| --- | --- | --- |
| Wartungszugang | Direkter Zugriff auf OPNsense möglich | Offen |
| Verwaltung | Adminplatz erreicht Firewall, Switch und Proxmox | Offen |
| Zweites MGMT-Gerät | Kein Zugriff auf die Proxmox-Verwaltung | Offen |
| Privates Netz | Passendes Lease, DNS und HTTPS | Offen |
| Gast-WLAN | Web erlaubt, Verwaltung und NAS gesperrt | Offen |
| IoT | Nur vorgesehene Dienste erreichbar | Offen |
| NAS | Backup von CT 140 erfolgreich und lesbar | Offen |
| Ausfallversuch | HTTP-Unterbrechung erfasst, DNS läuft weiter | Offen |
| Wiederanlauf | Drei erfolgreiche Antworten mit Stand B | Offen |
| Wiederherstellung | Isolierte Kopie zeigt Stand A und richtige Prüfsumme | Offen |
| Original | Unverändert Stand B | Offen |
| Abschluss | Temporäre Zugänge und Testprozesse entfernt | Offen |

### Das Labor geordnet beenden

1. Die isolierte Kopie stoppen. Gast-ID und Originalzustand kontrollieren. Ausschließlich die entbehrliche Testkopie nach abgeschlossener Auswertung entfernen.
2. Den temporären Python-Webserver beenden und die nur dafür eingerichtete Freigabe auf TCP 8080 zurücknehmen.
3. Zusätzliche Testports deaktivieren und vorübergehende Paketquellenfreigaben entfernen.
4. Falls der DNS-Gast abgeschaltet werden soll, zuerst die vorherige DHCP-Option 6 wiederherstellen. Leases erneuern und die Namensauflösung kontrollieren.
5. Die geprüften Zustände von Firewall, Switch und Access Points erneut geschützt sichern. Die Sicherung des Containers und sein Prüfprotokoll getrennt aufbewahren.
6. Bei einem weiterbetriebenen Heimnetz die nächste Sicherungsprüfung einplanen und nach größeren Änderungen die betroffenen Negativtests wiederholen.

[Zurück zur Übersicht](README.md) · [Portplan und Regeln](Nachbau.md) · [Weiter zum internen HTTPS-Dienst](docs/haproxy.md)
