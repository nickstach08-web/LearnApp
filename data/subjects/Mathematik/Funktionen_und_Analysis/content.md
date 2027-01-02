# Funktionen und Analysis

Lehrplanbezug: Leitideen „Messen“ und „Funktionaler Zusammenhang“. Einführungsphase: Differenzialrechnung, Extrem- und Wendepunkte. Q1: Integralrechnung, e-Funktion. Q2: Funktionenscharen.

## 1. Grundlagen

Eine Funktion ordnet jedem \( x \) der Definitionsmenge genau einen Wert \( f(x) \) zu.

- Nullstelle: \( f(x)=0 \). y-Achsenabschnitt: \( f(0) \).
- Achsensymmetrie zur y-Achse: \( f(-x)=f(x) \)
- Punktsymmetrie zum Ursprung: \( f(-x)=-f(x) \)

Bei **ganzrationalen** Funktionen erkennt man das direkt an den Exponenten:

- nur gerade Exponenten (eine Konstante zählt als \( x^0 \)): achsensymmetrisch zur y-Achse
- nur ungerade Exponenten (ohne Konstante): punktsymmetrisch zum Ursprung

> **Merke:** Die Exponentenregel gilt nur für ganzrationale Funktionen. \( \cos x \) ist achsensymmetrisch, \( \sin x \) punktsymmetrisch, ganz ohne Blick auf Exponenten.
- Umkehrbar ist \( f \), wenn jeder Funktionswert nur einmal vorkommt, z. B. bei strenger Monotonie.

### Transformationen
\[
g(x) = a \cdot f(b(x-c)) + d
\]
- \( a \): Streckung in y-Richtung; \( a<0 \) spiegelt an der x-Achse
- \( b \): Streckung in x-Richtung mit Faktor \( \frac{1}{b} \)
- \( c \): Verschiebung nach rechts
- \( d \): Verschiebung nach oben

> **Merke:** In der Klammer läuft alles „verkehrt herum“: \( f(x-3) \) verschiebt nach **rechts**.

## 2. Funktionsklassen

### Ganzrationale Funktionen
\[
f(x) = a_n x^n + a_{n-1}x^{n-1} + \dots + a_1 x + a_0
\]
Das Verhalten für große \( |x| \) bestimmt \( a_n x^n \). Höchstens \( n \) Nullstellen, \( n-1 \) Extrema, \( n-2 \) Wendestellen (für \( n \ge 2 \)).

Scheitelpunktform der Parabel: \( f(x)=a(x-d)^2+e \) mit Scheitel \( (d|e) \).

### Gebrochen-rationale Funktionen
\( f(x)=\frac{Z(x)}{N(x)} \). Nullstellen des Nenners sind Definitionslücken.

- Nenner 0, Zähler nicht 0: Polstelle (senkrechte Asymptote)
- Faktor kürzt sich vollständig: hebbare Lücke
- Zählergrad kleiner als Nennergrad: waagerechte Asymptote \( y=0 \)
- Grade gleich: \( y \) = Quotient der Leitkoeffizienten
- Zählergrad um 1 größer: schräge Asymptote (Polynomdivision)

### Exponential- und Logarithmusfunktion
\( f(x)=a \cdot b^x = a \cdot e^{kx} \) mit \( k=\ln b \). \( \ln x \) ist die Umkehrfunktion von \( e^x \), definiert für \( x>0 \).

- Halbwertszeit: \( T_{H} = \frac{\ln 2}{|k|} \)
- Beschränktes Wachstum: \( f(t) = S - (S-f(0)) e^{-kt} \)
- Logistisches Wachstum: \( f(t) = \frac{S \cdot f(0)}{f(0) + (S-f(0)) e^{-kSt}} \)

### Trigonometrische Funktionen
\( f(x)=a \sin(b(x-c))+d \): Amplitude \( |a| \), Periode \( \frac{2\pi}{|b|} \).

