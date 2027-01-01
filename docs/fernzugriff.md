# Fernzugriff auf einen einzelnen Testdienst

[**A · NetBird**](#a-netbird-mit-zwei-linux-ger%C3%A4ten) · [**B · IKEv2 auf OPNsense**](#b-mobiler-ikev2-zugang-%C3%BCber-opnsense) · [Netzplan](../Nachbau.md) · [Testdienst anlegen](proxmox.md)

**Ziel** · Ein berechtigtes Gerät kann eine Testdatei lesen. Ein zweites Gerät bleibt ausgeschlossen. Die beiden Projekte sind eigenständige Übungen. NetBird verbindet ausgewählte Geräte direkt über ein privates Netz. Beim zweiten Aufbau beendet OPNsense einen IKEv2-Tunnel und regelt den Zugriff auf einen internen Dienst.

## A. NetBird mit zwei Linux-Geräten

Verwende einen neuen, leeren Testbereich, eine Linux-VM als Dienst und einen Laptop als Client. Für den Ausschlusstest eignet sich eine dritte eigene VM. Es werden weder ein Subnetz veröffentlicht noch eingehende Weiterleitungen im Router benötigt. Der NetBird-Dienst erhält bei Nutzung der Cloud Geräteinformationen. Nur Testgeräte und ein dafür vorgesehenes Konto einsetzen.

1. Im Dashboard unter **Access Control → Groups** die Gruppen `Labor-Client` und `Labor-Web` erstellen. Unter **Policies** die allgemeine Default-Regel im **leeren Labor** abschalten oder entfernen. In bestehenden Netzen vorher alle benötigten Zugriffe klären.
2. Eine gerichtete Regel für TCP 8080 von `Labor-Client` nach `Labor-Web` erstellen. Bidirektionale Freigabe deaktivieren. Keine weitere Regel, Route oder Exit-Node aktivieren. Antworten innerhalb der Verbindung bleiben möglich.
3. Auf beiden Geräten den Client aus dem [offiziellen Paket-Repository](https://docs.netbird.io/get-started/install/linux) installieren. Für einen Debian-Host nach Einrichtung des signierten Repositories die folgenden Schritte durchführen. Für den Login jeweils den eigenen Browser verwenden.

```sh
sudo apt update
sudo apt install netbird
sudo netbird up
netbird status -d
```

4. Im Dashboard die Dienst-VM ausschließlich `Labor-Web`, den Laptop `Labor-Client` zuordnen. Das dritte Testgerät bleibt in keiner der beiden Gruppen. Die zugewiesene NetBird-IP der Dienst-VM aus der Statusausgabe übernehmen. Beide Geräte müssen mit dem Management verbunden sein. Die Host-Firewall für TCP 8080 nur am privaten NetBird-Interface vom zugelassenen Peer öffnen.
5. Auf dem Server ein Verzeichnis mit Testdatei anlegen. Statt der Beispielvariablen bei der Eingabe die tatsächliche **NetBird-IP der Test-VM** verwenden. Der Prozess bindet nur an diese IP.

```sh
mkdir -p "$HOME/netbird-lab"
printf 'Labor erreichbar\n' > "$HOME/netbird-lab/status.txt"
read -r -p 'NetBird-IP der Dienst-VM: ' LAB_IP
python3 -m http.server 8080 --bind "$LAB_IP" --directory "$HOME/netbird-lab"
```

6. Am Laptop in einer Bash-Shell die gleiche Server-IP eingeben. Den Abruf von der dritten, nicht zugeordneten VM wiederholen.

```sh
read -r -p 'NetBird-IP der Dienst-VM: ' LAB_IP
curl --noproxy '*' --connect-timeout 5 --max-time 10 "http://$LAB_IP:8080/status.txt"
```

**Abnahme** · Nur der Laptop sieht `Labor erreichbar`. Bei Fehlern zuerst am Server mit `ss -ltn` den Listener prüfen. Dann Peer-Zustand, Gruppen, Richtung, Zielport und Host-Firewall prüfen. Ein Ping kann bei dieser TCP-Regel scheitern. Die dritte VM darf keine Testdatei erhalten. Bei einem unerwarteten Erfolg sofort die allgemeine Default-Regel und weitere Gruppen kontrollieren.

**Rückbau** · Webserver per Strg+C beenden, Hostregel entfernen, auf den Testgeräten `sudo netbird down` ausführen. Peers im Dashboard entfernen, temporäre Registrierungsschlüssel widerrufen und die Laborregel entfernen.

## B. Mobiler IKEv2-Zugang über OPNsense

Für diese Übung einen separaten OPNsense-Testaufbau verwenden. Die WAN-Seite ist ein **abgeschlossenes Test-WLAN** mit eigenem DNS. Das Mobilgerät nutzt dieses WLAN ohne Mobilfunk. Es gibt keine öffentliche Freigabe. Der Client muss IKEv2 mit EAP-MSCHAPv2, vertrauenswürdiger Serveridentität und Split-Tunnel unterstützen.

| Baustein | Laborwert |
| --- | --- |
| Test-WAN | Router und DNS 192.168.201.1, Firewall 192.168.201.2/24 |
| Name im Test-WLAN | vpn.lab.test → 192.168.201.2 |
| Adresspool für den Tunnel | 192.168.210.0/28, ohne Überschneidungen |
| Einziges Ziel | 192.168.40.20/32, TCP 8080 |

1. Den [Testserver](proxmox.md) wieder auf `192.168.40.20` starten. Er muss über sein Gateway `192.168.40.1` antworten. Am Adminplatz die Datei abrufen. Am Mobilgerät muss der VPN-Name bereits **vor** dem Verbindungsaufbau auf die Labor-WAN-Adresse zeigen. Der Dienst bleibt von dort ohne Tunnel unerreichbar.
2. Unter **System → Trust** eine dedizierte Labor-CA und ein Serverzertifikat mit DNS-SAN `vpn.lab.test` anlegen. Gültigkeit und Systemzeit prüfen. Ausschließlich das öffentliche CA-Zertifikat über einen vertrauenswürdigen Weg auf das Testgerät übertragen und dort für VPN auswählen. Den privaten Schlüssel nie exportieren. Keine Zertifikatsprüfung überspringen.
3. Auf dem privaten Test-WAN die Sperre privater Quellen prüfen. Nur falls für dieses abgeschlossene Labor erforderlich dort anpassen. Eine WAN-Regel erlaubt ausschließlich vom Test-WLAN zur WAN-Adresse UDP 500 und 4500. Bei erzwungener UDP-Kapselung genügt diese Freigabe.
4. Unter **VPN → IPsec → Connections → Pools** den IPv4-Pool anlegen. DNS für den reinen IP-Test leer lassen. Unter **Pre-Shared Keys** genau eine EAP-Identität für die Übung mit eigenem langen Zufallskennwort anlegen. Lokaler Bezeichner ist der Testbenutzer, entfernter Bezeichner der VPN-Name, Typ EAP.
5. IPsec aktivieren. In **Connections** eine IKEv2-Verbindung mit lokaler WAN-Adresse, UDP-Kapselung, dem Pool und Zertifikatsversand anlegen. Lokal **Public Key**, Zertifikat und ID `vpn.lab.test` auswählen. Entfernt **EAP-MSCHAPv2**, EAP-ID `%any`. Diese Variante lässt alle passenden EAP-Identitäten der Instanz zu, daher nur im separaten Einbenutzerlabor verwenden.
6. Unter **Children** Startaktion **None**, lokaler Traffic Selector `192.168.40.20/32`, Gegenstelle dynamisch über die virtuelle Client-IP. Die zu Client und Server passenden IKE- und ESP-Profile aus der [OPNsense-Anleitung](https://docs.opnsense.org/manual/how-tos/ipsec-swanctl-rw-ikev2-eap-mschapv2.html) übernehmen. Kein Standardrouten-Selektor. Speichern und anwenden.
7. Unter **Firewall → Rules → IPsec** nur vom Pool zum Testziel TCP 8080 erlauben, alle sonstigen Zugriffe sperren und für die Übung protokollieren. Auf dem Server den Port für den Pool zulassen. Der Rückweg führt über OPNsense.
8. Am Mobilgerät den VPN-Server und die entfernte ID auf `vpn.lab.test` setzen, die Labor-CA und die Testidentität wählen. Verbinden. Unter **VPN → IPsec → Status Overview** IKE-SA, CHILD-SA und zugewiesene Adresse kontrollieren. `http://192.168.40.20:8080/status.txt` öffnen. Ein neuer Abruf mit geändertem URL-Parameter muss nach Trennung scheitern.

**Fehlersuche** · Ohne IKE-SA zuerst Namensauflösung, UDP-Regeln, Zeit und Zertifikatskette prüfen. Bei bestehender IKE-SA ohne CHILD-SA die Selektoren und Clientprofile vergleichen. Bei aktivem Tunnel ohne Antwort Firewall-Treffer, Serverbindung und Rückroute prüfen. Für einen aussagekräftigen Sperrtest einen zweiten, nachweislich laufenden Testdienst auf demselben Ziel, etwa TCP 8081, verwenden. Im IPsec-Log muss dieser Versuch abgewiesen werden.

**Rückbau** · VPN-Profil und Labor-CA vom Testgerät entfernen, Testidentität deaktivieren. Verbindung, Pool und temporäre Regeln zurücknehmen, ursprünglichen WAN-Schutz wiederherstellen und die Testserver stoppen.

[NetBird-Gruppen und Richtlinien](https://docs.netbird.io/manage/access-control/manage-network-access) · [OPNsense IKEv2 für mobile Clients](https://docs.opnsense.org/manual/how-tos/ipsec-swanctl-rw-ikev2-eap-mschapv2.html)
