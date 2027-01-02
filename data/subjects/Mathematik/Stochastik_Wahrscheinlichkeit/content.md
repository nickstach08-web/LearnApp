# Stochastik und Wahrscheinlichkeit

Lehrplanbezug: Leitidee „Daten und Zufall“. Einführungsphase: Grundbegriffe, bedingte Wahrscheinlichkeit, Erwartungswert, Streuung. Q1: Binomial-, hypergeometrische und Normalverteilung. Q2: Signifikanztests, Schätzen.

## 1. Beschreibende Statistik

- Relative Häufigkeit: \( h = \frac{H}{n} \)
- Arithmetisches Mittel: \( \bar{x} = \frac{1}{n}\sum_{i=1}^{n} x_i \)
- Median: mittlerer Wert der **sortierten** Liste (bei gerader Anzahl Mittel der beiden mittleren)
- Modalwert: häufigster Wert
- Spannweite: Maximum minus Minimum
- Varianz: \( s^2 = \frac{1}{n}\sum_{i=1}^{n}(x_i-\bar{x})^2 \)
- Standardabweichung: \( s=\sqrt{s^2} \)

- Histogramm: die **Fläche** einer Säule entspricht der relativen Häufigkeit (bei Klassenbreite 1 auch die Höhe)

> **Merke:** Der Median ist robust gegen Ausreißer, der Mittelwert nicht.

## 2. Wahrscheinlichkeit

Ergebnismenge \( \Omega \): alle möglichen Ergebnisse. Ereignis: Teilmenge von \( \Omega \).

### Axiome von Kolmogorov
- \( P(A) \ge 0 \)
- \( P(\Omega)=1 \)
- Für unvereinbare Ereignisse: \( P(A\cup B)=P(A)+P(B) \)

### Regeln
- Gegenereignis: \( P(\bar{A}) = 1-P(A) \)
- Additionssatz: \( P(A\cup B)=P(A)+P(B)-P(A\cap B) \)
- Laplace: \( P(A)=\frac{\vert A\vert}{\vert\Omega\vert} \), nur bei gleich wahrscheinlichen Ergebnissen
- Baumdiagramm: entlang eines Pfades **multiplizieren**, verschiedene Pfade **addieren**

> **Merke:** Bei „mindestens einmal“ über das Gegenereignis rechnen: \( 1-P(\text{nie}) \).

## 3. Bedingte Wahrscheinlichkeit

\[
P_B(A) = \frac{P(A\cap B)}{P(B)}
\]
(„Wahrscheinlichkeit von A unter der Bedingung B“, auch \( P(A|B) \) geschrieben.)

### Totale Wahrscheinlichkeit
\[
P(B) = P(A) P_A(B) + P(\bar{A}) P_{\bar{A}}(B)
\]

### Satz von Bayes
\[
P_B(A) = \frac{P(A) P_A(B)}{P(B)}
\]

### Unabhängigkeit
\( A \) und \( B \) sind unabhängig, wenn \( P(A\cap B)=P(A) P(B) \).

> **Merke:** Unabhängig und unvereinbar sind **nicht** dasselbe.

### Beispiel Test
1 % krank, Sensitivität 99 %, Spezifität 95 %. Von 10000 Personen: 100 krank, davon 99 positiv. 9900 gesund, davon 495 positiv. Also \( P(\text{krank}|\text{positiv}) = \frac{99}{594} \approx 16{,}7 \) %.

Die **Vierfeldertafel** ist dafür das beste Werkzeug.

### Inverses Baumdiagramm
Die Reihenfolge der Stufen wird vertauscht: erst B, dann A. Erste Stufe: \( P(B) \) aus der totalen Wahrscheinlichkeit. Zweite Stufe: \( P_B(A) = \frac{P(A\cap B)}{P(B)} \).

## 4. Kombinatorik

Auswahl von \( k \) aus \( n \):

| | mit Zurücklegen | ohne Zurücklegen |
|---|---|---|
| mit Reihenfolge | \( n^k \) | \( \frac{n!}{(n-k)!} \) |
| ohne Reihenfolge | \( \binom{n+k-1}{k} \) | \( \binom{n}{k} \) |

