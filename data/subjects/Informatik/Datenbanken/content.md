# Datenbanken

Lehrplanbezug: Relationale Datenbanken, Datenmodellierung, Normalformen, SQL, funktionale Abhängigkeiten. Zentrales Thema der informatischen Bildung in der Sekundarstufe II.

## 1. Was ist eine Datenbank?

Eine **Datenbank** ist eine organisierte Sammlung von Daten, die dauerhaft gespeichert und von einem **Datenbankmanagementsystem (DBMS)** verwaltet wird.

Vorteile gegenüber Dateien:
- Redundanzvermeidung
- Konsistenz
- Mehrbenutzerbetrieb
- Zugriffskontrolle
- Effizienz bei großen Datenmengen

**Relationale Datenbanken** speichern Daten in Tabellen (Relationen) mit Zeilen (Tupel) und Spalten (Attribute).

## 2. Grundbegriffe des relationalen Modells

| Begriff              | Bedeutung                                      |
|----------------------|------------------------------------------------|
| Relation / Tabelle   | Menge von Tupeln                               |
| Tupel / Datensatz    | eine Zeile                                     |
| Attribut / Spalte    | eine Eigenschaft                               |
| Attributwert         | konkreter Eintrag                              |
| Primärschlüssel      | eindeutig identifizierendes Attribut (oder Kombination) |
| Fremdschlüssel       | Attribut, das auf den Primärschlüssel einer anderen Tabelle verweist |
| Domain / Wertebereich| erlaubte Werte eines Attributs                 |

**Atomare Datenwerte:**  
Jeder Attributwert ist unteilbar (nicht weiter zerlegbar). Keine Listen oder zusammengesetzten Werte in einer Zelle. → Grundlage der 1. Normalform.

## 3. Funktionale Abhängigkeit

Ein Attribut B ist von einem Attribut A **funktional abhängig** (A → B), wenn zu jedem Wert von A genau ein Wert von B gehört.

- **Volle funktionale Abhängigkeit:** B hängt von der gesamten Schlüsselkombination ab, nicht nur von einem Teil.
- **Transitive Abhängigkeit:** A → B und B → C, dann A → C (über B).

Beispiel:
- Matrikelnummer → Name, Vorname (funktional)
- Matrikelnummer, Modul → Note (volle funktionale Abhängigkeit vom zusammengesetzten Schlüssel)

## 4. Schlüssel

- **Superschlüssel:** Attributmenge, die ein Tupel eindeutig identifiziert
- **Kandidatenschlüssel:** minimaler Superschlüssel
- **Primärschlüssel:** ausgewählter Kandidatenschlüssel
- **Fremdschlüssel:** verweist auf Primärschlüssel einer (anderen) Relation → referenzielle Integrität

## 5. Normalformen

Ziel: Redundanzen vermeiden, Anomalien (Einfüge-, Änderungs-, Löschanomalien) verhindern.

### 1. Normalform (1NF)
- Alle Attributwerte sind **atomar**
- Keine Wiederholungsgruppen / Mehrfachwerte in einer Zelle

### 2. Normalform (2NF)
- Ist in 1NF
- Jedes Nichtschlüsselattribut ist **voll funktional abhängig** vom gesamten Primärschlüssel
- (Relevant bei zusammengesetzten Schlüsseln)

### 3. Normalform (3NF)
- Ist in 2NF
- Keine **transitiven Abhängigkeiten** von Nichtschlüsselattributen
- Kein Nichtschlüsselattribut hängt von einem anderen Nichtschlüsselattribut ab

### Weitere (Überblick)
- Boyce-Codd-Normalform (BCNF) – stärkere Form der 3NF
- 4NF, 5NF – bei mehrwertigen und Join-Abhängigkeiten (meist nicht schulrelevant)

**Faustregel für die Schule:**  
Ziel ist in der Regel die 3. Normalform.

## 6. Entity-Relationship-Modell (ER-Modell)

Vor der Umsetzung in Tabellen:
- **Entitäten** (Objekte) und **Entity-Typen**
- **Attribute**
- **Beziehungen** (1:1, 1:n, n:m) mit Kardinalitäten
- Optionalität (muss / kann)

Umwandlungsregeln:
- Jeder Entity-Typ → eigene Tabelle
- 1:n-Beziehung → Fremdschlüssel auf der n-Seite
- n:m-Beziehung → eigene Beziehungstabelle mit zusammengesetztem Schlüssel

