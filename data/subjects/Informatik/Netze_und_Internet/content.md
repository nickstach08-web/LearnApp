# Netze und Internet

## Lernziele
Du kannst Netzwerktypen unterscheiden, Client-Server- und Peer-to-Peer-Modelle erklären, Netzwerkgeräte und Protokolle einordnen, IP- und MAC-Adressen unterscheiden sowie grundlegende Sicherheitsmaßnahmen beurteilen.

## 1. Grundlagen und Netzwerktypen
Ein Rechnernetz verbindet digitale Geräte zum Datenaustausch und zur gemeinsamen Nutzung von Ressourcen.

| Typ | Bedeutung | Beispiel |
|---|---|---|
| PAN | Personal Area Network | Bluetooth zwischen Handy und Kopfhörern |
| LAN | Local Area Network | Heim- oder Schulnetz |
| WLAN | Drahtloses lokales Netzwerk | WLAN-Zugang zu Hause |
| MAN | Metropolitan Area Network | Netzwerk im Stadtgebiet |
| WAN | Wide Area Network | Verbindung weit entfernter Standorte |
| Internet | Verbund vieler unabhängiger Netze | weltweite IP-Infrastruktur |

WLAN ist nicht dasselbe wie Internet: Ein WLAN kann auch ohne Internetzugang betrieben werden. Das Web ist wiederum nur ein Dienst, der das Internet nutzt.

## 2. Netzwerkarchitekturen
**Client-Server:** Ein Server stellt Dienste oder Ressourcen bereit; Clients fordern sie an. Beispiele sind Webserver, Mailserver und Datenbankserver. Vorteile: zentrale Verwaltung, Datensicherung und Zugriffskontrolle. Nachteile: Serverausfall kann viele Clients betreffen; Betrieb und Administration verursachen Aufwand.

**Peer-to-Peer (P2P):** Rechner kommunizieren direkt und können zugleich Dienste anfordern und bereitstellen. Vorteile: Ressourcen lassen sich verteilen, keine zwingende zentrale Instanz. Nachteile: Verwaltung, Verfügbarkeit und Sicherheit sind schwieriger zu koordinieren.

## 3. Übertragungsmedien und Geräte
- Twisted-Pair/Ethernet: verbreitetes Kupferkabel für LANs.
- Glasfaser: Übertragung mit Licht, hohe Bandbreite und geringe Störanfälligkeit.
- Funk: z. B. WLAN und Mobilfunk; flexibel, aber abhängig von Funkbedingungen.

Netzwerkgeräte:
- **Switch:** verbindet Geräte im LAN und leitet Ethernet-Frames anhand von MAC-Adressen weiter.
- **Router:** verbindet unterschiedliche IP-Netze und leitet IP-Pakete anhand von Routinginformationen weiter.
- **Access Point:** stellt WLAN-Zugang zu einem Netzwerk bereit.
- **Modem:** passt Signale an eine Anschluss- bzw. Übertragungstechnik an.
- **Firewall:** kontrolliert Netzwerkverkehr anhand definierter Regeln.

Ein Heimrouter kombiniert oft mehrere dieser Funktionen.

## 4. Protokolle und Schichtenmodelle
Ein Protokoll legt Regeln für Format, Reihenfolge und Bedeutung ausgetauschter Nachrichten fest.

| TCP/IP-Schicht | Aufgabe | Beispiele |
|---|---|---|
| Anwendung | Dienste für Programme | HTTP, HTTPS, DNS, SMTP |
| Transport | Kommunikation zwischen Anwendungen | TCP, UDP |
| Internet | logische Adressierung und Weiterleitung | IP |
| Netzzugang | Übertragung im lokalen Medium | Ethernet, WLAN |

Beim Senden werden Daten schrittweise um Protokollinformationen ergänzt (Kapselung); beim Empfangen werden diese Informationen ausgewertet.

Wichtige Protokolle:
- **IP:** adressiert Pakete und ermöglicht Weiterleitung zwischen Netzen. IP allein garantiert weder Zustellung noch Reihenfolge.
- **TCP:** verbindungsorientiert; ermöglicht zuverlässige, geordnete Übertragung durch Bestätigungen und erneute Übertragung verlorener Daten.
- **UDP:** verbindungslos; garantiert weder Zustellung noch Reihenfolge und hat weniger Verwaltungsaufwand.
- **HTTP:** Übertragung von Webinhalten.
- **HTTPS:** HTTP über TLS; schützt Vertraulichkeit und Integrität und ermöglicht Serverauthentifizierung.
- **DNS:** löst Domainnamen in IP-Adressen und andere DNS-Datensätze auf.
- **SMTP:** Versenden und Weiterleiten von E-Mails.
- **IMAP/POP3:** Abruf von E-Mails; IMAP synchronisiert typischerweise den Nachrichtenbestand mit dem Server.

## 5. IP-, MAC-Adressen und Ports
**IP-Adresse:** logische Adresse einer Netzwerkschnittstelle für IP-Kommunikation.
- IPv4: 32 Bit, z. B. 192.168.1.10.
- IPv6: 128 Bit, hexadezimale Schreibweise, z. B. 2001:db8::1.
- Eine Präfixlänge wie /24 beschreibt, wie viele Bits zum Netzanteil gehören.
- Private IPv4-Adressen werden in lokalen Netzen verwendet und im öffentlichen Internet normalerweise nicht direkt geroutet. NAT setzt häufig private und öffentliche Adressen um.

