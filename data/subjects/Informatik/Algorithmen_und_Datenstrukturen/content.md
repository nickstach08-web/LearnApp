# Algorithmen und Datenstrukturen

## 1. Algorithmus – Definition und Eigenschaften

Ein **Algorithmus** ist eine eindeutige, endliche Folge von Anweisungen zur Lösung eines Problems.

Wichtige Eigenschaften:
- **Determiniertheit** (bei gleichen Eingaben gleicher Ablauf)
- **Determinismus** (zu jedem Zeitpunkt ist die nächste Aktion eindeutig)
- **Endlichkeit** (endliche Beschreibung und endliche Laufzeit bei gültigen Eingaben)
- **Allgemeingültigkeit**
- **Ausführbarkeit**

## 2. Komplexität (O-Notation)

Abschätzung des Ressourcenverbrauchs (meist Zeit, manchmal Speicher) in Abhängigkeit von der Eingabegröße n.

Häufige Klassen:
- O(1) – konstant
- O(log n) – logarithmisch
- O(n) – linear
- O(n log n) – linearithmisch
- O(n²) – quadratisch
- O(2ⁿ) – exponentiell

Man unterscheidet Best Case, Average Case und Worst Case.

## 3. Elementare Datenstrukturen

### Array (Feld)
- Feste Größe (in vielen Sprachen)
- Direkter Zugriff über Index in O(1)
- Einfügen / Löschen in der Mitte aufwendig (Verschieben)
- Speicherplatz zusammenhängend

### Dynamische Liste (verkettete Liste)
- Elemente (Knoten) mit Daten + Verweis auf Nachfolger (und ggf. Vorgänger)
- Einfügen und Löschen an bekannter Position effizient möglich
- Kein direkter Indexzugriff (nur sequentiell) → Zugriff auf das i-te Element in O(n)
- Einfach verkettet / doppelt verkettet

### Stack (Stapel) – LIFO
- Last In – First Out
- Operationen: push (legen), pop (nehmen), top/peek (oberstes Element betrachten)
- Anwendungen: Rückgängig-Funktion, Ausdrucksauswertung, Rekursion (Laufzeitstack), Tiefensuche

### Queue (Schlange) – FIFO
- First In – First Out
- Operationen: enqueue (hinten einfügen), dequeue (vorne entnehmen)
- Anwendungen: Druckwarteschlange, Breitensuche, Puffer, Auftragsschlangen

### Weitere wichtige Strukturen
- **Baum** (binärer Baum, binärer Suchbaum BST)
  - Wurzel, innere Knoten, Blätter
  - Traversierungen: preorder, inorder, postorder
  - Suchbaum: links kleiner, rechts größer → Suche in O(log n) bei ausbalanciertem Baum
- **Graph** (Knoten und Kanten, gerichtet/ungerichtet, gewichtet)
  - Darstellungen: Adjazenzmatrix, Adjazenzliste
  - Algorithmen: Tiefensuche (DFS), Breitensuche (BFS), kürzeste Wege (Dijkstra)
- **Hash-Tabelle**
  - Schlüssel-Wert-Paare
  - Hash-Funktion berechnet Index
  - Durchschnittlich O(1) für Einfügen, Suchen, Löschen
  - Kollisionsbehandlung (Verkettung, offene Adressierung)

## 4. Wichtige Algorithmen

### Suchen
- **Lineare Suche:** O(n)
- **Binäre Suche:** nur auf sortierten Daten, O(log n)

### Sortieren
| Algorithmus     | Worst Case | Average     | Stabil? | Bemerkung                  |
|-----------------|------------|-------------|---------|----------------------------|
| Bubblesort      | O(n²)      | O(n²)       | ja      | einfach, langsam           |
| Selectionsort   | O(n²)      | O(n²)       | nein    | einfach                    |
| Insertionsort   | O(n²)      | O(n²)       | ja      | gut bei fast sortierten Daten |
| Mergesort       | O(n log n) | O(n log n)  | ja      | benötigt Extra-Speicher    |
| Quicksort       | O(n²)      | O(n log n)  | nein    | oft in der Praxis sehr schnell |
| Heapsort        | O(n log n) | O(n log n)  | nein    | guter Worst Case           |

### Rekursion
Eine Prozedur/Funktion ruft sich selbst auf.
Immer **Abbruchbedingung** (Basisfall) nötig.
Beispiele: Fakultät, Fibonacci, Baumtraversierung, Quicksort/Mergesort.
Jede Rekursion lässt sich prinzipiell in Iteration mit explizitem Stack umwandeln.

## 5. Typische Prüfungsaufgaben

- Erklären Sie den Unterschied zwischen Stack und Queue und nennen Sie je eine Anwendung.
- Analysieren Sie die Laufzeit eines gegebenen Algorithmus in O-Notation.
- Beschreiben Sie, wie man in einem binären Suchbaum sucht, einfügt und löscht.
- Warum ist die binäre Suche schneller als die lineare – und was setzt sie voraus?
- Vergleichen Sie Array und verkettete Liste hinsichtlich Zugriff, Einfügen und Speicher.

## Anforderungsniveau – Lernorientierung

Redaktionelle Lernhilfe, keine verbindliche amtliche Zuordnung dieses Einzelthemas.

- **[gA]** Begriffe, Datenstrukturen und bekannte Algorithmen erklären und anwenden. Nutze dieses Thema insbesondere für algorithmen und datenstrukturen.
- **[eA]** Abstraktionen begründen, Komplexität analysieren, Modelle vergleichen und Sicherheits- bzw. Systemgrenzen beurteilen. Übertrage die Inhalte aus algorithmen und datenstrukturen auf ungewohnte Materialien und begründe deine Entscheidungen.
