# Terme, Gleichungen und Ungleichungen

Lehrplanbezug: Leitidee „Algorithmus und Zahl“ (Sek I; in der Oberstufe Gleichungen n-ten Grades, Exponential- und trigonometrische Gleichungen, Newtonverfahren, Gleichungssysteme).

## 1. Terme umformen

- Kommutativgesetz: \( a+b=b+a \), \( a \cdot b = b \cdot a \)
- Assoziativgesetz: \( (a+b)+c = a+(b+c) \)
- Distributivgesetz: \( a(b+c) = ab+ac \)
- Minusklammer: \( -(a-b) = -a+b \)

### Binomische Formeln
\[
(a+b)^2 = a^2+2ab+b^2
\]
\[
(a-b)^2 = a^2-2ab+b^2
\]
\[
(a+b)(a-b) = a^2-b^2
\]
\[
(a+b)^3 = a^3+3a^2b+3ab^2+b^3
\]
\[
a^3 - b^3 = (a-b)(a^2+ab+b^2)
\]
\[
a^3 + b^3 = (a+b)(a^2-ab+b^2)
\]

### Binomischer Lehrsatz
\[
(a+b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k
\]
Dabei ist \( \binom{n}{k} = \frac{n!}{k!(n-k)!} \). Die Koeffizienten stehen im Pascalschen Dreieck.

### Bruchterme
- Kürzen nur von **Faktoren**, nie von Summanden.
- Addieren: erst Hauptnenner bilden: \( \frac{a}{b}+\frac{c}{d} = \frac{ad+bc}{bd} \)
- Dividieren: mit dem Kehrwert multiplizieren.

> **Merke:** „Aus Summen kürzen nur die Dummen.“

## 2. Potenzen, Wurzeln, Logarithmen

- \( a^m \cdot a^n = a^{m+n} \)
- \( \frac{a^m}{a^n} = a^{m-n} \)
- \( (a^m)^n = a^{m \cdot n} \)
- \( (ab)^n = a^n b^n \)
- \( a^0 = 1 \) für \( a \neq 0 \), \( a^{-n} = \frac{1}{a^n} \)
- \( a^{\frac{m}{n}} = \sqrt[n]{a^m} \) für \( a > 0 \)

Logarithmengesetze (\( u, v > 0 \), Basis \( b>0 \), \( b \neq 1 \)):

- \( \log_b (uv) = \log_b u + \log_b v \)
- \( \log_b \frac{u}{v} = \log_b u - \log_b v \)
- \( \log_b u^r = r \cdot \log_b u \)
- Basiswechsel: \( \log_b u = \frac{\ln u}{\ln b} \)

> **Merke:** \( \sqrt{x^2} = |x| \), nicht einfach \( x \). Und \( \sqrt{a+b} \) ist im Allgemeinen **nicht** \( \sqrt{a}+\sqrt{b} \).

## 3. Äquivalenzumformungen

Erlaubt: auf beiden Seiten denselben Term addieren/subtrahieren; mit einer Zahl **ungleich 0** multiplizieren oder dividieren.

Nicht automatisch äquivalent: **Quadrieren** (kann Scheinlösungen erzeugen) und Teilen durch einen Term mit \( x \) (kann Lösungen verlieren).

### Satz vom Nullprodukt
Ein Produkt ist genau dann 0, wenn mindestens ein Faktor 0 ist.

Beispiel: \( x^3 = 4x \) wird zu \( x(x-2)(x+2)=0 \), also \( x \in \{-2; 0; 2\} \). Wer durch \( x \) teilt, verliert die Lösung 0.

## 4. Lineare Gleichungen und Gleichungssysteme

\( ax+b=0 \) mit \( a \neq 0 \) hat die Lösung \( x=-\frac{b}{a} \).

Verfahren für Systeme: Gleichsetzen, Einsetzen, Addieren, Gauß-Algorithmus.

Ein lineares Gleichungssystem hat **genau eine**, **keine** oder **unendlich viele** Lösungen.

- Unterbestimmt: weniger Gleichungen als Unbekannte (nie genau eine Lösung).
- Überbestimmt: mehr Gleichungen als Unbekannte (oft widersprüchlich).

### Beispiel Gauß
\[
\begin{align*}
x+y+z &= 6 \\
2x-y+z &= 3 \\
x+2y-z &= 2
\end{align*}
\]
II − 2·I ergibt \( -3y - z = -9 \). III − I ergibt \( y - 2z = -4 \). Daraus folgt \( y=2 \), \( z=3 \), \( x=1 \).

## 5. Quadratische Gleichungen

### abc-Formel (Mitternachtsformel)
Für \( ax^2+bx+c=0 \), \( a \neq 0 \):
\[
x_{1,2} = \frac{-b \pm \sqrt{b^2-4ac}}{2a}
\]

### pq-Formel
Für die Normalform \( x^2+px+q=0 \):
\[
x_{1,2} = -\frac{p}{2} \pm \sqrt{\left(\frac{p}{2}\right)^2 - q}
\]

### Diskriminante \( D = b^2-4ac \)
- \( D>0 \): zwei reelle Lösungen
- \( D=0 \): eine (doppelte) Lösung
- \( D<0 \): keine reelle Lösung, zwei komplexe

### Satz von Vieta
Für \( x^2+px+q=0 \) gilt \( x_1+x_2=-p \) und \( x_1 \cdot x_2 = q \).

### Herleitung (quadratische Ergänzung)
\[
x^2+px = -q
\]
\[
\left(x+\frac{p}{2}\right)^2 = \frac{p^2}{4}-q
\]
Wurzelziehen liefert die pq-Formel.

> **Merke:** Vor der pq-Formel durch den Faktor vor \( x^2 \) teilen. Die Vorzeichen von p und q mitnehmen.

## 6. Gleichungen höheren Grades

### Ausklammern und Substitution
Biquadratisch: \( x^4-5x^2+4=0 \). Setze \( z=x^2 \): \( z^2-5z+4=0 \), also \( z=1 \) oder \( z=4 \). Lösungen: \( x=\pm 1, \pm 2 \).

### Raten und Polynomdivision
Hat ein Polynom mit ganzzahligen Koeffizienten und Leitkoeffizient 1 eine ganzzahlige Nullstelle, so teilt sie das Absolutglied.

Beispiel: \( x^3-6x^2+11x-6 \). \( x=1 \) ist Nullstelle. Division durch \( (x-1) \) ergibt \( x^2-5x+6 \). Also \( (x-1)(x-2)(x-3) \).

## 7. Kubische Gleichungen: Cardanische Formel (über dem Lehrplan)

**Schritt 1: Reduzierte Form.** Aus \( ax^3+bx^2+cx+d=0 \) wird mit \( x = t - \frac{b}{3a} \):
\[
t^3+pt+q=0
\]
mit
\[
p = \frac{3ac-b^2}{3a^2}
\]
\[
q = \frac{2b^3-9abc+27a^2d}{27a^3}
\]

**Schritt 2: Diskriminante.**
\[
\Delta = \left(\frac{q}{2}\right)^2 + \left(\frac{p}{3}\right)^3
\]

**Schritt 3: Cardano.**
\[
t = \sqrt[3]{-\frac{q}{2}+\sqrt{\Delta}} + \sqrt[3]{-\frac{q}{2}-\sqrt{\Delta}}
\]

- \( \Delta>0 \): eine reelle und zwei komplex konjugierte Lösungen
- \( \Delta=0 \): nur reelle Lösungen, mindestens zwei gleich
- \( \Delta<0 \): drei verschiedene reelle Lösungen („casus irreducibilis“)

Im Fall \( \Delta<0 \) (dann ist \( p<0 \)) rechnet man trigonometrisch:
\[
t_k = 2\sqrt{-\frac{p}{3}} \cos\left(\frac{1}{3}\arccos\left(\frac{3q}{2p}\sqrt{-\frac{3}{p}}\right) - \frac{2\pi k}{3}\right)
\]
mit \( k=0,1,2 \).

Beispiel: \( t^3+6t-20=0 \). Hier ist \( \Delta = 100+8 = 108 \) und \( t = \sqrt[3]{10+\sqrt{108}} + \sqrt[3]{10-\sqrt{108}} = 2 \).


### Gleichungen 4. Grades: Methode von Ferrari (über dem Lehrplan)

**Schritt 1: Reduzieren.** Aus \( ax^4+bx^3+cx^2+dx+e=0 \) wird mit \( x = y - \frac{b}{4a} \):
\[
y^4+py^2+qy+r=0
\]
\[
p = \frac{8ac-3b^2}{8a^2}
\]
\[
q = \frac{b^3-4abc+8a^2d}{8a^3}
\]
\[
r = \frac{-3b^4+256a^3e-64a^2bd+16ab^2c}{256a^4}
\]

Ist \( q=0 \), ist die Gleichung biquadratisch: \( z=y^2 \) setzen.

**Schritt 2: Quadratisch ergänzen** mit einer noch unbekannten Zahl \( m \):
\[
\left(y^2+\frac{p}{2}+m\right)^2 = 2my^2 - qy + m^2+mp+\frac{p^2}{4}-r
\]

**Schritt 3: Kubische Resolvente.** Die rechte Seite ist ein vollständiges Quadrat, wenn ihre Diskriminante 0 ist:
\[
8m^3+8pm^2+(2p^2-8r)m-q^2=0
\]
Eine Lösung \( m \neq 0 \) bestimmt man mit Cardano oder durch Probieren.

**Schritt 4: Zwei quadratische Gleichungen.**
\[
y^2+\frac{p}{2}+m = \pm\left(\sqrt{2m}\, y - \frac{q}{2\sqrt{2m}}\right)
\]

**Alle vier Lösungen in einer Formel:**
\[
y = \frac{\pm_1\sqrt{2m} \pm_2 \sqrt{-\left(2p+2m \pm_1 \frac{\sqrt{2}\, q}{\sqrt{m}}\right)}}{2}
\]
Die beiden Zeichen mit Index 1 sind immer gleich, das Zeichen mit Index 2 ist frei.

**Beispiel:** \( y^4+4y-1=0 \), also \( p=0 \), \( q=4 \), \( r=-1 \). Die Resolvente \( 8m^3+8m-16=0 \) hat die Lösung \( m=1 \). Damit:
\[
y^2+1 = \pm(\sqrt{2}\, y - \sqrt{2})
\]
Die reellen Lösungen sind
\[
y = \frac{-\sqrt{2} \pm \sqrt{4\sqrt{2}-2}}{2}
\]
also \( y \approx 0{,}249 \) und \( y \approx -1{,}663 \). Die anderen zwei sind komplex.

Ab Grad 5 gibt es **keine** allgemeine Formel mit Wurzeln (Satz von Abel-Ruffini).

## 8. Exponential-, Logarithmus- und Wurzelgleichungen

- \( a^x = b \) hat für \( a>0 \), \( a \neq 1 \), \( b>0 \) die Lösung \( x = \frac{\ln b}{\ln a} \).
- Substitution: \( e^{2x}-3e^x+2=0 \) mit \( z=e^x \): \( z=1 \) oder \( z=2 \), also \( x=0 \) oder \( x=\ln 2 \).
- \( \ln x = c \) bedeutet \( x=e^c \).

Wurzelgleichung: \( \sqrt{x+2} = x \). Quadrieren: \( x^2-x-2=0 \), also \( x=2 \) oder \( x=-1 \). Probe: nur \( x=2 \) stimmt.

## 9. Trigonometrische Gleichungen

- \( \sin x = c \) (\( |c| \le 1 \)): \( x = \arcsin c + 2\pi k \) oder \( x = \pi - \arcsin c + 2\pi k \)
- \( \cos x = c \): \( x = \pm \arccos c + 2\pi k \)
- \( \tan x = c \): \( x = \arctan c + \pi k \)

mit \( k \in \mathbb{Z} \).

> **Merke:** Der Taschenrechner liefert nur **eine** Lösung. Die anderen folgen aus Symmetrie und Periode.

## 10. Näherungsverfahren

### Grafisches Lösen
Lösungen von \( f(x)=g(x) \) sind die x-Werte der Schnittpunkte beider Graphen. Abgelesene Werte sind Näherungen: durch Einsetzen prüfen.

### Newtonverfahren
\[
x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}
\]
Beispiel \( f(x)=x^2-2 \), Start 1,5: \( x_1 = 1{,}41667 \), \( x_2 = 1{,}41422 \).