**MAC-Adresse:** Adresse der Sicherungsschicht, die zur lokalen Zustellung in Ethernet/WLAN verwendet wird. Sie ist nicht dasselbe wie eine IP-Adresse und muss nicht unveränderlich sein.

**Port:** ordnet Daten einem Kommunikationsendpunkt bzw. Dienst auf einem Gerät zu. Beispiele: HTTP TCP 80, HTTPS TCP 443, DNS meist UDP 53 (teilweise TCP 53).

## 6. Was passiert beim Aufruf einer Webseite?
Vereinfachter Ablauf für https://example.org:
1. Der Browser prüft, ob die Adresse bereits bekannt bzw. zwischengespeichert ist.
2. Falls nötig, fragt er DNS nach der IP-Adresse des Hostnamens.
3. Der Client baut eine Transportverbindung auf (klassisches HTTPS typischerweise TCP; HTTP/3 nutzt QUIC über UDP).
4. Bei HTTPS wird TLS ausgehandelt und das Serverzertifikat geprüft.
5. Der Browser sendet eine HTTP-Anfrage.
6. Der Server antwortet mit Statuscode, Headern und Inhalt.
7. Der Browser verarbeitet HTML, CSS, JavaScript und weitere Ressourcen.

DNS liefert nicht die Webseite selbst, sondern Informationen zur Namensauflösung.

## 7. Pakete und Leistungsmerkmale
Daten werden in kleinere Einheiten aufgeteilt. Router leiten IP-Pakete anhand der Ziel-IP und ihrer Routingtabellen weiter. Pakete einer Kommunikation können unterschiedliche Wege nehmen.

- **Bandbreite:** mögliche bzw. verfügbare Datenrate, meist in Bit/s.
- **Durchsatz:** tatsächlich erreichte Datenrate.
- **Latenz:** Verzögerung zwischen Senden und Empfang.
- **Paketverlust:** Pakete erreichen ihr Ziel nicht.
- **Jitter:** Schwankung der Verzögerung.

Hohe Bandbreite bedeutet nicht automatisch geringe Latenz.

## 8. Netzwerksicherheit
Drei klassische Schutzziele:
- **Vertraulichkeit:** Unbefugte können Daten nicht lesen.
- **Integrität:** Daten werden nicht unbemerkt verändert.
- **Verfügbarkeit:** Systeme und Dienste sind erreichbar.

Maßnahmen: TLS/HTTPS, Firewall-Regeln, Netzwerksegmentierung, starke einzigartige Passwörter, Mehr-Faktor-Authentisierung, Updates, Backups, Verschlüsselung und minimale Berechtigungen (Least Privilege).

Bedrohungen:
- **Phishing:** Täuschungsversuch zur Erlangung von Zugangsdaten oder Informationen.
- **Malware:** schädliche Software, z. B. Ransomware.
- **Man-in-the-Middle:** Kommunikation wird abgefangen oder verändert.
- **DoS/DDoS:** Dienst wird durch Überlastung unerreichbar.
- **Fehlkonfiguration:** unnötig offene Dienste oder Standardpasswörter erhöhen Risiken.

## 9. Typische Prüfungsaufgaben
1. Vergleiche Client-Server und P2P anhand von mindestens zwei Kriterien.
2. Erkläre den Unterschied zwischen Switch und Router.
3. Ordne HTTP, TCP, IP und Ethernet den TCP/IP-Schichten zu.
4. Beschreibe die Rolle von DNS beim Aufruf einer Webseite.
5. Erkläre, weshalb IP-Adresse, MAC-Adresse und Port unterschiedliche Aufgaben haben.
6. Begründe, wann TCP und wann UDP sinnvoll sein kann.
7. Analysiere ein Heimnetzdiagramm auf Fehler und Sicherheitsrisiken.

## 10. Häufige Verwechslungen
- Internet ≠ World Wide Web: Das Web ist ein Dienst auf dem Internet.
- WLAN ≠ Internet: WLAN ist drahtloser lokaler Netzwerkzugang.
- Switch ≠ Router: Switch verbindet Geräte im LAN; Router verbindet IP-Netze.
- IP ≠ MAC: IP ist logische Netzadressierung; MAC dient lokaler Zustellung.
- TCP ≠ IP: TCP bietet zuverlässige geordnete Übertragung; IP adressiert und leitet Pakete weiter.
- Bandbreite ≠ Latenz: Datenrate und Verzögerung sind unterschiedliche Merkmale.

## Anforderungsniveau – Lernorientierung

Redaktionelle Lernhilfe, keine verbindliche amtliche Zuordnung dieses Einzelthemas.

- **[gA]** Begriffe, Datenstrukturen und bekannte Algorithmen erklären und anwenden. Nutze dieses Thema insbesondere für netze und internet.
- **[eA]** Abstraktionen begründen, Komplexität analysieren, Modelle vergleichen und Sicherheits- bzw. Systemgrenzen beurteilen. Übertrage die Inhalte aus netze und internet auf ungewohnte Materialien und begründe deine Entscheidungen.
