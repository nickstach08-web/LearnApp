# Analytische Geometrie und Vektoren

Lehrplanbezug: Leitideen „Raum und Form“ und „Messen“. Einführungsphase: Vektoren, Geraden, Ebenen, Lagebeziehungen. Q1: Skalar- und Vektorprodukt, Abstände. Q2: Kreis und Kugel.

## 1. Vektoren

Ein Vektor beschreibt eine Verschiebung. Der Ortsvektor zeigt vom Ursprung zu einem Punkt. Schreibweise hier: \( (a_1 | a_2 | a_3) \) steht für den Spaltenvektor.

- Verbindungsvektor: \( \vec{AB} = \vec{b}-\vec{a} \) („Spitze minus Fuß“)
- Betrag: \( |\vec{a}| = \sqrt{a_1^2+a_2^2+a_3^2} \)
- Einheitsvektor: \( \vec{a}_0 = \frac{\vec{a}}{|\vec{a}|} \)
- Mittelpunkt: \( \vec{m} = \frac{1}{2}(\vec{a}+\vec{b}) \)
- Schwerpunkt eines Dreiecks: \( \vec{s} = \frac{1}{3}(\vec{a}+\vec{b}+\vec{c}) \)

### Lineare Abhängigkeit
- Zwei Vektoren sind **kollinear**, wenn einer ein Vielfaches des anderen ist.
- Drei Vektoren sind **komplanar**, wenn sie linear abhängig sind.
- Linear unabhängig: \( r\vec{a}+s\vec{b}+t\vec{c}=\vec{0} \) nur für \( r=s=t=0 \).

## 2. Skalarprodukt

\[
\vec{a} \cdot \vec{b} = a_1b_1+a_2b_2+a_3b_3 = |\vec{a}|\,|\vec{b}| \cos\varphi
\]

- Orthogonal genau dann, wenn \( \vec{a}\cdot\vec{b}=0 \) (für Vektoren ungleich dem Nullvektor)
- Winkel: \( \cos\varphi = \frac{\vec{a}\cdot\vec{b}}{|\vec{a}|\,|\vec{b}|} \)
- Projektion von \( \vec{a} \) auf \( \vec{b} \): \( \frac{\vec{a}\cdot\vec{b}}{|\vec{b}|^2}\,\vec{b} \)

> **Merke:** Das Skalarprodukt ist eine **Zahl**, das Vektorprodukt ein **Vektor**.

## 3. Vektorprodukt und Spatprodukt

\[
\vec{a}\times\vec{b} = (a_2b_3-a_3b_2 \,|\, a_3b_1-a_1b_3 \,|\, a_1b_2-a_2b_1)
\]

- Steht senkrecht auf \( \vec{a} \) und \( \vec{b} \)
- \( \vec{a}\times\vec{b} = -(\vec{b}\times\vec{a}) \)
- Fläche Parallelogramm: \( |\vec{a}\times\vec{b}| \), Dreieck: die Hälfte
- Spatvolumen: \( V = |(\vec{a}\times\vec{b})\cdot\vec{c}| \)
- Dreiseitige Pyramide: \( V = \frac{1}{6}|(\vec{a}\times\vec{b})\cdot\vec{c}| \)

> **Merke:** Rechte-Hand-Regel: Daumen \( \vec{a} \), Zeigefinger \( \vec{b} \), Mittelfinger \( \vec{a}\times\vec{b} \).

## 4. Geraden

\[
g: \vec{x} = \vec{p} + t\,\vec{u}
\]
\( \vec{p} \) ist der Stützvektor, \( \vec{u} \neq \vec{0} \) der Richtungsvektor.

**Punktprobe:** Punkt einsetzen; jede Koordinate muss dasselbe \( t \) liefern.

### Lage zweier Geraden
| Richtungen | gemeinsamer Punkt | Lage |
|---|---|---|
| kollinear | ja | identisch |
| kollinear | nein | echt parallel |
| nicht kollinear | ja | schneiden sich |
| nicht kollinear | nein | windschief |

Spurpunkte: Schnittpunkte mit den Koordinatenebenen (eine Koordinate gleich 0 setzen).

## 5. Ebenen

- Parameterform: \( \vec{x}=\vec{p}+s\vec{u}+t\vec{v} \)
- Normalenform: \( \vec{n}\cdot(\vec{x}-\vec{p})=0 \)
- Koordinatenform: \( ax+by+cz=d \) mit \( \vec{n}=(a|b|c) \)
- Achsenabschnittsform: \( \frac{x}{r}+\frac{y}{s}+\frac{z}{t}=1 \)

