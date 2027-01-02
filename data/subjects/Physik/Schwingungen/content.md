# Schwingungen

Verbindlicher Bereich „Schwingungen und Wellen“. Die Wellen stehen im Thema Optik und Wellen.

## 1. Grundbegriffe

Eine **Schwingung** ist eine zeitlich periodische Änderung einer Größe um eine Gleichgewichtslage.

- **Auslenkung** y(t): momentaner Abstand von der Ruhelage
- **Amplitude** A: größte Auslenkung
- **Periodendauer** T: Zeit für eine volle Schwingung
- **Frequenz** \( f = \frac{1}{T} \), Einheit Hertz (Hz)
- **Kreisfrequenz** \( \omega = 2\pi f = \frac{2\pi}{T} \)

## 2. Harmonische Schwingung

Eine Schwingung ist **harmonisch**, wenn die rücktreibende Kraft proportional zur Auslenkung ist:

\[
F = -D s
\]

> Merke: Lineares Kraftgesetz ⇔ harmonische Schwingung ⇔ Sinusverlauf. D heißt Richtgröße (bei einer Feder die Federkonstante).

Aus \( F = m a \) folgt die **Schwingungsgleichung** (Differentialgleichung):

\[
m \, s''(t) + D s(t) = 0
\]

Lösung mit Anfangsphase φ:

\[
s(t) = A \sin(\omega t + \varphi), \quad \omega = \sqrt{\frac{D}{m}}
\]
\[
v(t) = A \omega \cos(\omega t + \varphi), \quad a(t) = -A \omega^2 \sin(\omega t + \varphi)
\]

- In der Ruhelage: Geschwindigkeit maximal, Beschleunigung null
- In den Umkehrpunkten: Geschwindigkeit null, Beschleunigung maximal

Eine harmonische Schwingung ist die Projektion einer gleichförmigen Kreisbewegung.

## 3. Feder- und Fadenpendel

**Federpendel:**
\[
T = 2\pi \sqrt{\frac{m}{D}}
\]

**Fadenpendel** (nur für kleine Auslenkwinkel, etwa bis 10°, weil dann sin α ≈ α):
\[
T = 2\pi \sqrt{\frac{l}{g}}
\]

> Merke: Die Periodendauer des Fadenpendels hängt weder von der Masse noch (bei kleinen Winkeln) von der Amplitude ab.

**Beispiel:** l = 1,0 m, g = 9,81 m/s² ergibt T ≈ 2,0 s (Sekundenpendel: eine Halbschwingung dauert 1 s).

## 4. Energie

\[
E_{ges} = \frac{1}{2} D s^2 + \frac{1}{2} m v^2 = \frac{1}{2} D A^2
\]

Ohne Dämpfung wandelt sich potentielle Energie ständig in kinetische um; die Summe bleibt konstant. Die Gesamtenergie wächst mit dem Quadrat der Amplitude.

## 5. Dämpfung, erzwungene Schwingung, Resonanz

- **Dämpfung:** Energie geht an die Umgebung, die Amplitude nimmt ab (bei geschwindigkeitsproportionaler Reibung exponentiell).
- **Schwingfall, aperiodischer Grenzfall, Kriechfall** unterscheiden sich in der Stärke der Dämpfung.
- **Erzwungene Schwingung:** Ein Erreger zwingt dem System seine Frequenz auf.
- **Resonanz:** Liegt die Erregerfrequenz nahe der Eigenfrequenz, wird die Amplitude groß (bei schwacher Dämpfung sehr groß).
- **Rückkopplung:** Ein System steuert seine Energiezufuhr selbst (Uhr, Schwingkreis mit Verstärker).

## 6. Elektromagnetischer Schwingkreis

Kondensator und Spule tauschen Energie zwischen elektrischem und magnetischem Feld aus.

**Thomsonsche Schwingungsgleichung:**
\[
T = 2\pi \sqrt{L C}, \quad f = \frac{1}{2\pi \sqrt{L C}}
\]

\[
E = \frac{1}{2} C U^2 + \frac{1}{2} L I^2 = \text{const}
\]

| Mechanik | Schwingkreis |
| Auslenkung s | Ladung Q |
| Geschwindigkeit v | Stromstärke I |
| Masse m | Induktivität L |
| Richtgröße D | 1/C |

Ein **Hertzscher Dipol** ist ein offener Schwingkreis und strahlt elektromagnetische Wellen ab.

## 7. Überlagerung (Vertiefung)

Zwei Schwingungen mit ähnlicher Frequenz ergeben eine **Schwebung** mit \( f_S = |f_1 - f_2| \). Jeden periodischen Vorgang kann man aus Sinusschwingungen zusammensetzen (**Fourier**).

## 8. Typische Prüfungsaufgaben

- Aus einem s-t-Diagramm A, T, f und die Gleichung bestimmen
- Harmonizität über das lineare Kraftgesetz nachweisen
- T = 2π√(m/D) herleiten
- Energiebilanz beim Pendel
- Analogie zwischen Federpendel und Schwingkreis erklären
- Resonanzkurven deuten

## Anforderungsniveau – Lernorientierung

Redaktionelle Lernhilfe, keine verbindliche amtliche Zuordnung dieses Einzelthemas.

- **[gA]** Grundgesetze und Standardmodelle auswählen, Größen berechnen und Einheiten kontrollieren. Nutze dieses Thema insbesondere für schwingungen.
- **[eA]** Mehrere Modelle und Energie-/Feld-/Bewegungsansätze kombinieren, Annahmen prüfen und Messdaten kritisch interpretieren. Übertrage die Inhalte aus schwingungen auf ungewohnte Materialien und begründe deine Entscheidungen.
