# Mechanik

Grundlage der klassischen Physik. Lehrplanbezug: Kinematik, Dynamik, Energie, Impuls, Kreisbewegung, Gravitation.

## 1. Kinematik

**Grundgrößen:** Ort/Weg \(s\), Zeit \(t\), Geschwindigkeit \(\vec{v}\), Beschleunigung \(\vec{a}\).

**Gleichförmige Bewegung:**
\[
v = \frac{\Delta s}{\Delta t} = \text{const} \quad\Rightarrow\quad s = s_0 + v t
\]

**Gleichmäßig beschleunigte Bewegung:**
\[
\begin{align*}
v &= v_0 + a t \\
s &= s_0 + v_0 t + \frac{1}{2} a t^2 \\
v^2 &= v_0^2 + 2 a (s - s_0)
\end{align*}
\]

Freier Fall / senkrechter Wurf: \(a = \pm g\) mit \(g \approx 9{,}81\,\mathrm{m/s^2}\).

**Zusammensetzung von Bewegungen:** Unabhängigkeitsprinzip (z. B. horizontaler Wurf).

**Kreisbewegung (Kinematik):**
- Winkelgeschwindigkeit \(\omega = \frac{2\pi}{T} = 2\pi f\)
- Bahngeschwindigkeit \(v = \omega r\)
- Zentripetalbeschleunigung \(a_Z = \frac{v^2}{r} = \omega^2 r\)

## 2. Dynamik – Newtonsche Gesetze

1. **Trägheitsgesetz:** Ein Körper verharrt in Ruhe oder gleichförmiger geradliniger Bewegung, wenn die resultierende Kraft null ist.
2. **Aktionsprinzip:** \(\vec{F} = m \cdot \vec{a}\) (bzw. \(\vec{F} = \frac{d\vec{p}}{dt}\))
3. **Wechselwirkungsprinzip:** \(\vec{F}_{AB} = -\vec{F}_{BA}\)

**Wichtige Kräfte:**
- Gewichtskraft \(F_G = m g\)
- Normal-/Auflagerkraft
- Reibung: Haftreibung \(F_H \le \mu_H F_N\), Gleitreibung \(F_G = \mu_G F_N\)
- Federkraft (Hooke): \(F = -k s\)
- Zentripetalkraft \(F_Z = \frac{m v^2}{r} = m \omega^2 r\)
- Gravitationskraft (siehe unten)

Freikörperbilder und Komponentenzerlegung sind zentral für Aufgaben.

## 3. Arbeit, Energie, Leistung

**Arbeit** bei konstanter Kraft:
\[
W = \vec{F} \cdot \vec{s} = F s \cos\alpha
\]

**Kinetische Energie:** \(E_\mathrm{kin} = \frac{1}{2} m v^2\)

**Potentielle Energie:**
- Lage: \(E_\mathrm{pot} = m g h\)
- Feder: \(E_\mathrm{Feder} = \frac{1}{2} k s^2\)

**Energieerhaltung** (konservative Kräfte, abgeschlossenes System):
\[
E_\mathrm{kin} + E_\mathrm{pot} + \dots = \text{const}
\]

Bei Reibung wird mechanische Energie in innere Energie (Wärme) umgewandelt.

**Leistung:** \(P = \frac{W}{t} = \vec{F} \cdot \vec{v}\)

**Wirkungsgrad:** \(\eta = \frac{E_\mathrm{nutz}}{E_\mathrm{zugeführt}}\)

## 4. Impuls und Stoß

Impuls: \(\vec{p} = m \vec{v}\)

Impulserhaltung, wenn keine äußeren Kräfte wirken (oder vernachlässigbar sind).

**Stoßarten:**
- elastisch: Impuls- und Energieerhaltung
- unelastisch: nur Impulserhaltung; kinetische Energie nimmt ab
- vollkommen unelastisch: Körper bewegen sich nach dem Stoß gemeinsam

## 5. Gravitation und Himmelsmechanik

Newtonsches Gravitationsgesetz:
\[
F = G \frac{m_1 m_2}{r^2}
\]
mit \(G = 6{,}67 \cdot 10^{-11}\,\mathrm{Nm^2/kg^2}\).

Gravitationsfeldstärke / Beschleunigung: \(g(r) = G \frac{M}{r^2}\)