**Parameter → Koordinatenform:** \( \vec{n}=\vec{u}\times\vec{v} \), dann \( d=\vec{n}\cdot\vec{p} \).

> **Merke:** Drei Punkte legen nur dann eine Ebene fest, wenn sie **nicht** auf einer Geraden liegen.

## 6. Lagebeziehungen

### Gerade und Ebene
Gerade in die Koordinatenform einsetzen:

- genau ein \( t \): Schnittpunkt
- Widerspruch: parallel
- immer wahr: Gerade liegt in der Ebene

### Zwei Ebenen
- Normalen nicht kollinear: Schnittgerade
- Normalen kollinear: identisch oder parallel

## 7. Winkel

- Gerade/Gerade: \( \cos\varphi = \frac{|\vec{u}\cdot\vec{v}|}{|\vec{u}|\,|\vec{v}|} \)
- Ebene/Ebene: dieselbe Formel mit den Normalen
- Gerade/Ebene: \( \sin\varphi = \frac{|\vec{u}\cdot\vec{n}|}{|\vec{u}|\,|\vec{n}|} \)

> **Merke:** Nur bei Gerade–Ebene steht der **Sinus**.

## 8. Abstände

### Punkt–Ebene (Hessesche Normalenform)
\[
d = \frac{|ap_1+bp_2+cp_3-d_0|}{\sqrt{a^2+b^2+c^2}}
\]
für die Ebene \( ax+by+cz=d_0 \).

### Punkt–Gerade
\[
d = \frac{|(\vec{q}-\vec{p})\times\vec{u}|}{|\vec{u}|}
\]

### Windschiefe Geraden
\[
d = \frac{|(\vec{q}-\vec{p})\cdot\vec{n}|}{|\vec{n}|}
\]
mit \( \vec{n}=\vec{u}\times\vec{v} \).

### Lotfußpunktverfahren
Allgemeinen Geradenpunkt \( F_t \) ansetzen und \( (\vec{F_t}-\vec{q})\cdot\vec{u}=0 \) lösen.

## 9. Spiegelungen
- An einem Punkt \( Z \): \( \vec{p}' = 2\vec{z}-\vec{p} \)
- An Ebene oder Gerade: erst Lotfußpunkt \( F \), dann \( \vec{p}' = 2\vec{f}-\vec{p} \)

## 10. Kreis und Kugel

- Kreis: \( (x-m_1)^2+(y-m_2)^2=r^2 \)
- Kugel: \( (\vec{x}-\vec{m})^2 = r^2 \)

Mit \( d \) = Abstand des Mittelpunkts von der Ebene:

- \( d<r \): Schnittkreis mit Radius \( \sqrt{r^2-d^2} \)
- \( d=r \): Berührpunkt (Tangentialebene)
- \( d>r \): kein gemeinsamer Punkt

Tangentialebene im Kugelpunkt \( B \):
\[
(\vec{b}-\vec{m})\cdot(\vec{x}-\vec{m}) = r^2
\]

## 11. Prüfungsaufgaben mit Lösung

**Aufgabe 1:** \( A(1|0|0) \), \( B(0|1|0) \), \( C(0|0|1) \). Koordinatenform?
Lösung: \( x+y+z=1 \).

**Aufgabe 2:** Abstand von \( (0|0|0) \) zu dieser Ebene.
Lösung: \( \frac{1}{\sqrt{3}} \).

**Aufgabe 3:** Sind \( (1|2|2) \) und \( (2|1|-2) \) orthogonal?
Lösung: \( 2+2-4=0 \), also ja.

## Anforderungsniveau – Lernorientierung

Redaktionelle Lernhilfe, keine verbindliche amtliche Zuordnung dieses Einzelthemas.

- **[gA]** Standardverfahren und bekannte Modelltypen sicher auswählen, sauber rechnen und Ergebnisse im Kontext deuten. Nutze dieses Thema insbesondere für analytische geometrie vektoren.
- **[eA]** Mehrere Themen verknüpfen, Modellannahmen kritisch prüfen und Lösungswege oder Verallgemeinerungen begründen. Übertrage die Inhalte aus analytische geometrie vektoren auf ungewohnte Materialien und begründe deine Entscheidungen.
