# Proxmox VE einrichten und eine Sicherung zurückspielen

[Zum Netzplan](../Nachbau.md) · [Prüfprotokoll für Restores](restore.md)

**Ergebnis** · Eine VM und ein Linux-Container laufen getrennt. Das NAS nimmt Sicherungen an. Eine wiederhergestellte Kopie liefert die richtige Version einer Testdatei, auch wenn der Originalgast inzwischen geändert wurde.

Ich betreibe virtuelle Maschinen und LXC-Container mit lokalem ZFS-Speicher und einem NAS über SMB. Die folgenden IDs, Größen und Zuordnungen bilden ein Beispiel für einen einzelnen Laborhost. Die Anleitung beschreibt einen geplanten Testlauf.

## 1. Host und Speichermedien auswählen

- x86-64-Rechner mit aktivierter Hardwarevirtualisierung, lokaler Konsole, ausreichend RAM für Host und Gäste, zwei leeren gleich großen Laufwerken für den Spiegel und separatem SMB-Ziel. Für diese beiden kleinen Gäste sind 16 GiB RAM ein sinnvoller Startwert. Mailserver und Windows-Lab zusätzlich dimensionieren.
- Aktuelles Proxmox-VE-ISO vom Hersteller beziehen und Prüfsumme abgleichen. Nur auf eindeutig identifizierten, entbehrlichen Datenträgern installieren. Das Installationsprogramm überschreibt die ausgewählten Laufwerke. Weitere Datenträger abklemmen.
- Für den ersten Start Switchport 7 vorübergehend als Access-Port in VLAN 10 setzen. Im Installer **ZFS RAID1** und die beiden leeren Laufwerke wählen. Bei nur einem Testlaufwerk ein Einzelplatten-Layout auswählen und die Spiegelprüfung weglassen.
- Hostname `pve1.home.arpa`, Adresse `192.168.10.11/24`, Gateway `192.168.10.1`. Vorab einen temporären erreichbaren DNS-Server und passenden Namenseintrag einplanen. Den späteren DNS-Gast erst nach erfolgreichem Test als Resolver eintragen. Das Management muss auch beim Ausfall dieser VM per IP und Konsole erreichbar bleiben.
- Vom Adminplatz `https://192.168.10.11:8006` öffnen, Zertifikat am Host vergleichen und anmelden. Passendes Update-Repository auswählen, Updates einspielen und den erforderlichen Neustart vor den Gästen durchführen.

## 2. Den Server an den Trunk anschließen

Vor Ort an der Konsole `ip -br link` und `cat /etc/network/interfaces` ansehen. Eine Kopie der Ausgangskonfiguration anlegen. Das folgende Beispiel setzt eine **frische Einzelinstallation** voraus. `eno1` durch den ermittelten Namen ersetzen. Bestehende Zusatzzeilen und Includes erhalten.

```text
auto eno1
iface eno1 inet manual

auto vmbr0
iface vmbr0 inet manual
    bridge-ports eno1
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 10 30 40

auto vmbr0.10
iface vmbr0.10 inet static
    address 192.168.10.11/24
    gateway 192.168.10.1
```

1. Im Bereich **Knoten → System → Netzwerk** die Linux-Bridge `vmbr0` VLAN-fähig machen, Managementadresse und einziges Standardgateway auf das Linux-VLAN `vmbr0.10` verschieben. Alternativ die Datei lokal wie gezeigt anpassen. Nur eine der beiden Methoden verwenden.
2. Port 7 auf **10, 30, 40 getaggt** stellen. Während des Wechsels ist die Weboberfläche kurz unerreichbar. Über die lokale Konsole mit installiertem ifupdown2 die Änderungen mit `ifreload -a` anwenden. Mit `ip -br address`, `ip route` und `bridge vlan show` Adresse, Route und VLANs prüfen.
3. Vom Adminplatz neu anmelden. Falls das fehlschlägt, an der Konsole die gesicherte Datei wiederherstellen und den Port auf Access 10 zurückstellen. Niemals einen entfernten Host ohne Rückweg so umstellen.
4. Über **Knoten → Netzwerk** eine zweite Linux-Bridge `vmbr9` ohne physische Ports, Adresse oder Gateway erstellen. Sie ist ausschließlich für Wiederherstellungstests bestimmt.

## 3. VM und Container anlegen

| Einstellung | DNS-VM | Testcontainer |
| --- | --- | --- |
| ID und Name | 130, dns-lab | 140, app-lab |
| Vorlage | Debian 13 Installations-ISO | aktuelles Debian-LXC-Template |
| Startwerte | 2 vCPU, 2 GiB, 24 GiB | 1 CPU, 1 GiB, 8 GiB |
| Netz | VirtIO, vmbr0, Tag 30 | unprivilegiert, vmbr0, Tag 40 |
| Adresse | 192.168.30.53/24 | 192.168.40.20/24 |
| Gateway | 192.168.30.1 | 192.168.40.1 |

