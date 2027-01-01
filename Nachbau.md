# Heimnetz mit OPNsense, VLANs und WLAN aufbauen

**Ziel** · Ein Laptop erhält am Kabel und über WLAN eine Adresse aus dem richtigen Netz, nutzt einen zentralen DNS-Server und erreicht nur die freigegebenen Dienste. Ein Gast kann surfen, aber weder die Firewall verwalten noch das NAS erreichen.

**Praxis und Beispiel** · Mein dokumentierter Aufbau verbindet ein Glasfasermodem mit einer separaten OPNsense-Firewall, einem verwalteten Switch, drei Access Points, Proxmox-Hosts und einem NAS. Der letzte dokumentierte Stand zeigt einen aktiven Internetanschluss. [Dual-WAN](docs/opnsense.md) ist eine frühere Fehleranalyse. Der folgende Bauplan vereinfacht das Netz. Sämtliche Nummern, Ports, Namen und Adressen sind neu gewählt. Testnetz und DMZ bleiben zunächst leer.

[Übersicht](README.md) · [Portplan](Heimnetz.svg) · [Server einrichten](docs/proxmox.md) · [Abnahme](#7-abnahme-am-testclient)

## 1. Den Weg einer Anfrage verstehen

```mermaid
flowchart TB
    M[Glasfasermodem oder Laborrouter] -->|WAN| F[OPNsense]
    A[Wartungslaptop] ---|separates LAN| F
    F ---|802.1Q| S[Managed Switch]
    S ---|VLAN 10| W[Adminplatz]
    S ---|VLAN 20| C[PC]
    S ---|WLAN und Verwaltung| AP[Drei Access Points]
    S ---|VLAN 70| N[NAS]
    S ---|Trunk| P[Proxmox VE]
    P ---|VLAN 30| D[DNS]
    P ---|VLAN 40| L[Anwendungen]
    AP --- H[Privat]
    AP --- I[IoT]
    AP --- G[Gast]
```

Ein Laptop im privaten WLAN sendet eine DNS-Anfrage. Der Access Point ordnet sie VLAN 20 zu. Der Switch transportiert sie zur Firewall. Dort entscheidet eine Regel auf **HOME**, ob sie in VLAN 30 zum DNS-Server darf. Der Rückweg gehört zur bereits erlaubten Verbindung. Beim anschließenden Webseitenaufruf greift eine eigene Regel. Geräte im selben VLAN können direkt miteinander sprechen. Für die Trennung zweier Gäste am gleichen WLAN braucht man zusätzlich Client-Isolation.

## 2. Klein anfangen und einen Rückweg behalten

- Für den Einstieg genügen eine Test-Firewall mit drei Netzwerkanschlüssen, ein 802.1Q-Switch, ein Laptop, ein Testclient und eine VM für DNS. Ein VLAN-fähiger Access Point genügt für alle drei WLANs. Die beiden weiteren erweitern die Abdeckung.
- Ohne freie Hardware kann man drei getrennte virtuelle Netze für WAN, Wartung und den VLAN-Trunk verwenden. Der virtuelle Switch muss die vorgesehenen Tags durchreichen. Kein Test-DHCP darf das bestehende Heimnetz erreichen.
- Mit einem ungenutzten Switch beginnen. OPNsense auf einem leeren Testgerät installieren, per Konsole die Anschlüsse anhand ihrer Beschriftung zuordnen und das Administratorkennwort ändern. Nur den WAN-Port mit einem Labor-Uplink verbinden. Für normales Ethernet hinter einem Router WAN auf DHCPv4 stellen. Bei einem echten Provider dessen Zugangsdaten, VLAN- und Modemvorgaben separat klären.
- Das eigene LAN als Wartungsnetz auf `192.168.250.1/24` setzen. Laptop direkt anschließen, `192.168.250.2/24` statisch zuweisen, WLAN am Laptop trennen. Die Weboberfläche über HTTPS aufrufen und das Zertifikat am Gerät abgleichen. Diese Verbindung bis zur Endabnahme behalten. Die Schutzregel gegen Aussperren auf LAN aktiv lassen.
- WAN, Wartung, Unternehmens-VPN und Labornetze dürfen sich nicht überschneiden. Die gesamte Übung verwendet IPv4. Für die Test-VLANs IPv6-Konfiguration, DHCPv6 und Router Advertisements deaktiviert lassen, keine IPv6-Freigaben setzen. Für Dual Stack die Regeln und Negativtests gesondert nachbilden.
- Unter **System → Configuration → Backups** einen geschützten Export ablegen. Switch- und AP-Konfiguration separat sichern. Vor jedem nächsten Abschnitt die zuletzt funktionierende Konfiguration markieren. Exporte enthalten vertrauliche Werte.

## 3. Adressen und Ports planen

Für VLAN `N` gilt `192.168.N.0/24`. Die Firewall bekommt jeweils `.1`. In dieser Tabelle ist `.53` in VLAN 30 also `192.168.30.53`. Die statischen Adressen bleiben außerhalb der DHCP-Bereiche.

| VLAN | Name | Feste Ziele | DHCP-Bereich | Aufgabe |
| ---: | --- | --- | --- | --- |
| 10 | MGMT | Switch .2, APs .3–.5, Admin .10, Proxmox .11 | keiner | Verwaltung |
| 20 | HOME | optionaler Testclient .25 | .100–.199 | private Geräte |
| 30 | DNS | Resolver .53 | keiner | Namensauflösung |
| 40 | APPS | Testdienst .20, Mail-Labor .25 | keiner | Server und Container |
| 50 | IOT | bei Bedarf reservieren | .100–.199 | vernetzte Geräte |
| 60 | GUEST | – | .100–.199 | Besucher |
| 70 | STORAGE | NAS .10 | keiner | Sicherungen |
| 80 | TEST | – | keiner | isolierte Versuche |
| 90 | DMZ | – | keiner | reserviert, ohne Freigaben |

Ein **Access-Port** ordnet unmarkierte Pakete genau einem VLAN zu. Die **PVID** legt dabei das VLAN für eingehende unmarkierte Pakete fest. Die ausgehende Mitgliedschaft muss ebenfalls stimmen. Ein **Trunk** transportiert mehrere VLANs mit Tags.

| Switchport | Anschluss | Ungetaggt / PVID | Getaggt zulassen |
| --- | --- | --- | --- |
| 1 | OPNsense, dritter Anschluss | keine | 10, 20, 30, 40, 50, 60, 70 |
| 2 | Adminplatz | 10 | keine |
| 3 | Test-PC | 20 | keine |
| 4–6 | AP 1–3 | 10 | 20, 50, 60 |
| 7 | Proxmox | keine | 10, 30, 40 |
| 8 | NAS | 70 | keine |
| 9–12 | Reserve | deaktiviert | keine |

Akzeptiert der Switch auf reinen Trunks keine leere PVID, **je Port** ein eigenes ungenutztes VLAN ohne Gateway, weitere Mitglieder oder Dienste wählen, etwa 998 und 999. Wenn möglich ausschließlich markierte Eingänge erlauben. Auf Access-Ports fremde Tags verwerfen. Ein AP mit ungetaggter Verwaltung braucht einen physisch geschützten Anschluss. Die AP-Kabel bieten sonst direkten Zugang zum Verwaltungsnetz.

## 4. Firewall und Switch in Betrieb nehmen

1. **Trunk vorbereiten.** In OPNsense unter **Interfaces → Devices → VLAN** den dritten physischen Anschluss als Parent wählen. Den Parent ohne eigene IP und ohne ungetaggtes LAN lassen. Zuerst Tag 10 und 20 anlegen. Unter **Interfaces → Assignments** zuordnen, als MGMT und HOME benennen, aktivieren und jeweils die statische IPv4-Adresse aus der Tabelle mit Präfix 24 setzen. Kein Upstream-Gateway auf diesen internen Interfaces wählen.
2. **Verwaltung erlauben.** Auf MGMT eine IPv4-Pass-Regel von `192.168.10.10` an die MGMT-Adresse der Firewall, TCP 443, anlegen. Prüfen, dass die Weboberfläche auf MGMT und dem Wartungs-LAN lauscht. WAN-Verwaltung bleibt gesperrt.
3. **Switch einrichten.** Über seinen bisherigen lokalen Verwaltungszugang VLAN 10 und 20 anlegen. Erst Port 2 und den Uplink 1 konfigurieren, dann Switch-Verwaltungs-VLAN auf 10 setzen, Adresse `192.168.10.2/24` und Gateway `192.168.10.1`. Eine Konsole oder einen Rücksetztimer verfügbar halten. Erst nach erneutem Login dauerhaft speichern.
4. **Prüfpunkt.** Adminplatz an Port 2 auf `192.168.10.10/24` mit Gateway `192.168.10.1` setzen. Sowohl Switch als auch Firewall über HTTPS öffnen. Ist nur der Switch erreichbar, Tag 10 auf Port 1 und den VLAN-Parent prüfen. Die Wartungsverbindung bleibt verfügbar.
5. Nun VLANs 30 bis 70 gemäß Tabelle ergänzen. Ports 3 bis 8 nach Bedarf konfigurieren. VLAN 80 und 90 erst bei einem konkreten Test zuweisen. Keine zweite Verbindung zwischen Switch und Firewall stecken.
6. **DHCP.** Unter **Services → Dnsmasq DNS & DHCP** HOME, IOT und GUEST auswählen, je einen IPv4-Bereich gemäß Tabelle anlegen. Nur einen DHCP-Server pro Segment betreiben. Bei separatem Resolver den DNS-Listen-Port von Dnsmasq auf `0` setzen. Pro Bereich Router (Option 3) auf das jeweilige Gateway setzen. Die neue DNS-Adresse erst in Abschnitt 6 per Option 6 verteilen. Bis dahin mit expliziter Serveradresse testen. Prüfen, ob die automatischen DHCP-Regeln aktiv sind. Änderungen anwenden und am PC das Kabel neu verbinden.

Der PC an Port 3 muss jetzt eine Adresse aus VLAN 20 und das Gateway `192.168.20.1` erhalten. Die Namensauflösung funktioniert erst nach Einrichtung des Resolvers und der Regeln.

## 5. Die Zugriffe ausdrücklich festlegen

Unter **Firewall → Aliases** die Hosts `ADMIN_PC`, `PVE`, `DNS_LAB` und `NAS_LAB` aus der Tabelle anlegen. Für `NICHT_INTERNET` alle lokalen, vorgelagerten und VPN-Netze einschließlich Wartung, private IPv4-Bereiche, Loopback, Link-Local, geteilten Adressraum und Multicast aufnehmen. Ergänze eigene intern geroutete öffentliche Netze. Für den Webzugriff nur Ziele außerhalb dieses Alias zulassen. Zugriffe auf **This Firewall** zusätzlich vorher sperren.

Unter **Firewall → Rules** immer das Interface wählen, auf dem die Anfrage eintrifft. Die Zeilen für jedes Netz von oben nach unten umsetzen, Quellport beliebig, Zielports wie angegeben. Normale Regeln mit Standardgateway belassen. Keine übergeordneten Freigaben aus Floating- oder Gruppenregeln übernehmen.

| Eingang | Quelle | Ziel und Dienst | Aktion |
| --- | --- | --- | --- |
| MGMT | ADMIN_PC | MGMT-Adresse TCP 443 | erlauben |
| MGMT | ADMIN_PC | DNS_LAB TCP 22 für Verwaltung, APPS-Testhost TCP 8080 | jeweils erlauben |
| MGMT | PVE | NAS_LAB TCP 445 | erlauben |
| MGMT, HOME, IOT, GUEST, APPS | jeweils eigenes Netz | DNS_LAB UDP und TCP 53 | je Netz erlauben |
| DNS | DNS_LAB | gewählte Bootstrap-Ziele (Port 53), Resolverlisten und DoH-Ziele (HTTPS) | nur erforderliche Dienste erlauben |
| HOME, GUEST, IOT, APPS, MGMT, DNS | eigenes Netz | This Firewall, danach NICHT_INTERNET | nach den Ausnahmen sperren und protokollieren |
| HOME, GUEST | eigenes Netz | externe Ziele TCP 80, 443 | erlauben |
| alle | übrige Verbindungen | beliebig | Standardsperre, für Tests gezielt protokollieren |

Für Gerätezeit bei Bedarf UDP 123 zu einem festgelegten Zeitserver **vor** der Sperre erlauben. Für die Paketinstallation und den einmaligen Abruf des AdGuard-Images vorübergehend nur die betroffenen Laborhosts zu den erforderlichen Paketquellen und zur Container-Registry freischalten. Danach wieder schließen. DNS-Installation vor der Umstellung über einen bekannten temporären Resolver ermöglichen. In OPNsense die automatischen ausgehenden NAT-Regeln für die vorgesehenen Internetnetze prüfen. Es sind keine eingehenden Portweiterleitungen nötig.

**Grenzen der Regeln** · MGMT-Teilnehmer erreichen einander direkt. Proxmox, Switch und APs deshalb zusätzlich auf dem jeweiligen Gerät auf den Adminplatz einschränken. Der Zugriff auf externes DNS über Port 53 ist gesperrt. DNS über HTTPS kann weiterhin über 443 laufen. IoT bleibt ohne Internet, bis ein tatsächlich benötigtes Ziel dokumentiert ist.

## 6. Server, WLAN und Dienste anschließen

1. [Proxmox, Sicherung und Wiederherstellung](docs/proxmox.md) umsetzen. Die VM für DNS trägt am virtuellen Adapter Tag 30. Dem Gast selbst einen normalen ungetaggten Adapter präsentieren. Alternativ einen separaten DNS-Rechner über einen Access-Port in VLAN 30 anschließen.
2. Den [DNS-Server einrichten](https://github.com/Shanomac88/dns-adguard-unbound-dnscrypt-tor/blob/main/Nachbau.md). Adresse `192.168.30.53/24`, Gateway `192.168.30.1`. Erlaubte Clientnetze im Resolver und an der Firewall abgleichen. Nach erfolgreicher Direktprüfung am Testclient im HOME-Netz zuerst nur dort DHCP-Option 6 auf `192.168.30.53` setzen. Lease erneuern und `nslookup status.home.arpa` ohne Serverangabe prüfen. Vor der Umstellung von IOT und GUEST die zugelassenen Quellnetze im Resolver erweitern, aus jedem Netz direkt testen und die Leases einzeln erneuern. Für statisch konfigurierte Geräte den DNS-Eintrag am Gerät setzen.
3. AP 1 an Port 4 anschließen. Für die lokale Variante ungetaggte Verwaltung wählen, statisch `192.168.10.3/24` und Gateway `192.168.10.1`. Drei SSIDs einrichten, jeweils mit eigenem sicheren Schlüssel, WPA3 wenn unterstützt, sonst WPA2-AES. WPS ausschalten. **Privat → 20**, **Geräte → 50**, **Gast → 60** als getaggte SSIDs. Im Gast-WLAN Client-Isolation einschalten.
4. Mit einem Testgerät jede SSID einzeln prüfen. Danach dieselben SSIDs und VLANs mit eigenen Verwaltungsadressen auf AP 2 und 3 übernehmen. Kanalwahl nach Messung am Standort vornehmen. Bei Cloud-Verwaltung vorab die vom Hersteller verlangten ausgehenden Ziele für die APs freigeben. Dieses Beispiel setzt lokal verwaltbare APs voraus.
5. Erst nach der Abnahme [HAProxy](docs/haproxy.md), [Fernzugriff](docs/fernzugriff.md), [Mailserver](docs/mailcow.md) oder einen [zweiten Uplink](docs/dual-wan.md) ergänzen. Jede Erweiterung erhält eigene eng begrenzte Regeln.

## 7. Abnahme am Testclient

Unter Windows eine PowerShell öffnen. Zu jedem Versuch Uhrzeit, Schnittstelle, erwartetes und beobachtetes Ergebnis notieren. Vor einem Wechsel Kabel oder WLAN trennen, damit nur ein Weg aktiv ist.

```powershell
Get-NetIPConfiguration
Resolve-DnsName example.org -Server 192.168.30.53 -DnsOnly
Resolve-DnsName example.org -DnsOnly
Test-NetConnection example.org -Port 443
Test-NetConnection 192.168.10.1 -Port 443
Test-NetConnection 192.168.70.10 -Port 445
```

| Ort | Erwartung | Falls es abweicht |
| --- | --- | --- |
| Port 3 oder Privat | .20er Netz, beide DNS-Tests und HTTPS erfolgreich | Lease, Option 6, Resolverprotokoll |
| Gast | .60er Netz, DNS und Web funktionieren, beide internen TCP-Tests scheitern | VLAN der SSID, Reihenfolge und Treffer im Firewall-Live-Log |
| Geräte | .50er Netz, DNS funktioniert, allgemeines Web gesperrt | unerwünschte Freigaben prüfen |
| Adminplatz | Firewall über 443 erreichbar | Adresse des Adminplatzes, Webdienst, Tag 10 |
| Proxmox | NAS-Freigabe erreichbar, Testarchiv lesbar | SMB-Berechtigung, Gateway am NAS und Regel auf MGMT |

Eine Zeitüberschreitung allein belegt keine wirksame Sperre. Dasselbe Ziel zuerst von einem erlaubten Gerät erreichen und anschließend für den abgewiesenen Versuch im **Live View** Quelle, Ziel, Port und Regel vergleichen. Ein fehlgeschlagener Ping sagt wenig über einen HTTPS-Dienst aus.

**Rückbau** · Bei Ausfall des Verwaltungswegs über das separate LAN oder die Konsole zurückkehren. Die letzte Änderung an Portprofil oder VLAN rückgängig machen, gegebenenfalls den gesicherten Stand auf dem Testgerät wiederherstellen. Vor Abschalten des DNS-Servers die ursprüngliche DHCP-Option wiederherstellen und die Leases erneuern. Testfreigaben entfernen, erst dann Laborports deaktivieren.

## Herstellerunterlagen

[OPNsense VLANs](https://docs.opnsense.org/manual/how-tos/vlan_and_lagg.html) · [Firewall und Regelreihenfolge](https://docs.opnsense.org/manual/firewall.html) · [Dnsmasq](https://docs.opnsense.org/manual/dnsmasq.html) · [Zyxel zu PVID und Porttypen](https://mysupport.zyxel.com/hc/en-us/articles/4761334202002-Nebula-VLAN-Trunk-Access-PVID-explained)
