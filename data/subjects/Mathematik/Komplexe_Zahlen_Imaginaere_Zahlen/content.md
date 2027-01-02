# Komplexe Zahlen und Imaginäre Zahlen

> **Hinweis zum Lehrplan**: Imaginäre und komplexe Zahlen gehören in den meisten Bundesländern **nicht** zum verbindlichen Kerncurriculum der Sekundarstufe I oder der Einführungsphase. Sie erscheinen teilweise in Leistungskursen der Oberstufe oder als Vertiefung / Wahlthema. Hier werden sie **vollständig und korrekt** behandelt, weil sie fundamental für höhere Mathematik, Physik und Technik sind.

## 1. Warum braucht man sie?

Die Gleichung \( x^2 = -1 \) hat in den reellen Zahlen **keine Lösung**.  
Man erweitert die Zahlenmenge um eine neue Zahl \( i \), definiert durch:

\[
i^2 = -1 \quad \text{bzw.} \quad i \text{ ist eine Lösung von } x^2 = -1
\]

Diese Zahl heißt **imaginäre Einheit**.

## 2. Definition der komplexen Zahlen

Eine **komplexe Zahl** \( z \) hat die Form:

\[
z = a + bi
\]

wobei:
- \( a \in \mathbb{R} \) der **Realteil** (\( \operatorname{Re}(z) = a \))
- \( b \in \mathbb{R} \) der **Imaginärteil** (\( \operatorname{Im}(z) = b \))
- \( i \) die imaginäre Einheit mit \( i^2 = -1 \)

Die Menge aller komplexen Zahlen wird mit \( \mathbb{C} \) bezeichnet.

**Beispiele:**
- \( 3 + 4i \)
- \( -2 + 0i = -2 \) (reelle Zahl)
- \( 0 + 5i = 5i \) (rein imaginär)
- \( 0 + 0i = 0 \)

## 3. Rechenregeln

### Addition und Subtraktion
\[
(a + bi) + (c + di) = (a + c) + (b + d)i
\]

### Multiplikation
\[
(a + bi)(c + di) = ac + adi + bci + bdi^2 = (ac - bd) + (ad + bc)i
\]
(weil \( i^2 = -1 \))

### Division
Man erweitert mit dem **Konjugierten** des Nenners:

Das **konjugiert Komplexe** von \( z = a + bi \) ist \( \overline{z} = a - bi \).

\[
\frac{a + bi}{c + di} = \frac{(a + bi)(c - di)}{(c + di)(c - di)} = \frac{(ac + bd) + (bc - ad)i}{c^2 + d^2}
\]

### Potenzen von \( i \)
\[
\begin{align*}
i^0 &= 1 \\
i^1 &= i \\
i^2 &= -1 \\
i^3 &= -i \\
i^4 &= 1 \\
i^5 &= i \quad \text{(periodisch mit Periode 4)}
\end{align*}
\]

## 4. Geometrische Darstellung (Gaußsche Zahlenebene)

Jede komplexe Zahl \( z = a + bi \) entspricht dem Punkt \( (a|b) \) in der Ebene.

- Horizontal: Realteil
- Vertikal: Imaginärteil

Der **Betrag** (Abstand vom Ursprung):

\[
|z| = \sqrt{a^2 + b^2}
\]

**Argument** (Winkel zur positiven Realachse):

\[
\arg(z) = \varphi \quad \text{mit} \quad \tan \varphi = \frac{b}{a}
\]
(unter Beachtung des Quadranten)

## 5. Polarform (trigonometrische Form)

\[
z = r (\cos \varphi + i \sin \varphi)
\]

wobei \( r = |z| \).

Mit der **Eulerschen Formel** (sehr wichtig):

\[
e^{i\varphi} = \cos \varphi + i \sin \varphi
\]

wird daraus die elegante Form:

\[
z = r \cdot e^{i\varphi}
\]

### Multiplikation in Polarform
\[
z_1 \cdot z_2 = r_1 r_2 \cdot e^{i(\varphi_1 + \varphi_2)}
\]
→ Beträge multiplizieren, Argumente addieren.

### Potenzieren (Formel von Moivre)
\[
[r (\cos \varphi + i \sin \varphi)]^n = r^n (\cos (n\varphi) + i \sin (n\varphi))
\]

## 6. Wurzeln komplexer Zahlen

Die Gleichung \( z^n = w \) hat in \( \mathbb{C} \) **immer genau \( n \) Lösungen** (Fundamentalsatz der Algebra).

## 7. Fundamentalsatz der Algebra

Jedes nicht-konstante Polynom mit komplexen Koeffizienten hat in \( \mathbb{C} \) mindestens eine Nullstelle.  
Daraus folgt: Ein Polynom vom Grad \( n \) zerfällt vollständig in Linearfaktoren über \( \mathbb{C} \).

## 8. Anwendungen (über den Schulstoff hinaus)

- Elektrotechnik (Wechselstrom, Impedanz)
- Quantenmechanik
- Signalverarbeitung und Fourier-Transformation
- Fraktale (Mandelbrot-Menge)
- Differentialgleichungen

## 9. Wichtige Identitäten

\[
\begin{align*}
\overline{z_1 + z_2} &= \overline{z_1} + \overline{z_2} \\
\overline{z_1 \cdot z_2} &= \overline{z_1} \cdot \overline{z_2} \\
|z|^2 &= z \cdot \overline{z} \\
\operatorname{Re}(z) &= \frac{z + \overline{z}}{2} \\
\operatorname{Im}(z) &= \frac{z - \overline{z}}{2i}
\end{align*}
\]

## 10. Quadratische Gleichungen und Einheitswurzeln

Für reelle Koeffizienten und \( D<0 \):
\[
x_{1,2} = \frac{-b \pm i\sqrt{|D|}}{2a}
\]
Die n-ten Wurzeln aus \( w = r e^{i\varphi} \) sind
\[
z_k = \sqrt[n]{r} \cdot e^{i\frac{\varphi + 2\pi k}{n}}
\]
mit \( k = 0, \dots, n-1 \). Sie bilden ein regelmäßiges n-Eck.

> **Merke:** \( \sqrt{ab} = \sqrt{a}\sqrt{b} \) gilt nicht für negative a und b: \( i \cdot i = -1 \), nicht 1.

---

## Anforderungsniveau – Lernorientierung

Redaktionelle Lernhilfe, keine verbindliche amtliche Zuordnung dieses Einzelthemas.

- **[gA]** Standardverfahren und bekannte Modelltypen sicher auswählen, sauber rechnen und Ergebnisse im Kontext deuten. Nutze dieses Thema insbesondere für komplexe zahlen imaginaere zahlen.
- **[eA]** Mehrere Themen verknüpfen, Modellannahmen kritisch prüfen und Lösungswege oder Verallgemeinerungen begründen. Übertrage die Inhalte aus komplexe zahlen imaginaere zahlen auf ungewohnte Materialien und begründe deine Entscheidungen.