## 7. SQL – Grundlagen

**Datenabfrage:**
```sql
SELECT Attributliste
FROM Tabelle
WHERE Bedingung
ORDER BY Attribut;
```

Wichtige Klauseln: WHERE, JOIN, GROUP BY, HAVING, ORDER BY

**Datenmanipulation:**
- INSERT INTO … VALUES …
- UPDATE … SET … WHERE …
- DELETE FROM … WHERE …

**Datendefinition:**
- CREATE TABLE
- ALTER TABLE
- DROP TABLE

**Integritätsbedingungen:**
- PRIMARY KEY
- FOREIGN KEY … REFERENCES …
- NOT NULL, UNIQUE, CHECK

## 8. Anomalien (Warum normalisieren?)

- **Einfügeanomalie:** Daten können nicht eingefügt werden, ohne andere (noch nicht bekannte) Daten anzugeben
- **Änderungsanomalie:** Dieselbe Information muss an mehreren Stellen geändert werden → Inkonsistenzgefahr
- **Löschanomalie:** Beim Löschen eines Datensatzes gehen andere Informationen ungewollt verloren

## 9. Typische Prüfungsaufgaben

- Prüfe, ob eine gegebene Tabelle in 1NF / 2NF / 3NF ist und begründe.
- Bestimme funktionale Abhängigkeiten und Kandidatenschlüssel.
- Überführe ein ER-Diagramm in relationale Tabellen.
- Formuliere SQL-Abfragen zu einer gegebenen Datenbank.
- Erkläre die Vorteile der Normalisierung und nenne mögliche Nachteile (z. B. mehr Joins).

## Anforderungsniveau – Lernorientierung

Redaktionelle Lernhilfe, keine verbindliche amtliche Zuordnung dieses Einzelthemas.

- **[gA]** Begriffe, Datenstrukturen und bekannte Algorithmen erklären und anwenden. Nutze dieses Thema insbesondere für datenbanken.
- **[eA]** Abstraktionen begründen, Komplexität analysieren, Modelle vergleichen und Sicherheits- bzw. Systemgrenzen beurteilen. Übertrage die Inhalte aus datenbanken auf ungewohnte Materialien und begründe deine Entscheidungen.

## Ergänzung: Datenbankentwurf und Abfragen im Projektkontext

### Vom Sachverhalt zum relationalen Modell
Für eine Kursverwaltung können die Entitäten **Kunde/Teilnehmer**, **Kurs** und die Zuordnung **Teilnahme** getrennt werden. Teilnahme ist eine Beziehung mit eigenen Attributen (z. B. Anmeldedatum, Status). Ein zusammengesetzter Primärschlüssel aus Teilnehmer-ID und Kurs-ID verhindert doppelte Anmeldungen; Fremdschlüssel sichern die referenzielle Integrität.

### SQL-Kompetenzen
- Selektion und Projektion mit SELECT und WHERE.
- Verknüpfungen mit JOIN über passende Schlüssel.
- Gruppierung mit GROUP BY und Filterung aggregierter Gruppen mit HAVING.
- NULL ist kein gewöhnlicher Zahlen- oder Textwert; prüfe mit IS NULL.
- COUNT(*) zählt Zeilen; COUNT(spalte) ignoriert NULL-Werte in dieser Spalte.
- Datenintegrität: Primärschlüssel, Fremdschlüssel, NOT NULL, UNIQUE und passende Datentypen.

### Abiturtraining: Modellieren und prüfen
Eine Schule verwaltet Kurse und Anmeldungen. Ein Teilnehmer kann mehrere Kurse besuchen; ein Kurs hat mehrere Teilnehmer. Eine Person darf sich pro Kurs nur einmal anmelden.
1. Begründe, weshalb eine n:m-Beziehung eine Zwischentabelle benötigt. (3 P)
2. Entwirf die Tabellen mit Primär- und Fremdschlüsseln. (5 P)
3. Formuliere eine SQL-Abfrage, die je Kurs die Zahl der Anmeldungen ausgibt. (4 P)
4. Formuliere eine Abfrage, die Kurse ohne Anmeldung findet. (4 P)
5. Erkläre, wie ein zusammengesetzter Schlüssel doppelte Anmeldungen verhindert und weshalb eine Transaktion bei konkurrierenden Anmeldungen sinnvoll ist. (4 P)