Permutationen von \( n \) verschiedenen Objekten: \( n! \), mit \( 0! = 1 \).

Beispiel Lotto 6 aus 49: \( \binom{49}{6} = 13983816 \).

## 5. Zufallsgrößen

- Erwartungswert: \( \mu = E(X) = \sum x_i \cdot P(X=x_i) \)
- Varianz: \( V(X)=\sum (x_i-\mu)^2 P(X=x_i) = E(X^2)-\mu^2 \)
- Standardabweichung: \( \sigma=\sqrt{V(X)} \)
- \( E(aX+b)=aE(X)+b \), \( V(aX+b)=a^2V(X) \)

Ein Spiel ist **fair**, wenn der erwartete Gewinn (Auszahlung minus Einsatz) 0 ist.

## 6. Binomialverteilung

**Bernoulli-Kette:** \( n \) unabhängige Versuche, je zwei Ausgänge, konstante Trefferwahrscheinlichkeit \( p \).
\[
P(X=k) = \binom{n}{k} p^k (1-p)^{n-k}
\]
- \( \mu = np \)
- \( \sigma = \sqrt{np(1-p)} \)

Kumuliert: \( P(X \ge k) = 1-P(X \le k-1) \).

### Drei-mal-mindestens-Aufgabe
Wie oft muss man würfeln, um mit mindestens 95 % mindestens eine 6 zu bekommen?
\[
1-\left(\frac{5}{6}\right)^n \ge 0{,}95
\]
Daraus \( n \ge \frac{\ln 0{,}05}{\ln (5/6)} \approx 16{,}4 \), also mindestens 17 Würfe.

> **Merke:** Beim Teilen durch \( \ln \) einer Zahl kleiner 1 dreht sich das Ungleichheitszeichen.

## 7. Hypergeometrische Verteilung

Ziehen **ohne** Zurücklegen: \( N \) Kugeln, davon \( M \) Treffer, \( n \) Züge.
\[
P(X=k) = \frac{\binom{M}{k}\binom{N-M}{n-k}}{\binom{N}{n}}
\]
Erwartungswert: \( \mu = n\frac{M}{N} \).

## 8. Normalverteilung

Dichtefunktion:
\[
\varphi_{\mu,\sigma}(x) = \frac{1}{\sigma\sqrt{2\pi}} e^{-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^2}
\]
- Symmetrisch zu \( \mu \), Wendestellen bei \( \mu\pm\sigma \)
- Bei stetigen Größen ist \( P(X=a)=0 \)
- Standardisierung: \( z=\frac{x-\mu}{\sigma} \), dann \( P(X\le x)=\Phi(z) \)
- \( \Phi(-z)=1-\Phi(z) \)

### Sigma-Regeln
- \( P(\mu-\sigma \le X \le \mu+\sigma) \approx 68{,}3 \) %
- \( \pm 2\sigma \): ca. 95,4 %
- \( \pm 3\sigma \): ca. 99,7 %
- 95 % entspricht \( \pm 1{,}96\sigma \)

### Näherung von Moivre-Laplace
Für \( \sigma>3 \):
\[
P(a\le X\le b) \approx \Phi\left(\frac{b+0{,}5-\mu}{\sigma}\right) - \Phi\left(\frac{a-0{,}5-\mu}{\sigma}\right)
\]
Die \( 0{,}5 \) ist die Stetigkeitskorrektur.

## 9. Hypothesentests

- Nullhypothese \( H_0 \), Gegenhypothese \( H_1 \)
- Signifikanzniveau \( \alpha \): höchste erlaubte Wahrscheinlichkeit für den Fehler 1. Art
- Verwerfungsbereich: Ergebnisse, bei denen man \( H_0 \) ablehnt

| | H₀ wahr | H₀ falsch |
|---|---|---|
| H₀ ablehnen | Fehler 1. Art | richtig |
| H₀ nicht ablehnen | richtig | Fehler 2. Art |

- Rechtsseitig: \( H_1: p>p_0 \); linksseitig: \( H_1: p<p_0 \); zweiseitig: \( H_1: p\neq p_0 \)

### Beispiel
\( H_0: p \le 0{,}5 \), \( n=100 \), \( \alpha=5 \) %. Es ist \( P(X\ge 59)\approx 0{,}044 \) und \( P(X\ge 58)\approx 0{,}067 \). Verwerfungsbereich: \( \{59;\dots;100\} \).

