# mailcow mit Docker betreiben und lokale Zustellung prüfen

[Netzplan](../Nachbau.md) · [VM und Backup](proxmox.md)

**Ziel** · Zwei Testpostfächer tauschen eine Nachricht über den eigenen Server aus. Anhand der Protokolle lässt sich unterscheiden, ob Anmeldung, Annahme oder Zustellung scheitert. Diese Übung verwendet ausschließlich eine interne Testdomain. Der dokumentierte Mailserverbetrieb und die folgende reduzierte Laborinstallation sind getrennte Szenarien.

## 1. Umgebung vorbereiten

- Eine **vollständig virtualisierte** Linux-VM mit unterstütztem Debian, 4 vCPU, 8 GiB RAM, 1 GiB Swap und 50 GiB freiem Speicher für das Beispiel. Keine LXC-Installation. Den Platz für Sicherungen zusätzlich planen.
- Adresse `192.168.40.25/24`, Gateway `192.168.40.1`, Hostname `mail.lab.test`. Für diese Übung einen eigenen virtuellen Switch oder eine VM-Firewall verwenden, damit auch andere Gäste im selben VLAN keinen freien Zugriff auf veröffentlichte Containerports erhalten.
- Auf dem Labor-DNS den A-Eintrag `mail.lab.test` auf `192.168.40.25` setzen, beispielsweise über eine DNS-Umschreibung in AdGuard Home. Für beide lokalen Postfächer wird `lab.test` als Maildomain verwendet. Am Adminplatz und in der VM die Auflösung mit `nslookup mail.lab.test 192.168.30.53` kontrollieren.
- Auf MGMT nur vom Adminplatz TCP 443 zur VM vor der allgemeinen Sperre zulassen. Keine WAN-Weiterleitung und kein öffentlicher DNS-Eintrag. Am externen Filter der VM alle eingehenden Zugriffe anderer Geräte sperren. Docker kann eigene Regeln für veröffentlichte Ports einsetzen.
- Auf APPS ausgehendes SMTP (TCP 25, 465, 587) von der VM sperren. Für die VM gezielte Ausnahmen für Updates, Docker-Images und die in der [Portliste](https://docs.mailcow.email/getstarted/prerequisite-system/) genannten notwendigen Dienste einrichten. Der interne Unbound-Container benötigt insbesondere direkte DNS-Abfragen nach außen über UDP/TCP 53 sowie seine Erreichbarkeitstests. Diese Ausnahme vor den allgemeinen externen Sperren nur für die VM setzen und die Verbote zu internen Netzen beibehalten. Ohne diese Ausnahme kann der DNS-Container beim Start ungesund bleiben.
- Aktuelle Docker Engine mit Compose-Plugin nach [Herstelleranleitung](https://docs.docker.com/engine/install/debian/) installieren, dazu Git, curl, OpenSSL und die im mailcow-Leitfaden genannten Systempakete. Zeitsynchronisation, freien Speicher und Portbelegung kontrollieren. Die folgenden Befehle als Administrator **in der neuen VM** ausführen.

```sh
timedatectl status
df -h /opt
free -h
docker version
docker compose version
ss -lntup
```

Bei belegten Ports zuerst den Konflikt klären. Einen vorhandenen Mail- oder Webserver auf derselben Maschine keinesfalls ungeprüft abschalten.

## 2. Installation und HTTPS

```sh
umask 0022
cd /opt
git clone https://github.com/mailcow/mailcow-dockerized
cd /opt/mailcow-dockerized
git rev-parse --short HEAD
./generate_config.sh
```

1. Im Dialog `mail.lab.test`, die passende Zeitzone und den stabilen Zweig wählen. Den verwendeten Commit für spätere Vergleiche festhalten. In `mailcow.conf` die erzeugten Docker-Netze auf Überschneidungen prüfen.
2. Für das interne Zertifikat `SKIP_LETS_ENCRYPT=y` setzen. In diesem reinen IPv4-Labor gemäß [IPv6-Hinweisen](https://docs.mailcow.email/post_installation/firststeps-disable_ipv6/) `ENABLE_IPV6=false` einstellen. Den Stack erst nach der Konfiguration starten.
3. Über eine eigene Test-CA ein Serverzertifikat mit DNS-SAN `mail.lab.test` ausstellen. Die Zertifikatskette als `data/assets/ssl/cert.pem` und den dazugehörigen privaten Serverschlüssel als `data/assets/ssl/key.pem` hinterlegen, keine Symlinks. Den Schlüssel nur für den notwendigen Dienst zugänglich machen. Nur das öffentliche CA-Zertifikat dem Labor-Browser als vertrauenswürdig bekannt machen. Die Konfigurationsdatei mit ihren generierten Geheimnissen bleibt privat.

```sh
docker compose config --quiet
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=40 unbound-mailcow nginx-mailcow
```

Im Admin-Browser `https://mail.lab.test/admin` aufrufen. Bei einer Zertifikatswarnung anhalten und Name, Zeit und Kette korrigieren. Beim ersten Login die [offiziellen Erstzugangshinweise](https://docs.mailcow.email/getstarted/install/) verwenden, sofort das Startkennwort ändern und Mehrfaktor-Anmeldung einrichten.

## 3. Zwei Postfächer und eine Testnachricht

1. Im Administrationsbereich unter **E-Mail → Konfiguration → Domains** die Domain `lab.test` anlegen. Ein überschaubares Kontingent für zwei Testpostfächer freigeben. Keine Weiterleitung oder externe Relay-Domain anlegen.
2. Unter **Mailboxen** die lokalen Namen `eins` und `zwei` mit je eigenem zufälligen Kennwort erstellen. In zwei getrennten Browserprofilen `https://mail.lab.test/SOGo/` öffnen und mit den vollständigen Mailadressen anmelden.
3. Von `eins@lab.test` an `zwei@lab.test` eine kurze Nachricht mit eindeutigem Testbetreff senden. Im zweiten Postfach den Eingang und den Inhalt kontrollieren. Von dort auf dieselbe Nachricht antworten.
4. In der VM den Zeitraum auf die Testminute eingrenzen. Die Queue-ID aus dem Annahmeprotokoll mit dem Zustelleintrag abgleichen. Nach Filterung kann eine neue ID vergeben werden, dann über Message-ID und Zeit weiterverfolgen. Nur ein anonymisiertes Ergebnis festhalten.

```sh
cd /opt/mailcow-dockerized
docker compose logs --since=10m postfix-mailcow dovecot-mailcow sogo-mailcow
docker compose exec postfix-mailcow postqueue -p
```

| Beobachtung | Nächster Schritt |
| --- | --- |
| Browser erreicht die Oberfläche nicht | DNS, MGMT-Regel, VM-Filter, Zertifikat und nginx prüfen |
| Anmeldung scheitert | vollständigen Anmeldenamen, Postfachstatus und Dovecot-Protokoll prüfen |
| Absender sieht die Nachricht unter Gesendet | zusätzlich Postfix-Status und den tatsächlichen Eingang kontrollieren |
| Nachricht verbleibt in der Queue | letzten Zustellfehler lesen und Domain, DNS und lokale Zuständigkeit abgleichen |
| Container startet wiederholt | Speicher, Portkonflikte und Unbound-Gesundheit prüfen |

**Bestanden** ist der lokale Test erst nach Empfang und Antwort in beiden Postfächern. Eine leere Warteschlange allein belegt keine Zustellung. SPF, DKIM, DMARC, MX, PTR, externe Annahme und Reputation sind eigenständige Prüfungen für eine tatsächlich kontrollierte öffentliche Domain.

## 4. Sicherung und Rückweg

Ein getrenntes verschlüsseltes Sicherungsziel unter `/mnt/mail-lab` einbinden. Erst prüfen, dass das Ziel tatsächlich gemountet ist, genügend Platz hat und nur für den Sicherungsdienst zugänglich ist. In einer separaten Shell im Projektverzeichnis ausführen.

```sh
cd /opt/mailcow-dockerized
mountpoint -q /mnt/mail-lab && MAILCOW_BACKUP_LOCATION=/mnt/mail-lab ./helper-scripts/backup_and_restore.sh backup all
```

Ergebnis und erzeugte Archive kontrollieren. Konfiguration, eigene Zertifikate und Schlüssel separat geschützt sichern. Für die Wiederherstellung eine gleichartige, abgeschottete VM mit passender Version und ausschließlich lokalem Testzugang vorbereiten. Dort `./helper-scripts/backup_and_restore.sh restore` ausführen, Sicherungsort, Sicherung und benötigte Komponenten auswählen. Nach dem Start die alte Testnachricht in der Kopie öffnen. Ergebnis und Zeitbedarf festhalten.

Zum Pausieren auf der ursprünglichen Test-VM `docker compose stop` nutzen. Nach der Übung temporäre DNS-Einträge, Test-CA im Browser und Firewall-Ausnahmen zurücknehmen. Keine Volumes löschen, solange die Wiederherstellung ungeprüft ist.

[Installationsanleitung](https://docs.mailcow.email/getstarted/install/) · [Eigene Zertifikate](https://docs.mailcow.email/post_installation/firststeps-ssl/) · [Backup und Restore](https://docs.mailcow.email/backup_restore/b_n_r-backup/) · [DNS für öffentlichen Betrieb](https://docs.mailcow.email/getstarted/prerequisite-dns/)