1. Im Storage für ISO-Dateien das geprüfte Image hochladen. **Create VM** wählen, die Tabellenwerte übernehmen und das System von ISO installieren. Nach der Installation das ISO auswerfen und einen Neustart testen. Das Gastbetriebssystem sieht eine normale Netzwerkkarte ohne VLAN-Unterinterface.
2. [DNS-Anleitung](https://github.com/Shanomac88/dns-adguard-unbound-dnscrypt-tor/blob/main/Nachbau.md) durchführen. Unter **Knoten → DNS** den geprüften Resolver eintragen. Falls der Host ausschließlich von diesem Gast abhängt, den Gast in der Startreihenfolge vor abhängige Dienste setzen und den Start nach einem Neustart kontrollieren.
3. Unter **local → CT Templates → Templates** ein Debian-Template laden. **Create CT** wählen, unprivilegierten Betrieb beibehalten, Daten aus der Tabelle setzen, DNS `192.168.30.53` wählen. Bei Netzproblemen die Tags am Gastadapter und am Switch kontrollieren.
4. In der Container-Konsole mit `getent hosts example.org` die Namensauflösung prüfen. Für den Webtest Python 3 aus der Distribution installieren. Einen leeren Ordner für ausschließlich synthetische Dateien nutzen.

```sh
mkdir -p /srv/lab-web
printf 'Stand A\n' > /srv/lab-web/status.txt
sha256sum /srv/lab-web/status.txt
python3 -m http.server 8080 --bind 192.168.40.20 --directory /srv/lab-web
```

Den Hash **außerhalb** des Containers notieren. Am Adminplatz `http://192.168.40.20:8080/status.txt` aufrufen. Erwartet wird `Stand A`. Den temporären Server mit Strg+C beenden. Er dient nur dem Labortest ohne vertrauliche Daten.

## 4. Vom ZFS-Spiegel zum getrennten Backup

1. Im Host-Terminal `zpool status -x` und `zfs list` aufrufen. Bei einem beschädigten Pool zuerst den Zustand untersuchen. Ein Spiegel schreibt versehentliche Änderungen auf beide Laufwerke.
2. Am NAS `192.168.70.10`, Gateway `192.168.70.1`, eine eigene SMB-Freigabe `lab-backup` anlegen. Eigenem Dienstkonto nur dort die erforderlichen Lese- und Schreibrechte geben. Gastzugriff abschalten. Am NAS SMB nur vom Host zulassen.
3. Die [Firewall-Regel](../Nachbau.md) von Proxmox zum NAS prüfen. Im Rechenzentrum unter **Storage → Add → SMB/CIFS** die ID `nas-lab`, die Serveradresse, die Freigabe und das Konto eingeben. Als Inhalt **Backup** wählen. Zugangsdaten ausschließlich in der Verwaltungsoberfläche eintragen. Mit `pvesm status` den Status und freien Platz kontrollieren.
4. Unter **Datacenter → Backup → Add** zunächst nur CT 140 auswählen, Ziel `nas-lab`, Zeit außerhalb der Nutzung, Kompression Zstd. Für den ersten Test kann der Container kurz gestoppt werden. Den Modus **Stop** wählen und den Ausfall einplanen. Die DNS-VM mit einem eigenen Sicherungsauftrag einplanen, etwa im Modus **Snapshot** bei passender Gastkonfiguration. Konsistenzanforderungen und Verfügbarkeit während der Sicherung separat prüfen.
5. Die erste Sicherung von CT 140 über **Backup → Backup now** bewusst starten und im Task-Log Ergebnis, Datum, Archivname und Größe festhalten. Aufbewahrung erst nach erfolgreichem Test festlegen. Mindestens eine weitere vom Host aus unveränderbare oder getrennte Kopie einplanen.

## 5. Nachweisen, dass sich Stand A wiederherstellen lässt

Nach dem Backup im Originalcontainer `printf 'Stand B\n' > /srv/lab-web/status.txt` ausführen. `cat /srv/lab-web/status.txt` muss jetzt B liefern.

1. Im NAS-Storage das Archiv von CT 140 auswählen. Über **Restore** auf ein lokales Ziel mit **freier** ID, etwa 940, zurückspielen. Automatischen Start nach Restore deaktivieren. Bei einer Warnung über einen bereits vorhandenen Gast abbrechen.
2. Vor dem ersten Start bei der Kopie Autostart deaktivieren und **alle** Netzadapter entfernen oder ausschließlich `vmbr9` zuweisen. Bind-Mounts, freigegebene Verzeichnisse, Geräte und externe Jobs separat prüfen. Daten außerhalb der gesicherten Volumes können fehlen.
3. Kopie starten. Über die Proxmox-Konsole `cat /srv/lab-web/status.txt` und `sha256sum /srv/lab-web/status.txt` prüfen. Nur wenn A und der gespeicherte Hash übereinstimmen und das Original weiter B zeigt, ist dieser Dateitest bestanden.
4. Zeitpunkt bis zum erfolgreichen Lesen protokollieren. Der Test belegt die Datei im Container. Für die DNS-VM einen eigenen Restore mit einer isolierten Client-VM, lokaler Testzone und ohne externen Netzwerkweg durchführen.

**Rückbau** · Testkopie stoppen, ID nochmals prüfen und nur die entbehrliche Kopie entfernen. Original und Archiv behalten. Temporäre Regeln, Paketquellenfreigaben und Webserver beenden. Bei fehlender SMB-Verbindung zuerst IP-Route und Port 445, anschließend Konto und Freigabe kontrollieren.

[Proxmox VE Administration Guide](https://pve.proxmox.com/pve-docs/pve-admin-guide.pdf) · [Proxmox Downloads](https://www.proxmox.com/en/downloads/proxmox-virtual-environment)