> **Merke:** „H₀ nicht abgelehnt“ heißt **nicht** „H₀ bewiesen“.

## 10. Konfidenzintervall

Aus der relativen Häufigkeit \( h \) schätzt man \( p \) näherungsweise (95 %):
\[
h - 1{,}96\sqrt{\frac{h(1-h)}{n}} \le p \le h + 1{,}96\sqrt{\frac{h(1-h)}{n}}
\]
Vierfache Stichprobe halbiert die Breite.

Deutung: Bei vielen Wiederholungen enthalten etwa 95 % der so gebildeten Intervalle den wahren Wert. Das bedeutet **nicht**, dass ein bereits berechnetes einzelnes Intervall mit 95 % Wahrscheinlichkeit den festen Parameter enthält.

### Schätzen von Wahrscheinlichkeiten und Grenzen der Näherung

Die relative Häufigkeit \(h=\frac{k}{n}\) ist ein Schätzwert für die unbekannte Trefferwahrscheinlichkeit p. Ein Konfidenzintervall beschreibt die statistische Unsicherheit dieser Schätzung.

- Größere Stichproben führen im Allgemeinen zu engeren Intervallen.
- Ein Konfidenzniveau von 95 % beschreibt die langfristige Trefferquote des verwendeten Intervallverfahrens bei vielen gleichartigen Stichproben.
- Das oben angegebene Wald-Intervall ist eine Näherung. Bei kleinen Stichproben oder h nahe 0 bzw. 1 kann es unzuverlässig sein; dann muss ein geeignetes alternatives Intervallverfahren verwendet werden.
- Im Sachzusammenhang immer Stichprobe, Grundgesamtheit, Unabhängigkeit und mögliche Verzerrungen beurteilen. Ein großes n behebt keine systematische Auswahlverzerrung.

### Einseitiger Signifikanztest – Vorgehen

Beispiel: Ein Hersteller behauptet, höchstens 5 % seiner Produkte seien fehlerhaft. Eine Stichprobe soll prüfen, ob der Anteil tatsächlich größer ist.

1. Hypothesen festlegen: \(H_0:p\leq 0{,}05\), \(H_1:p>0{,}05\).
2. Rechtsseitigen Test wählen, weil die Gegenhypothese einen größeren Anteil behauptet.
3. Stichprobenumfang n und Signifikanzniveau α festlegen.
4. Einen kritischen Wert k so bestimmen, dass unter dem Randfall p=0,05 die Wahrscheinlichkeit für den Verwerfungsbereich höchstens α ist.
5. Beobachtetes Ergebnis einordnen und H₀ verwerfen oder nicht verwerfen.
6. Entscheidung im Kontext formulieren; „H₀ nicht verwerfen“ beweist H₀ nicht.

Bei einem linksseitigen Test liegt die Gegenhypothese unter dem angenommenen Wert; bei einem zweiseitigen Test weicht p in beide Richtungen ab.

## 11. Prüfungsaufgaben mit Lösung

**Aufgabe 1:** \( n=10 \), \( p=0{,}5 \). Gesucht \( P(X=5) \).
Lösung: \( \frac{252}{1024} \approx 0{,}246 \).

**Aufgabe 2:** Erwartungswert beim fairen Würfel.
Lösung: 3,5.

**Aufgabe 3:** Zwei Würfe, Summe 7.
Lösung: 6 von 36, also \( \frac{1}{6} \).

## Anforderungsniveau – Lernorientierung

Redaktionelle Lernhilfe, keine verbindliche amtliche Zuordnung dieses Einzelthemas.

- **[gA]** Standardverfahren und bekannte Modelltypen sicher auswählen, sauber rechnen und Ergebnisse im Kontext deuten. Nutze dieses Thema insbesondere für stochastik wahrscheinlichkeit.
- **[eA]** Mehrere Themen verknüpfen, Modellannahmen kritisch prüfen und Lösungswege oder Verallgemeinerungen begründen. Übertrage die Inhalte aus stochastik wahrscheinlichkeit auf ungewohnte Materialien und begründe deine Entscheidungen.
