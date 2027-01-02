# Theoretische Informatik

## Lernziele
Du kannst formale Sprachen und Automaten beschreiben, endliche Automaten analysieren und grundlegende Grenzen algorithmischer Berechenbarkeit erklären.

## 1. Formale Sprachen und Alphabete
Ein **Alphabet** ist eine endliche, nichtleere Menge von Symbolen, z. B. Σ = {0, 1}. Ein **Wort** ist eine endliche Folge von Symbolen; das leere Wort heißt ε. Die Menge aller endlichen Wörter über Σ heißt Σ*. Eine **formale Sprache** L ist eine Teilmenge von Σ*.

Beispiel: Über Σ = {0,1} ist L = {w ∈ Σ* | w endet auf 1} die Sprache aller Binärwörter, die auf 1 enden.

## 2. Endliche Automaten
Ein endlicher Automat verarbeitet eine Eingabe Zeichen für Zeichen und wechselt zwischen endlich vielen Zuständen.

Ein deterministischer endlicher Automat (DFA) besteht aus:
- Q: endliche Zustandsmenge
- Σ: Eingabealphabet
- δ: Übergangsfunktion δ: Q × Σ → Q
- q₀: Startzustand
- F: Menge akzeptierender Zustände

Ein Wort wird akzeptiert, wenn der Automat nach dem Lesen der gesamten Eingabe in einem Zustand aus F endet.

### Zustandsdiagramme
- Kreise sind Zustände.
- Ein Pfeil ohne Ursprung markiert den Startzustand.
- Doppelte Kreise markieren akzeptierende Zustände.
- Beschriftete Pfeile zeigen Übergänge bei einem Eingabesymbol.

Bei einem DFA gibt es für jeden Zustand und jedes Eingabesymbol genau einen Folgezustand.

### Beispiel: Wörter, die auf 1 enden
Für Σ = {0,1} genügen zwei Zustände:
- q₀: bisheriges Wort endet nicht auf 1 (Startzustand).
- q₁: bisheriges Wort endet auf 1 (akzeptierend).

Von q₀ führt 0 nach q₀ und 1 nach q₁. Von q₁ führt 0 nach q₀ und 1 nach q₁. Damit werden 1, 01 und 101 akzeptiert, aber ε, 0 und 110 nicht.

## 3. Nichtdeterministische Automaten
Ein nichtdeterministischer endlicher Automat (NFA) darf für ein Eingabesymbol mehrere mögliche Folgezustände besitzen oder keinen Übergang haben. Bei einem ε-NFA sind zusätzlich Übergänge ohne Verbrauch eines Eingabesymbols möglich.

Ein Wort wird akzeptiert, wenn mindestens ein möglicher Berechnungspfad nach vollständigem Lesen in einem akzeptierenden Zustand endet.

NFAs und DFAs erkennen genau dieselben Sprachen: die regulären Sprachen. Zu jedem NFA existiert ein äquivalenter DFA.

## 4. Reguläre Sprachen und Ausdrücke
Eine Sprache heißt **regulär**, wenn sie von einem endlichen Automaten erkannt werden kann.

Reguläre Ausdrücke beschreiben reguläre Sprachen:
- Konkatenation: 01 bedeutet 0 gefolgt von 1.
- Alternative: 0|1 bedeutet 0 oder 1.
- Kleene-Stern: 1* bedeutet beliebig viele (auch null) Einsen.
- Klammern gruppieren Teilausdrücke.

Beispiel: (0|1)*1 beschreibt alle Binärwörter, die auf 1 enden.

Nicht jede Sprache ist regulär. L = {0ⁿ1ⁿ | n ≥ 0} ist nicht regulär: Ein endlicher Automat kann nicht beliebig viele Nullen zählen und danach genau dieselbe Anzahl Einsen kontrollieren.

## 5. Grammatiken
Eine formale Grammatik beschreibt, wie Wörter einer Sprache erzeugt werden. Eine kontextfreie Grammatik (CFG) besteht aus Nichtterminalen, Terminalen, einem Startsymbol und Produktionsregeln.

