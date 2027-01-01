# HAProxy als internen HTTPS-Einstieg einrichten

[Netzplan](../Nachbau.md) · [Testdienst auf Proxmox](proxmox.md)

**Ziel** · Der private Testclient ruft `https://app.lab.test/status.txt` auf. HAProxy prüft regelmäßig die Testdatei und zeigt einen Dienstausfall an, wenn das Backend gestoppt wird.

In meinem Netz verwende ich HAProxy und Zertifikate von Let's Encrypt. Für den Nachbau läuft HAProxy in einer eigenen Debian-VM mit einer Test-CA. Die reservierte Testdomain bleibt lokal. Dieser Aufbau benötigt keinen öffentlichen Webserver.

## 1. Den Weg festlegen

| Abschnitt | Verbindung | Schutz |
| --- | --- | --- |
| Client zu Proxy | 192.168.20.25 → 192.168.40.30, TCP 443 | HTTPS und geprüfter Servername |
| Proxy zum Testdienst | 192.168.40.30 → 192.168.40.20, TCP 8080 | Nur eine synthetische Testdatei, interne HTTP-Strecke |
| Gast zu Proxy | VLAN 60 → 192.168.40.30 | gesperrt |

1. Den [Testcontainer](proxmox.md) starten und den kleinen Webserver mit der Datei `status.txt` im Vordergrund laufen lassen. Die VM für den Proxy erhält Tag 40, Adresse `192.168.40.30/24`, Gateway `192.168.40.1` und DNS `192.168.30.53`.
2. Am Test-PC die feste Adresse aus der Tabelle mit Präfix 24, Gateway `192.168.20.1` und dem Labor-DNS setzen. Auf HOME vor der Sperre interner Netze ausschließlich von diesem PC zum Proxy TCP 443 zulassen. Keine direkte HOME-Regel zum Backend anlegen.
3. In der VM- oder Container-Firewall den Backend-Port auf die Proxy-IP und vorübergehend den Adminplatz begrenzen. Beide Server sind im selben VLAN. OPNsense sieht diesen Teil des Verkehrs normalerweise nicht. Vertrauliche Inhalte benötigen zusätzlich eine abgesicherte Verbindung zum Backend.
4. Über AdGuard Home eine DNS-Umschreibung für `app.lab.test` auf die Proxy-IP anlegen. Die separate lokale DNS-Einstiegsübung auf Port 15353 bleibt hiervon unabhängig.
5. In der neuen Proxy-VM über die Paketverwaltung `haproxy` und `curl` installieren. `curl -fsS http://192.168.40.20:8080/status.txt` muss die Testdatei liefern. Wenn dieser Schritt scheitert, zuerst Dienst, Bind-Adresse und Firewall prüfen.

## 2. Zertifikat und Konfiguration

Über eine Labor-CA wie unter [IKEv2](fernzugriff.md) ein eigenes Serverzertifikat für den DNS-SAN `app.lab.test` ausstellen. Auf der VM in `/etc/haproxy/lab.pem` das Serverzertifikat, nötige Zwischenzertifikate und den dazugehörigen privaten **Serverschlüssel** im PEM-Format ablegen. Datei nur für den zum Laden benötigten Prozess lesbar machen. Der private CA-Schlüssel bleibt bei der CA. Auf dem PC nur das öffentliche Stammzertifikat als `lab-ca.pem` für den Test bereithalten.

In der frisch installierten VM die ursprüngliche `/etc/haproxy/haproxy.cfg` sichern. Die vorhandenen Abschnitte `global` und `defaults` behalten. Folgende Abschnitte einmal ergänzen. Port 443 muss auf der angegebenen IP frei sein.

```text
frontend lab_https
    bind 192.168.40.30:443 ssl crt /etc/haproxy/lab.pem
    mode http
    timeout client 30s
    http-request deny unless { hdr(host) -i app.lab.test app.lab.test:443 }
    default_backend lab_app

backend lab_app
    mode http
    timeout connect 3s
    timeout server 10s
    option httpchk GET /status.txt
    http-check expect status 200
    server app1 192.168.40.20:8080 check inter 3s fall 2 rise 2
```

Als Administrator zuerst die Konfiguration prüfen. Nur bei erfolgreicher Prüfung den Dienst starten oder neu laden.

```sh
haproxy -c -f /etc/haproxy/haproxy.cfg
systemctl reload-or-restart haproxy
systemctl is-active haproxy
journalctl -u haproxy -n 20 --no-pager
```

## 3. Fehler schichtweise prüfen

In PowerShell am privaten Test-PC mit der Datei `lab-ca.pem` im aktuellen Ordner prüfen.

```powershell
Resolve-DnsName app.lab.test -Server 192.168.30.53 -DnsOnly
Test-NetConnection 192.168.40.30 -Port 443
curl.exe --noproxy "*" --cacert lab-ca.pem -i https://app.lab.test/status.txt
Test-NetConnection 192.168.40.20 -Port 8080
```

- **Normalzustand** · Der Name zeigt auf den Proxy, TLS wird akzeptiert, die Antwort enthält HTTP 200 und den aktuellen Dateiinhalt. Der direkte Zugriff auf 8080 scheitert.
- **Ausfall** · Den Python-Testserver im Container per Strg+C stoppen. Zwei fehlgeschlagene Prüfungen abwarten. Der HTTPS-Abruf erreicht weiterhin den Proxy und liefert bei fehlendem gesunden Backend HTTP 503. Ein Zertifikatsfehler wäre ein anderer Befund.
- **Erholung** · Webserver wieder starten. Nach zwei erfolgreichen Prüfungen muss erneut HTTP 200 erscheinen. Vom Gastnetz aus muss bereits der TCP-Zugriff scheitern.
- **Rückbau** · Proxy-Dienst beenden, Sicherung der Konfiguration zurückspielen, Laborzertifikat und Schlüssel sicher ausmustern, DNS-Umschreibung und temporäre Regeln entfernen. Den PC wieder auf DHCP stellen.

Für eine eigene registrierte Domain ist DNS-01 eine mögliche separate Variante. Sie verlangt Kontrolle über die DNS-Zone. Rechte für DNS-Änderungen eng begrenzen und keine privaten Schlüssel oder API-Zugänge in das Repository aufnehmen.

[HAProxy TLS](https://www.haproxy.com/documentation/haproxy-configuration-tutorials/security/ssl-tls/client-side-encryption/) · [Health Checks](https://www.haproxy.com/documentation/haproxy-configuration-tutorials/reliability/health-checks/) · [Let's Encrypt Challenge Types](https://letsencrypt.org/docs/challenge-types/)
