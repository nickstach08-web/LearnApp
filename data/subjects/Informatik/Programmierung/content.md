# Programmierung

## 1. Grundlagen

- **Variable:** benannter Speicherplatz
- **Datentypen:** ganzzahlig, Gleitkomma, Zeichenkette, Wahrheitswert, …
- **Operatoren:** arithmetisch, vergleichend, logisch, Zuweisung
- **Kontrollstrukturen:**
  - Sequenz
  - Auswahl (if / else if / else, switch/case)
  - Wiederholung (for, while, do-while)
- **Funktionen / Methoden:** Parameter, Rückgabewert, lokale Variablen
- **Sichtbarkeit und Lebensdauer** von Variablen

## 2. Wichtige Konzepte

- Modularisierung und Wiederverwendbarkeit
- Rekursion
- Fehlerbehandlung (Exceptions / try-catch)
- Ein- und Ausgabe
- Dateiverarbeitung

## 3. Objektorientierte Programmierung (OOP)

Zentrale Ideen:
- **Klasse** = Bauplan
- **Objekt** = Instanz einer Klasse
- **Attribute** (Daten) und **Methoden** (Verhalten)
- **Konstruktor**
- **Kapselung** (private / public / protected) – Daten verbergen
- **Vererbung** (is-a-Beziehung) – Code-Wiederverwendung und Spezialisierung
- **Polymorphie** – gleiche Schnittstelle, unterschiedliches Verhalten
- **Abstrakte Klassen und Interfaces** (je nach Sprache)

Weitere Begriffe: this/self, Überladung (Overloading), Überschreiben (Overriding), statische vs. Instanzmethoden.

## 4. Algorithmen in der Programmierung

- Iterative und rekursive Lösungen
- Suchen und Sortieren implementieren
- Einfache Datenstrukturen selbst bauen (Liste, Stack, Queue)

## 5. Gute Praktiken

- Aussagekräftige Bezeichner
- Kurze, klare Funktionen
- Kommentare und Dokumentation
- Vermeidung von Code-Duplikation
- Testen (auch Grenzfälle)
- Lesbarkeit vor verfrühter Optimierung

## 6. Sprachen im schulischen Kontext

- **Python:** Einsteigerfreundlich, dynamisch typisiert
- **Java:** stark in der Oberstufe, statisch typisiert, konsequent objektorientiert
- Weitere: JavaScript, C++, Kotlin, Scratch (für den Einstieg)

## 7. Typische Prüfungsaufgaben

- Schreiben Sie eine Funktion, die … (z. B. Maximum finden, Liste umkehren, Prüfen auf Sortiertheit).
- Erklären Sie den Unterschied zwischen Vererbung und Komposition.
- Analysieren Sie gegebenen Code und bestimmen Sie die Ausgabe oder die Laufzeit.
- Modellieren Sie eine einfache Situation mit Klassen und Beziehungen.

## Anforderungsniveau – Lernorientierung

Redaktionelle Lernhilfe, keine verbindliche amtliche Zuordnung dieses Einzelthemas.

- **[gA]** Begriffe, Datenstrukturen und bekannte Algorithmen erklären und anwenden. Nutze dieses Thema insbesondere für programmierung.
- **[eA]** Abstraktionen begründen, Komplexität analysieren, Modelle vergleichen und Sicherheits- bzw. Systemgrenzen beurteilen. Übertrage die Inhalte aus programmierung auf ungewohnte Materialien und begründe deine Entscheidungen.


## 8. Projektzyklus: von der Problemstellung zum getesteten Programm

Ein Informatikprojekt wird nicht mit dem Schreiben von Code begonnen. Ein nachvollziehbarer Zyklus umfasst:

1. **Problem analysieren:** Auftrag, Nutzergruppen, Randbedingungen und Begriffe klären.
2. **Anforderungen formulieren:** funktionale Anforderungen (was das System tun soll) und nicht-funktionale Anforderungen (z. B. Bedienbarkeit, Zuverlässigkeit) trennen.
3. **Modellieren:** Daten, Zustände, Abläufe und Schnittstellen darstellen.
4. **Entwerfen:** Teilprobleme zerlegen, Algorithmen auswählen und Datenstrukturen begründen.
5. **Implementieren:** schrittweise entwickeln und Änderungen nachvollziehbar halten.
6. **Testen:** Normalfälle, Grenzfälle und ungültige Eingaben prüfen.
7. **Bewerten:** Anforderungen gegen Testergebnisse prüfen; Grenzen und mögliche Verbesserungen benennen.
8. **Dokumentieren:** Entscheidungen, Schnittstellen und bekannte Einschränkungen festhalten.

### Testfallklassen

- Normalfall: gültige Eingabe im typischen Bereich.
- Grenzfall: kleinster/größter erlaubter Wert, leere Liste, ein Element.
- Fehlerfall: falscher Typ, fehlender Wert, ungültiges Format.
- Regression: bereits behobene Fehler bleiben behoben.

## 9. Abiturtraining: Entwurf und Test

Eine Schule möchte eine Anwendung, die Kursanmeldungen verwaltet. Eine Person darf sich nur anmelden, wenn der Kurs noch freie Plätze hat und sie nicht bereits eingetragen ist.

1. Formuliere drei funktionale und zwei nicht-funktionale Anforderungen. (4 P)
2. Entwickle eine geeignete Datenstruktur für Kurse und Teilnehmende. Begründe sie. (4 P)
3. Beschreibe einen Algorithmus für die Anmeldung in präzisen Schritten oder Pseudocode. (5 P)
4. Nenne vier Testfälle, darunter einen Grenz- und einen Fehlerfall. (4 P)
5. Beurteile eine mögliche Schwäche deiner Lösung hinsichtlich gleichzeitiger Anmeldungen. (3 P)

## 10. Algorithmische Qualität

Laufzeit nicht nur mit „schnell“ oder „langsam“ beschreiben:
- O(1): unabhängig von der Eingabegröße (z. B. direkter Array-Zugriff).
- O(log n): logarithmisch, z. B. binäre Suche in sortierten Daten.
- O(n): linear, z. B. vollständige Suche.
- O(n log n): typische effiziente Vergleichssortierung.
- O(n²): verschachtelte Vergleiche über alle Paare.

Bei der Bewertung zusätzlich Speicherbedarf, Vorverarbeitung, Eingabestruktur und Korrektheit beachten. Ein asymptotischer Vergleich sagt nicht automatisch aus, welcher Algorithmus bei sehr kleinen Datenmengen schneller ist.