Bogenmaß: \( 180° = \pi \). Es gilt \( \sin^2 x + \cos^2 x = 1 \).

## 3. Grenzwerte und Stetigkeit

- \( \lim_{x \to \infty} \frac{1}{x} = 0 \)
- \( e^x \) wächst schneller als jede Potenz: \( \lim_{x \to \infty} \frac{x^n}{e^x} = 0 \)
- \( \lim_{x \to 0} \frac{\sin x}{x} = 1 \)

\( f \) ist an \( x_0 \) **stetig**, wenn \( \lim_{x \to x_0} f(x) = f(x_0) \).

**Zwischenwertsatz:** Eine auf \( [a;b] \) stetige Funktion nimmt jeden Wert zwischen \( f(a) \) und \( f(b) \) an.

> **Merke:** Differenzierbar ⇒ stetig. Umgekehrt nicht: \( |x| \) ist bei 0 stetig, aber nicht differenzierbar.

### Abschnittsweise definierte Funktionen

Eine abschnittsweise definierte Funktion verwendet je nach x-Bereich unterschiedliche Funktionsterme. An einer Übergangsstelle x₀ müssen Stetigkeit und Differenzierbarkeit getrennt geprüft werden.

**Stetigkeit bei x₀:**
1. Linken Grenzwert bestimmen: \(\lim_{x\to x_0^-}f(x)\).
2. Rechten Grenzwert bestimmen: \(\lim_{x\to x_0^+}f(x)\).
3. Beide Grenzwerte müssen gleich dem Funktionswert f(x₀) sein.

**Differenzierbarkeit bei x₀:**
- Zusätzlich müssen die links- und rechtsseitigen Ableitungen übereinstimmen.
- Anschaulich: Der Graph ist dort nicht nur sprungfrei, sondern auch knickfrei.

Beispiel:
\[
f(x)=
\begin{cases}
x^2,&x\leq 1\\
2x-1,&x>1
\end{cases}
\]
Bei x=1 stimmen beide Funktionswerte (1) und beide Steigungen (2) überein. Die Funktion ist dort stetig und differenzierbar.

Gegenbeispiel: \(f(x)=|x|\) ist bei 0 stetig, hat dort aber unterschiedliche links- und rechtsseitige Steigungen.

## 4. Ableitung

- Mittlere Änderungsrate (Sekantensteigung): \( \frac{f(b)-f(a)}{b-a} \)
- Lokale Änderungsrate (Tangentensteigung):
\[
f'(x_0) = \lim_{h \to 0} \frac{f(x_0+h)-f(x_0)}{h}
\]

### Ableitungen der Grundfunktionen
| f(x) | f'(x) |
|---|---|
| \( x^r \) | \( r x^{r-1} \) |
| \( \sqrt{x} \) | \( \frac{1}{2\sqrt{x}} \) |
| \( \frac{1}{x} \) | \( -\frac{1}{x^2} \) |
| \( e^x \) | \( e^x \) |
| \( a^x \) | \( a^x \ln a \) |
| \( \ln x \) | \( \frac{1}{x} \) |
| \( \sin x \) | \( \cos x \) |
| \( \cos x \) | \( -\sin x \) |