Beispiel für L = {0ⁿ1ⁿ | n ≥ 0}:
- S → 0S1
- S → ε

Die erste Regel fügt außen eine 0 und eine 1 hinzu; die zweite beendet die Ableitung. Es entstehen ε, 01, 0011, 000111 usw.

Kontextfreie Grammatiken sind mächtiger als reguläre Grammatiken und werden unter anderem zur Beschreibung der Syntax von Programmiersprachen verwendet.

## 6. Turingmaschinen und Berechenbarkeit
Eine **Turingmaschine** ist ein abstraktes Berechnungsmodell. Sie besitzt ein Steuerwerk mit endlich vielen Zuständen und ein potenziell unbegrenztes Band, auf dem sie Symbole lesen und schreiben kann. In jedem Schritt kann sie abhängig von Zustand und gelesenem Symbol schreiben, den Kopf bewegen und den Zustand wechseln.

Eine Funktion oder ein Entscheidungsproblem heißt **berechenbar**, wenn eine Turingmaschine die geforderte Berechnung ausführen kann. Ein Entscheidungsproblem heißt **entscheidbar**, wenn ein Algorithmus für jede Eingabe korrekt Ja oder Nein liefert und immer nach endlich vielen Schritten anhält.

## 7. Das Halteproblem
Das **Halteproblem** fragt, ob ein beliebiges Programm bei einer bestimmten Eingabe irgendwann anhält. Allgemein ist dieses Problem unentscheidbar: Es gibt keinen Algorithmus, der diese Frage für jedes beliebige Programm und jede Eingabe korrekt beantwortet.

Unentscheidbarkeit bedeutet nicht, dass einzelne Fälle nicht untersucht werden können. Für bestimmte Programme oder eingeschränkte Programmklassen kann es entscheidbare Verfahren geben.

## 8. Komplexität: P und NP
Berechenbarkeit fragt, ob ein Problem algorithmisch lösbar ist. Komplexität untersucht den Ressourcenbedarf, insbesondere Zeit und Speicher.

- **P:** Entscheidungsprobleme, die deterministisch in Polynomialzeit lösbar sind.
- **NP:** Entscheidungsprobleme, bei denen eine vorgeschlagene Lösung in Polynomialzeit überprüft werden kann.

Es gilt P ⊆ NP. Ob P = NP gilt, ist ein offenes Problem; es ist weder bewiesen noch widerlegt.

Beispielidee: Eine vorgeschlagene Sudoku-Lösung lässt sich relativ effizient auf Regelkonformität prüfen. Das Finden einer Lösung kann schwieriger sein.

## 9. Typische Prüfungsaufgaben
1. Bestimme, ob ein Wort von einem gegebenen DFA akzeptiert wird.
2. Ergänze eine Übergangstabelle oder zeichne ein Zustandsdiagramm.
3. Entwickle einen DFA für eine einfache Bedingung, z. B. „endet auf 01“.
4. Erkläre den Unterschied zwischen DFA und NFA.
5. Gib an, welche Sprache ein regulärer Ausdruck beschreibt.
6. Erzeuge Wörter mit einer kontextfreien Grammatik und erläutere die Ableitung.
7. Unterscheide Berechenbarkeit, Entscheidbarkeit und Komplexität.
8. Erkläre, warum das allgemeine Halteproblem unentscheidbar ist.

## 10. Häufige Verwechslungen
- **Alphabet ≠ Sprache:** Ein Alphabet ist eine Symbolmenge; eine Sprache ist eine Menge von Wörtern.
- **DFA ≠ NFA in Ausdrucksstärke:** Beide erkennen genau die regulären Sprachen.
- **Regulär ≠ kontextfrei:** Jede reguläre Sprache ist kontextfrei, aber nicht jede kontextfreie Sprache ist regulär.
- **Unentscheidbar ≠ schwierig:** Ein schwieriges Problem kann lösbar sein; unentscheidbar bedeutet, dass kein allgemeiner immer-anhaltender Entscheider existiert.
- **P ≠ NP als bewiesene Tatsache:** Ob P = NP gilt, ist weiterhin offen.