Versagt, wenn \( f'(x_n)=0 \) ist oder der Startwert ungünstig liegt.

### Bisektion
Ist \( f \) stetig und wechselt das Vorzeichen auf \( [a;b] \), liegt dort eine Nullstelle. Intervall halbieren und die Hälfte mit Vorzeichenwechsel behalten.

## 11. Ungleichungen und Beträge

- Multiplizieren oder Teilen mit einer **negativen** Zahl dreht das Zeichen um.
- Quadratische Ungleichung: Nullstellen bestimmen, dann Parabelöffnung betrachten. \( x^2-4<0 \) gilt für \( -2<x<2 \).
- Betrag: \( |x-a| < r \) bedeutet \( a-r < x < a+r \).
- \( |x| = c \) mit \( c>0 \) hat die Lösungen \( \pm c \).
- Dreiecksungleichung: \( |a+b| \le |a|+|b| \)

## 12. Prüfungsaufgaben mit Lösung

**Aufgabe 1:** Löse \( 2x^2-4x-6=0 \).
Lösung: durch 2 teilen, \( x^2-2x-3=0 \), also \( x=3 \) oder \( x=-1 \).

**Aufgabe 2:** Für welche \( k \) hat \( x^2+kx+9=0 \) genau eine Lösung?
Lösung: \( D = k^2-36 = 0 \), also \( k = \pm 6 \).

**Aufgabe 3:** Löse \( e^{x}(x^2-4)=0 \).
Lösung: \( e^x \) ist nie 0, also \( x=\pm 2 \).

## Anforderungsniveau – Lernorientierung

Redaktionelle Lernhilfe, keine verbindliche amtliche Zuordnung dieses Einzelthemas.

- **[gA]** Standardverfahren und bekannte Modelltypen sicher auswählen, sauber rechnen und Ergebnisse im Kontext deuten. Nutze dieses Thema insbesondere für terme gleichungen ungleichungen.
- **[eA]** Mehrere Themen verknüpfen, Modellannahmen kritisch prüfen und Lösungswege oder Verallgemeinerungen begründen. Übertrage die Inhalte aus terme gleichungen ungleichungen auf ungewohnte Materialien und begründe deine Entscheidungen.