### Regeln
- Faktor und Summe: \( (cu+v)' = cu'+v' \)
- Produkt: \( (uv)' = u'v+uv' \)
- Quotient: \( \left(\frac{u}{v}\right)' = \frac{u'v-uv'}{v^2} \)
- Kette: \( (u(v(x)))' = u'(v(x)) \cdot v'(x) \)

> **Merke:** „Äußere Ableitung mal innere Ableitung.“ Beispiel: \( (e^{x^2})' = 2x \cdot e^{x^2} \).

### Tangente, Normale, Schnittwinkel
\[
t(x) = f'(x_0)(x-x_0)+f(x_0)
\]
Die Normale hat die Steigung \( -\frac{1}{f'(x_0)} \) (falls \( f'(x_0) \neq 0 \)). Steigungswinkel: \( \tan \alpha = m \).

Schnittwinkel zweier Graphen: \( \tan \varphi = \left| \frac{m_1-m_2}{1+m_1 m_2} \right| \); bei \( m_1 m_2 = -1 \) sind es 90°.

## 5. Kurvendiskussion

| Eigenschaft | Notwendig | Hinreichend |
|---|---|---|
| Extremstelle | f'(x) = 0 | dazu f''(x) ≠ 0 oder Vorzeichenwechsel von f' |
| Wendestelle | f''(x) = 0 | dazu f'''(x) ≠ 0 oder Vorzeichenwechsel von f'' |
| Sattelpunkt | f'(x) = 0 und f''(x) = 0 | Vorzeichenwechsel von f'' |

- \( f'>0 \) auf einem Intervall: \( f \) streng monoton steigend
- \( f''(x_0)>0 \): Tiefpunkt (bei \( f'(x_0)=0 \)); \( f''(x_0)<0 \): Hochpunkt
- \( f''>0 \): Linkskurve; \( f''<0 \): Rechtskurve

> **Merke:** \( f''(x_0)=0 \) heißt **nicht** „kein Extremum“. Bei \( x^4 \) liegt trotzdem ein Tiefpunkt. Dann Vorzeichenwechsel prüfen.

### Musterbeispiel
\( f(x)=x^3-3x \). Nullstellen: \( 0 \) und \( \pm\sqrt{3} \). Punktsymmetrisch. \( f'(x)=3x^2-3 \), also \( x=\pm 1 \). \( f''(x)=6x \): Hochpunkt \( (-1|2) \), Tiefpunkt \( (1|-2) \), Wendepunkt \( (0|0) \).

## 6. Extremwertprobleme

- 1. Zielgröße als Formel aufschreiben.
- 2. Nebenbedingung einsetzen, bis nur eine Variable bleibt.
- 3. Definitionsbereich festlegen.
- 4. Ableiten, Extremstellen prüfen.
- 5. **Randwerte** vergleichen (globales Extremum).

Beispiel: Rechteck mit Umfang 40. \( A(x)=x(20-x) \), \( A'(x)=20-2x=0 \), also \( x=10 \): das Quadrat mit \( A=100 \).

## 7. Steckbriefaufgaben

Bedingungen in Gleichungen übersetzen:

- „Punkt \( (2|3) \)“: \( f(2)=3 \)
- „Extremum bei 1“: \( f'(1)=0 \)
- „Wendepunkt bei 0“: \( f''(0)=0 \)
- „berührt die x-Achse bei 4“: \( f(4)=0 \) und \( f'(4)=0 \)

## 8. Funktionenscharen und Ortskurven

Beispiel: \( f_a(x)=x^2-ax \). Extremstelle \( x=\frac{a}{2} \), Wert \( -\frac{a^2}{4} \). Ortskurve: nach \( a=2x \) auflösen und einsetzen: \( y=-x^2 \).

## 9. Integralrechnung

Das bestimmte Integral ist der Grenzwert von Rechtecksummen und gibt die **orientierte** Fläche an (unter der x-Achse negativ).

### Hauptsatz
Ist \( f \) stetig, so ist die Integralfunktion \( J_a(x)=\int_a^x f(t)\,dt \) differenzierbar mit \( J_a'(x)=f(x) \). Für jede Stammfunktion \( F \) gilt:
\[
\int_a^b f(x)\,dx = F(b)-F(a)
\]

### Stammfunktionen
| f(x) | F(x) |
|---|---|
| \( x^r \), \( r \neq -1 \) | \( \frac{x^{r+1}}{r+1} \) |
| \( \frac{1}{x} \) | \( \ln\vert x\vert \) |
| \( e^x \) | \( e^x \) |
| \( \sin x \) | \( -\cos x \) |
| \( \cos x \) | \( \sin x \) |
| \( \ln x \) | \( x \ln x - x \) |

Jede Stammfunktion bekommt eine Konstante \( +C \).

### Integrationsregeln
- Linearität und Intervalladditivität
- Lineare Substitution: \( \int f(mx+n)\,dx = \frac{1}{m} F(mx+n) + C \)
- Partielle Integration: \( \int u v' \,dx = uv - \int u' v \,dx \)
- Substitution: \( \int f(g(x)) g'(x)\,dx = F(g(x)) + C \)

Beispiel: \( \int x e^x \,dx = x e^x - e^x + C \).

### Anwendungen
- Fläche zwischen Graph und x-Achse: an jeder Nullstelle teilen, Beträge addieren.
- Fläche zwischen zwei Graphen: \( A=\int_a^b |f(x)-g(x)|\,dx \), an Schnittstellen teilen.
- Mittelwert: \( \bar{m} = \frac{1}{b-a}\int_a^b f(x)\,dx \)
- Rotation um die x-Achse: \( V = \pi \int_a^b (f(x))^2\,dx \)
- Bestand: \( B(t) = B(0) + \int_0^t r(s)\,ds \)
- Uneigentliches Integral: \( \int_1^{\infty} \frac{1}{x^2}\,dx = 1 \), aber \( \int_1^{\infty} \frac{1}{x}\,dx \) divergiert.

> **Merke:** „Fläche“ verlangt Beträge. „Integral“ erlaubt negative Werte.

## 10. Typische Fehler

- Kettenregel bei \( e^{kx} \) vergessen
- \( (uv)' = u'v' \) ist **falsch**
- Notwendige und hinreichende Bedingung verwechseln
- Beim Flächeninhalt Nullstellen übersehen
- Einheiten und Antwortsatz vergessen

## 11. Prüfungsaufgaben mit Lösung

**Aufgabe 1:** Leite \( f(x)=x^2 \ln x \) ab.
Lösung: \( f'(x)=2x\ln x + x \).

**Aufgabe 2:** Fläche zwischen \( y=x^2 \) und \( y=x \).
Lösung: Schnittstellen 0 und 1, \( \int_0^1 (x-x^2)\,dx = \frac{1}{6} \).

**Aufgabe 3:** Wendestelle von \( f(x)=x e^{-x} \).
Lösung: \( f''(x)=(x-2)e^{-x} \), Vorzeichenwechsel bei \( x=2 \).
## 12. Graphen lesen und darstellen

Ein Graph bündelt Informationen über Funktionswerte, Änderungsraten und Eigenschaften. Beim Zeichnen sollte die Skala klar, die Achsenbeschriftung vollständig und die markanten Punkte beschriftet sein.

### Zusammenhang von Funktion, erster und zweiter Ableitung

    f(x)       steigt       Hochpunkt       fällt
                /\             *
               /  \           / \
    ----------/----\---------/---\------ x
                        

    f'(x)        positiv       0       negativ
    Vorzeichen      +          0          -

    f''(x)      Krümmung / Änderung der Steigung
               Vorzeichenwechsel kann Wendestelle anzeigen

Die Skizze ist schematisch und nicht maßstabsgetreu. Ein Hochpunkt liegt bei einem Vorzeichenwechsel von f' von positiv zu negativ. f''(x0)=0 allein reicht nicht als Nachweis eines Wendepunkts; die Krümmung muss tatsächlich wechseln.

### Flächen und Integrale

    y
    |        Graph f(x)
    |       /------\
    |      /        \
    |_____/__________\________ x
        a              b

Das bestimmte Integral ist die orientierte Fläche. Für einen geometrischen Flächeninhalt muss an Nullstellen aufgeteilt und der Betrag berücksichtigt werden.

### Prüffragen an einen Graphen

- Wo liegen Nullstellen, Extrem- und Wendepunkte?
- Auf welchen Intervallen ist die Funktion steigend oder fallend?
- Was sagt die Steigung über die Änderungsrate aus?
- Welche Bedeutung haben Einheiten und Achsenskalierung?
- Sind die gezeichneten Werte exakt oder nur näherungsweise?

## 13. Mehrteilige Abitur-Übungsaufgabe: Modell einer Messgröße

**Material:** Eine Messgröße wird im vereinfachten Modell durch f(x) = -0,5x² + 4x + 1 für 0 ≤ x ≤ 8 beschrieben. x ist eine Zeitangabe in Minuten; f(x) ist eine normierte Messgröße.

1. Bestimme f(0), f(8) und den Scheitelpunkt. Interpretiere die Ergebnisse im Sachzusammenhang. (5 Punkte)
2. Bestimme die Änderungsrate f'(x) und erläutere, wann die Messgröße zunimmt und abnimmt. (6 Punkte)
3. Bestimme die mittlere Änderungsrate im Intervall [0; 8] und vergleiche sie mit der momentanen Änderungsrate bei x = 4. (5 Punkte)
4. Berechne die orientierte Fläche unter dem Graphen im Intervall [0; 8] und erläutere, was diese Größe im Modell bedeuten könnte. (6 Punkte)
5. Beurteile, welche Annahmen des Modells überprüft werden müssten, bevor man es auf reale Daten überträgt. (4 Punkte)

**Kontrollergebnisse:** f(0)=1, f(8)=1, f'(x)=-x+4, Hochpunkt (4|9), mittlere Änderungsrate 0, Integral von 0 bis 8 = 152/3. Die Modellbedeutung des Integrals hängt von der Einheit und der Definition der Messgröße ab.

**Niveauorientierung:** [gA] Funktionswerte, Ableitung und Extrempunkt bestimmen; [eA] Modellannahmen, Änderungsraten und Integral im Kontext kritisch interpretieren.


## 14. Grafisches Differenzieren und Stammfunktionen skizzieren

Die Fachanforderungen verlangen, Ableitungsgraphen aus dem Graphen von f zu entwickeln und umgekehrt. Dafür braucht man nicht immer einen Funktionsterm.

### Vom Graphen von f zum Graphen von f'

- f steigt: f' ist positiv.
- f fällt: f' ist negativ.
- f hat eine waagerechte Tangente: f' ist dort 0.
- Je steiler f steigt oder fällt, desto größer ist der Betrag von f'.
- An einem lokalen Hochpunkt wechselt f' typischerweise von positiv zu negativ; an einem Tiefpunkt von negativ zu positiv.
- Ein Wendepunkt von f kann einem Extrempunkt von f' entsprechen.

Die Höhe von f' beschreibt die Steigung von f, nicht den Funktionswert von f.

### Vom Graphen von f zum Graphen einer Stammfunktion F

Es gilt F'=f:
- f>0: F steigt.
- f<0: F fällt.
- f=0 mit Vorzeichenwechsel: F hat dort einen Extrempunkt.
- Je größer |f|, desto steiler verläuft F.
- Zwei Stammfunktionen derselben Funktion unterscheiden sich nur durch eine additive Konstante C; ihre Graphen sind daher vertikal verschoben.

### Vorgehen in einer Prüfungsaufgabe

1. Nullstellen und Vorzeichenbereiche von f markieren.
2. Daraus Steigen/Fallen und mögliche Extrempunkte von F ableiten.
3. Große Beträge von f als steile Abschnitte von F einzeichnen.
4. Eine beliebige, aber durchgehend passende vertikale Lage wählen.
5. Die Skizze durch Ableiten bzw. den Steigungszusammenhang kontrollieren.

> **Merke:** Beim Skizzieren einer Stammfunktion ist f die Steigung von F. Beim grafischen Differenzieren ist f' die Steigung von f.