Kreisbahnen: Zentripetalkraft = Gravitationskraft → \(v = \sqrt{\frac{G M}{r}}\), Kepler-Gesetze.

## 6. Typische Prüfungsaufgaben

- Bewegungsgesetze aufstellen und lösen (inkl. freier Fall / Wurf)
- Kräftegleichgewicht und resultierende Kraft
- Energiebilanz mit und ohne Reibung
- Elastische und unelastische Stöße berechnen
- Zentripetalkraft und Gravitationsprobleme

## 7. Ergänzung: Waagerechter Wurf

\[
x = v_0 t, \quad y = \frac{1}{2} g t^2, \quad y = \frac{g}{2 v_0^2} x^2
\]
Fallzeit aus der Höhe h: \( t = \sqrt{\frac{2h}{g}} \), Wurfweite \( x_W = v_0 \sqrt{\frac{2h}{g}} \).

> Merke: Die Fallzeit hängt nicht von der Abwurfgeschwindigkeit ab.

## 8. Ergänzung: Drehimpuls und schiefe Ebene

- Drehimpuls eines Massenpunkts auf der Kreisbahn: \( L = m r^2 \omega \), erhalten ohne äußeres Drehmoment.
- Schiefe Ebene mit Winkel α: Hangabtriebskraft \( F_H = m g \sin \alpha \), Normalkraft \( F_N = m g \cos \alpha \).
- Beschleunigung mit Gleitreibung: \( a = g (\sin \alpha - \mu \cos \alpha) \)
- Trägheitskräfte wie die Zentrifugalkraft treten nur im beschleunigten Bezugssystem auf.
## 9. Textschemata: Freikörperbild und Bewegungsdiagramme

Ein **Freikörperbild** zeigt nur die Kräfte, die auf den ausgewählten Körper wirken. Wechselwirkungskräfte auf andere Körper gehören nicht in dasselbe Diagramm.

                F_Zug  --->
          +----------------+
          |     Kiste      |
          +----------------+
             ^ F_N
             |
          ========= Boden
             |
             v F_G

Auf einer waagerechten Fläche ohne vertikale Beschleunigung gleichen sich Normalkraft und Gewichtskraft aus. Horizontal bestimmt die resultierende Kraft die Beschleunigung. Reibung ist zusätzlich einzuzeichnen, wenn sie im Modell berücksichtigt wird.

### Bewegungsdiagramme

- Im s-t-Diagramm entspricht die Steigung der Geschwindigkeit.
- Im v-t-Diagramm entspricht die Steigung der Beschleunigung.
- Die Fläche unter einem v-t-Graphen entspricht der Ortsänderung.
- Eine waagerechte Linie im v-t-Diagramm bedeutet konstante Geschwindigkeit, nicht Stillstand (außer v = 0).

    v
    |       /
    |      /
    |_____/
    +------------ t

Diese Skizze zeigt schematisch eine gleichmäßig zunehmende Geschwindigkeit.

## 10. Abiturtraining: Bewegung und Energie

**Material:** Ein Wagen der Masse 3,0 kg bewegt sich auf einer horizontalen Bahn. Seine Anfangsgeschwindigkeit beträgt 2,0 m/s. Eine konstante horizontale Kraft von 4,5 N wirkt 4,0 s lang. Reibung wird im Modell vernachlässigt.

1. Berechne die Beschleunigung und die Geschwindigkeit nach 4,0 s. (5 Punkte)
2. Bestimme die in dieser Zeit zurückgelegte Strecke. (5 Punkte)
3. Berechne die Änderung der kinetischen Energie. (5 Punkte)
4. Vergleiche die Änderung der kinetischen Energie mit der verrichteten Arbeit und erkläre die Übereinstimmung. (5 Punkte)
5. Nenne zwei Gründe, weshalb ein realer Versuch vom Modell abweichen könnte. (4 Punkte)

**Kontrollergebnisse:** a = F/m = 1,5 m/s²; v = v0 + at = 8,0 m/s; s = v0t + 0,5at² = 20 m; ΔEkin = 0,5m(v² − v0²) = 90 J; W = Fs = 90 J. Abweichungen können durch Reibung, Luftwiderstand oder Messunsicherheit entstehen.

**Niveauorientierung:** [gA] Bewegungsgesetze und Energiebilanz anwenden; [eA] Modellannahmen, Kräftebild und Energieerhaltung verknüpfen und die Gültigkeit beurteilen.
