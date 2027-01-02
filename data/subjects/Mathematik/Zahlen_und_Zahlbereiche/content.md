# Zahlen und Zahlbereiche

Lehrplanbezug: Sek I, Leitidee „Zahl“ (Brüche, Prozente, reelle Zahlen, Potenzen, Logarithmen). Abschnitte zu Abzählbarkeit gehen über den Lehrplan hinaus.

## 1. Die Zahlbereiche

\[
\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R} \subset \mathbb{C}
\]

| Menge | Inhalt | neu möglich |
|---|---|---|
| ℕ | 1, 2, 3, … | Addieren, Multiplizieren |
| ℤ | …, −1, 0, 1, … | Subtrahieren |
| ℚ | Brüche p/q | Dividieren (außer durch 0) |
| ℝ | alle Punkte der Zahlengeraden | Grenzwerte |
| ℂ | a + bi | alle Polynomgleichungen |

In der Schule wird die Null oft zu \( \mathbb{N} \) gezählt; die Schreibweise auf dem Aufgabenblatt beachten.

## 2. Teilbarkeit

- Primzahl: genau zwei Teiler (1 ist **keine** Primzahl)
- Jede natürliche Zahl größer 1 hat eine eindeutige Primfaktorzerlegung
- Teilbar durch 3 oder 9: Quersumme teilbar durch 3 oder 9
- Teilbar durch 4: die letzten zwei Ziffern bilden eine durch 4 teilbare Zahl
- \( \operatorname{ggT}(a,b)\cdot \operatorname{kgV}(a,b) = a\cdot b \)

### Euklidischer Algorithmus
ggT(48, 18): 48 = 2·18 + 12, 18 = 1·12 + 6, 12 = 2·6 + 0. Also ist der ggT 6.

## 3. Brüche und Dezimalzahlen

- Jede rationale Zahl ist als Dezimalzahl abbrechend oder periodisch.
- Jede irrationale Zahl ist nicht abbrechend und nicht periodisch.
- Periode in Bruch: \( 0{,}\overline{27} = \frac{27}{99} = \frac{3}{11} \)

> **Merke:** \( 0{,}\overline{9} = 1 \). Das ist exakt, keine Näherung.

## 4. Irrationalität von √2 (Widerspruchsbeweis)

Angenommen \( \sqrt{2}=\frac{p}{q} \), vollständig gekürzt. Dann ist \( p^2=2q^2 \), also \( p \) gerade: \( p=2m \). Damit \( q^2=2m^2 \), also auch \( q \) gerade. Widerspruch zur Kürzung.

## 5. Vollständigkeit und Mächtigkeit

- \( \mathbb{Q} \) liegt dicht: zwischen zwei Zahlen liegt immer eine weitere.
- \( \mathbb{R} \) ist vollständig: jede Cauchy-Folge konvergiert in \( \mathbb{R} \).
- \( \mathbb{N} \), \( \mathbb{Z} \), \( \mathbb{Q} \) sind abzählbar.
- \( \mathbb{R} \) ist überabzählbar (Cantors Diagonalargument).

## 6. Prozente und Zinsen

- Prozentwert: \( W = G \cdot \frac{p}{100} \)
- Erhöhung um p %: Faktor \( 1+\frac{p}{100} \)
- Zinseszins: \( K_n = K_0 \left(1+\frac{p}{100}\right)^n \)

> **Merke:** +20 % und danach −20 % ergibt −4 %, nicht 0.

## 7. Zuordnungen

- Proportional: \( y=kx \), Quotient konstant
- Antiproportional: \( y=\frac{k}{x} \), Produkt konstant

## 8. Runden und wissenschaftliche Schreibweise

- \( a\cdot 10^n \) mit \( 1\le |a|<10 \)
- Erst am Ende runden
- Ergebnisse nicht genauer angeben als die Eingangswerte

## 9. Folgen und Reihen

- Arithmetisch: \( a_n = a_1+(n-1)d \), Summe \( \frac{n}{2}(a_1+a_n) \)
- Geometrisch: \( a_n=a_1 q^{n-1} \), Summe \( a_1\frac{1-q^n}{1-q} \) für \( q\neq 1 \)
- Unendliche geometrische Reihe für \( |q|<1 \): \( \frac{a_1}{1-q} \)
- Gauß: \( 1+2+\dots+n = \frac{n(n+1)}{2} \)

## 10. Vollständige Induktion

- Induktionsanfang: Aussage für \( n=1 \) zeigen.
- Induktionsschritt: aus der Aussage für \( n \) die für \( n+1 \) folgern.

Beispiel: \( \frac{n(n+1)}{2} + (n+1) = \frac{(n+1)(n+2)}{2} \).

## 11. Aufgaben mit Lösung

**Aufgabe 1:** Schreibe \( 0{,}\overline{3} \) als Bruch.
Lösung: \( \frac{1}{3} \).

**Aufgabe 2:** 1000 € zu 3 % für 2 Jahre.
Lösung: 1060,90 €.

**Aufgabe 3:** Berechne \( 1+2+\dots+100 \).
Lösung: 5050.

## Anforderungsniveau – Lernorientierung

Redaktionelle Lernhilfe, keine verbindliche amtliche Zuordnung dieses Einzelthemas.

- **[gA]** Standardverfahren und bekannte Modelltypen sicher auswählen, sauber rechnen und Ergebnisse im Kontext deuten. Nutze dieses Thema insbesondere für zahlen und zahlbereiche.
- **[eA]** Mehrere Themen verknüpfen, Modellannahmen kritisch prüfen und Lösungswege oder Verallgemeinerungen begründen. Übertrage die Inhalte aus zahlen und zahlbereiche auf ungewohnte Materialien und begründe deine Entscheidungen.
