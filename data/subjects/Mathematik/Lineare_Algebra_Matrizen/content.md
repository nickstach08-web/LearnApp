# Lineare Algebra und Matrizen

Lehrplanbezug: Gleichungssysteme und Koeffizientenmatrix stehen in den Fachanforderungen. Determinanten, Abbildungsmatrizen, Übergangsprozesse und Eigenwerte sind hier **Vertiefung**.

## 1. Matrizen

Eine \( m\times n \)-Matrix hat \( m \) Zeilen und \( n \) Spalten.

> **Merke:** „Zeile zuerst, Spalte später.“

- Addieren: elementweise, nur bei gleichem Format
- Transponieren: Zeilen und Spalten tauschen
- Multiplizieren: \( A B \) nur, wenn Spaltenzahl von \( A \) = Zeilenzahl von \( B \); „Zeile mal Spalte“

\[
\begin{pmatrix} a & b \\ c & d \end{pmatrix} \begin{pmatrix} e \\ f \end{pmatrix} = \begin{pmatrix} ae+bf \\ ce+df \end{pmatrix}
\]

Zeilen einer Matrix sind hier durch „;“ getrennt.

- \( (AB)C = A(BC) \)
- Im Allgemeinen ist \( AB \neq BA \)
- \( (AB)^T = B^T A^T \)

## 2. Gauß-Algorithmus

Erlaubt: Zeilen tauschen, eine Zeile mit einer Zahl ungleich 0 multiplizieren, ein Vielfaches einer Zeile zu einer anderen addieren.

Ziel: Stufenform.

- Zeile „0 = 5“: keine Lösung
- Weniger Stufen als Unbekannte (ohne Widerspruch): unendlich viele Lösungen, Parameter wählen
- Sonst: genau eine Lösung

## 3. Determinante

2×2:
\[
\det \begin{pmatrix} a & b \\ c & d \end{pmatrix} = ad-bc
\]
3×3 (Regel von Sarrus): drei Diagonalprodukte nach rechts addieren, drei nach links subtrahieren. Gilt **nur** für 3×3.

- \( \det(AB)=\det A\cdot\det B \)
- \( \det A \neq 0 \) genau dann, wenn \( A \) invertierbar ist

## 4. Inverse

\[
\begin{pmatrix} a & b \\ c & d \end{pmatrix}^{-1} = \frac{1}{ad-bc} \begin{pmatrix} d & -b \\ -c & a \end{pmatrix}
\]
Dann ist \( \vec{x}=A^{-1}\vec{b} \) die Lösung von \( A\vec{x}=\vec{b} \).

## 5. Abbildungsmatrizen der Ebene

Die Spalten sind die Bilder der Einheitsvektoren.

- Drehung um \( \alpha \):
\[
\begin{pmatrix} \cos\alpha & -\sin\alpha \\ \sin\alpha & \cos\alpha \end{pmatrix}
\]
- Spiegelung an der x-Achse:
\[
\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}
\]
- Streckung mit Faktor \( k \):
\[
\begin{pmatrix} k & 0 \\ 0 & k \end{pmatrix}
\]

## 6. Übergangsprozesse

Zustandsvektor: \( \vec{v}_{n+1}=M\vec{v}_n \). Bei stochastischen Matrizen (Spalten summieren sich zu 1) löst die stationäre Verteilung \( M\vec{v}=\vec{v} \).

## 7. Eigenwerte und Eigenvektoren

\[
A\vec{v}=\lambda\vec{v}
\]
mit \( \vec{v}\neq\vec{0} \). Charakteristische Gleichung: \( \det(A-\lambda E)=0 \).

Für 2×2: \( \lambda^2 - (a+d)\lambda + (ad-bc) = 0 \).

## 8. Aufgaben mit Lösung

**Aufgabe 1:** Determinante der Matrix mit Zeilen (2; 1) und (1; 1).
Lösung: 1.

**Aufgabe 2:** Eigenwerte der Diagonalmatrix mit Einträgen 2 und 3.
Lösung: 2 und 3.

## Anforderungsniveau – Lernorientierung

Redaktionelle Lernhilfe, keine verbindliche amtliche Zuordnung dieses Einzelthemas.

- **[gA]** Standardverfahren und bekannte Modelltypen sicher auswählen, sauber rechnen und Ergebnisse im Kontext deuten. Nutze dieses Thema insbesondere für lineare algebra matrizen.
- **[eA]** Mehrere Themen verknüpfen, Modellannahmen kritisch prüfen und Lösungswege oder Verallgemeinerungen begründen. Übertrage die Inhalte aus lineare algebra matrizen auf ungewohnte Materialien und begründe deine Entscheidungen.
