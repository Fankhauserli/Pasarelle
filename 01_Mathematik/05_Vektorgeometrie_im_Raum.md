---
title: "05 Vektorgeometrie im Raum"
subject: "Mathematik"
chapter: 5
tags:
  - passerelle2027
  - mathematik
  - vektorgeometrie
  - geometrie
  - analytische-geometrie
bm_gap: "hoch"
status: "offen"
estimated_hours: 18
---

# 05 Vektorgeometrie im Raum

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP09_Mathematik_Vektorgeometrie_und_Stochastik|EP09: 3D-Vektorgeometrie & Stochastik]]
> ![[EP09_Mathematik_Vektorgeometrie_und_Stochastik.mp3]]

> [!abstract] 🖼️ Visuelle Übersicht: Ebene, Normalenvektor & Abstand (HNF) im 3D-Raum
> ![[Grafik_Mathe_Vektorgeometrie_3D.png]]

⬅️ [[04_Integralrechnung_und_Flaechen|04 Integralrechnung]] | 🏠 [[00_HOME_Passerelle_2027|Dashboard]] | 📐 [[00_MOC_Mathematik|MOC Mathematik]] | ➡️ [[06_Trigonometrie_und_Geometrie|06 Trigonometrie & Geometrie]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Bekannt aus der TALS:** 2D-Vektoren (Kräfteaddition in Physik, Betrag, evtl. Skalarprodukt in der Ebene) sind bekannt.
> **Neu / vertieft an der Passerelle (HOHER GAP):** Der Übergang in den **dreidimensionalen Raum $\mathbb{R}^3$**! Neu sind insbesondere das **Kreuzprodukt (Vektorprodukt)** und **Spatprodukt**, **Ebenengleichungen** in Parameter- und Koordinatenform, systematische **Lagebeziehungen** (Gerade-Gerade inkl. windschief, Gerade-Ebene, Ebene-Ebene), **Schnittwinkel**, die **Hessesche Normalform (HNF)** für Abstände im Raum (Punkt-Ebene, Punkt-Gerade, windschiefe Geraden) sowie **Kugelgleichungen**.

---

## Lernziele (SMK-Richtlinien)

- [ ] Ich kann mit Vektoren im $\mathbb{R}^3$ rechnen (Addition, Skalarmultiplikation, Orts-/Verbindungsvektor, Betrag, Einheitsvektor, Mittelpunkt/Schwerpunkt).
- [ ] Ich beherrsche Skalarprodukt, Kreuzprodukt und Spatprodukt sowie deren geometrische Bedeutungen (Winkel, Orthogonalität, Normalenvektor, Flächeninhalt, Volumen).
- [ ] Ich kann Geraden in Parameterform und Ebenen in Parameter- und Koordinatenform aufstellen und ineinander umwandeln.
- [ ] Ich kann gegenseitige Lagebeziehungen (Gerade-Gerade, Gerade-Ebene, Ebene-Ebene) bestimmen sowie Schnittpunkte, Schnittgeraden und Schnittwinkel berechnen.
- [ ] Ich kann Abstände im Raum (Punkt-Ebene via HNF, Punkt-Gerade, windschiefe Geraden) sowie Spiegelpunkte und Lotfusspunkte berechnen.
- [ ] Ich kann Kugelgleichungen aufstellen und die Lage von Punkten, Geraden und Ebenen zu einer Kugel untersuchen.

---

## 1. Grundoperationen und Produkte im $\mathbb{R}^3$

Ein Vektor $\vec{a} = \begin{pmatrix} a_1 \\ a_2 \\ a_3 \end{pmatrix} \in \mathbb{R}^3$ beschreibt eine Verschiebung im Raum.
- **Verbindungsvektor** von $A$ nach $B$: $\overrightarrow{AB} = \vec{b} - \vec{a}$ («Spitze minus Fuss»).
- **Betrag (Länge):** $|\vec{a}| = \sqrt{a_1^2 + a_2^2 + a_3^2}$.
- **Einheitsvektor** (Länge $1$ in Richtung $\vec{a}$): $\vec{a}_0 = \frac{1}{|\vec{a}|}\vec{a}$.
- **Mittelpunkt** der Strecke $AB$: $\vec{m} = \frac{1}{2}(\vec{a} + \vec{b})$; **Schwerpunkt** eines Dreiecks $ABC$: $\vec{s} = \frac{1}{3}(\vec{a} + \vec{b} + \vec{c})$.
- **Kollinearität (Parallelität):** $\vec{a} \parallel \vec{b} \iff \vec{b} = k \cdot \vec{a}$ für ein $k \in \mathbb{R} \setminus \{0\}$.

### 1.1 Skalarprodukt, Kreuzprodukt und Spatprodukt im Vergleich

| Produkt | Formel | Ergebnis | Geometrische Bedeutung |
|---|---|---|---|
| **Skalarprodukt** $\vec{a} \cdot \vec{b}$ | $a_1 b_1 + a_2 b_2 + a_3 b_3 = |\vec{a}||\vec{b}|\cos\varphi$ | **Skalar** (Zahl $\in \mathbb{R}$) | **Orthogonalität:** $\vec{a} \perp \vec{b} \iff \vec{a} \cdot \vec{b} = 0$<br>**Winkel:** $\cos\varphi = \frac{\vec{a}\cdot\vec{b}}{|\vec{a}||\vec{b}|}$ |
| **Kreuzprodukt** $\vec{a} \times \vec{b}$ | $\begin{pmatrix} a_2 b_3 - a_3 b_2 \\ a_3 b_1 - a_1 b_3 \\ a_1 b_2 - a_2 b_1 \end{pmatrix}$ | **Vektor** $\in \mathbb{R}^3$ | Steht **senkrecht** auf $\vec{a}$ und $\vec{b}$ (Normalenvektor!).<br>**Fläche Parallelogramm:** $A_P = |\vec{a} \times \vec{b}|$<br>**Fläche Dreieck:** $A_\triangle = \frac{1}{2}|\vec{a} \times \vec{b}|$ |
| **Spatprodukt** $(\vec{a} \times \vec{b}) \cdot \vec{c}$ | Skalarprodukt aus Kreuzprodukt und $\vec{c}$ | **Skalar** (Zahl $\in \mathbb{R}$) | **Volumen Spat (Parallelepiped):** $V_{\text{Spat}} = |(\vec{a} \times \vec{b}) \cdot \vec{c}|$<br>**Volumen Pyramide/Tetraeder:** $V_{\text{Tet}} = \frac{1}{6}|(\vec{a} \times \vec{b}) \cdot \vec{c}|$<br>**Komplanarität:** $= 0 \iff$ Vektoren liegen in einer Ebene |

> [!warning] Häufige Prüfungsfehler bei Vektorprodukten
> - **Antikommutativität des Kreuzprodukts:** $\vec{a} \times \vec{b} = -(\vec{b} \times \vec{a})$ (Reihenfolge dreht Richtung um!).
> - **Fehlende Betragsstriche beim Winkel zwischen Geraden/Ebenen:** Der Schnittwinkel zwischen zwei Geraden ist per Definition immer spitz ($0^\circ \le \alpha \le 90^\circ$), daher im Zähler **Betrag** setzen: $\cos\alpha = \frac{|\vec{u}\cdot\vec{v}|}{|\vec{u}||\vec{v}|}$!
> - **Vorzeichenfehler im Kreuzprodukt:** Immer sofort im Kopf die **Orthogonalitätsprobe** machen: $(\vec{a} \times \vec{b}) \cdot \vec{a} = 0$ und $(\vec{a} \times \vec{b}) \cdot \vec{b} = 0$! Das dauert 5 Sekunden und verhindert Folgefehler.

---

## 2. Geraden und Ebenen im $\mathbb{R}^3$

### 2.1 Geradengleichung (Parameterform)
Eine Gerade $g$ durch den Aufpunkt (Stützpunkt) $A$ mit Richtungsvektor $\vec{v} \neq \vec{0}$ lautet:

$$g: \; \vec{r} = \vec{a} + t \cdot \vec{v} \quad (t \in \mathbb{R})$$

### 2.2 Ebenengleichungen
Eine Ebene $E$ im Raum kann auf zwei Hauptarten beschrieben werden:

> [!info] Darstellungsformen einer Ebene $E$
> 1. **Parameterform** (Stützvektor $\vec{a}$ und zwei nicht-kollineare Spannvektoren $\vec{u}, \vec{v}$):
>    $$E: \; \vec{r} = \vec{a} + s \cdot \vec{u} + t \cdot \vec{v} \quad (s, t \in \mathbb{R})$$
> 2. **Koordinatenform** (mit Normalenvektor $\vec{n} = \begin{pmatrix} n_1 \\ n_2 \\ n_3 \end{pmatrix} \perp E$):
>    $$E: \; n_1 x + n_2 y + n_3 z + d = 0 \quad (\text{oder } n_1 x + n_2 y + n_3 z = c)$$

**Umwandlung Parameterform $\to$ Koordinatenform (Standard-Werkzeug!):**
1. Normalenvektor berechnen: $\vec{n} = \vec{u} \times \vec{v}$ (darf durch gemeinsamen Faktor gekürzt werden!).
2. Ansatz: $n_1 x + n_2 y + n_3 z + d = 0$.
3. Stützpunkt $A(a_1|a_2|a_3)$ einsetzen, um $d = -(n_1 a_1 + n_2 a_2 + n_3 a_3)$ zu berechnen.

---

## 3. Gegenseitige Lagebeziehungen und Schnittwinkel

### 3.1 Lage zweier Geraden $g: \vec{r} = \vec{a} + t\vec{u}$ und $h: \vec{r} = \vec{b} + s\vec{v}$

```mermaid
flowchart TD
    S["Geraden g und h"] --> K{"Richtungsvektoren u, v kollinear?"}
    K -->|"Ja"| P{"Liegt Punkt A von g auf h?"}
    P -->|"Ja"| ID["Identisch (g = h)"]
    P -->|"Nein"| EP["Echt parallel (g || h)"]
    K -->|"Nein"| G{"Gleichung a + tu = b + sv loesbar?"}
    G -->|"Ja"| SN["Schneidend (1 Schnittpunkt S)"]
    G -->|"Nein"| WS["Windschief (kein Schnittpunkt, nicht parallel)"]
```

### 3.2 Lage Gerade $g$ und Ebene $E$ (Koordinatenform)
Man setzt die drei Koordinaten $x(t), y(t), z(t)$ von $g$ direkt in die Koordinatenform $n_1 x + n_2 y + n_3 z + d = 0$ ein und löst nach $t$ auf:
- **Eindeutiges $t$:** $g$ durchstösst $E$ im Schnittpunkt $S$ ($t$ in $g$ einsetzen).
- **Widerspruch ($0 \cdot t = c \neq 0$):** $g$ ist echt parallel zu $E$.
- **Allgemeingültig ($0 \cdot t = 0$):** $g$ liegt vollständig in $E$.

### 3.3 Lage zweier Ebenen $E_1$ und $E_2$
Man vergleicht die Normalenvektoren $\vec{n}_1$ und $\vec{n}_2$:
- $\vec{n}_1 \parallel \vec{n}_2$: Ebenen sind **identisch** (Gleichungen sind Vielfache voneinander) oder **echt parallel**.
- $\vec{n}_1 \nparallel \vec{n}_2$: Ebenen schneiden sich in einer **Schnittgeraden** $s$. Man löst das $2 \times 3$-LGS aus beiden Ebenengleichungen, indem man eine Koordinate frei wählt (z. B. $z = t$).

### 3.4 Schnittwinkel-Formeln
- **Gerade – Gerade:** $\cos\alpha = \dfrac{|\vec{u} \cdot \vec{v}|}{|\vec{u}| \cdot |\vec{v}|}$
- **Ebene – Ebene:** $\cos\alpha = \dfrac{|\vec{n}_1 \cdot \vec{n}_2|}{|\vec{n}_1| \cdot |\vec{n}_2|}$
- **Gerade – Ebene (ACHTUNG: Sinus!):** $\sin\alpha = \dfrac{|\vec{v} \cdot \vec{n}|}{|\vec{v}| \cdot |\vec{n}|}$ (da $\vec{n}$ senkrecht auf $E$ steht, ist der Winkel zwischen $\vec{v}$ und $\vec{n}$ der Komplementärwinkel $90^\circ - \alpha$!).

---

## 4. Abstände im Raum (HNF) und Kugeln

### 4.1 Abstand Punkt $P(p_1|p_2|p_3)$ – Ebene $E$: Hessesche Normalform (HNF)
Dividiert man die Koordinatenform $n_1 x + n_2 y + n_3 z + d = 0$ durch die Länge des Normalenvektors $|\vec{n}| = \sqrt{n_1^2 + n_2^2 + n_3^2}$, erhält man die **Hessesche Normalform**. Durch Einsetzen von $P$ ergibt sich direkt der kürzeste Abstand:

> [!info] Abstandsformel Punkt – Ebene (HNF)
> $$d(P, E) = \frac{|n_1 p_1 + n_2 p_2 + n_3 p_3 + d|}{\sqrt{n_1^2 + n_2^2 + n_3^2}}$$
> *Lotfusspunkt $F$:* Schnittpunkt der Lotgeraden $l: \vec{r} = \vec{p} + t\vec{n}$ mit der Ebene $E$.
> *Spiegelpunkt $P'$:* $\overrightarrow{OP'} = \overrightarrow{OP} + 2\overrightarrow{PF}$.

### 4.2 Weitere wichtige Abstandsformeln
- **Abstand Punkt $P$ – Gerade $g: \vec{r} = \vec{a} + t\vec{v}$:**
  1. *Flächenformel (schnell!):* $d(P, g) = \dfrac{|\overrightarrow{AP} \times \vec{v}|}{|\vec{v}|}$ (Parallelogrammfläche geteilt durch Grundlinie).
  2. *Hilfsebene (liefert auch Lotfusspunkt $F$):* Ebene $H$ durch $P$ mit $\vec{n}_H = \vec{v}$ aufstellen, mit $g$ schneiden $\implies F$, dann $d = |\overrightarrow{PF}|$.
- **Abstand zweier windschiefer Geraden $g(\vec{a}, \vec{u})$ und $h(\vec{b}, \vec{v})$:**
  Mit dem gemeinsamen Normalenvektor $\vec{n} = \vec{u} \times \vec{v}$ gilt:
  $$d(g, h) = \frac{|\overrightarrow{AB} \cdot \vec{n}|}{|\vec{n}|} = \frac{|(\vec{b} - \vec{a}) \cdot (\vec{u} \times \vec{v})|}{|\vec{u} \times \vec{v}|}$$

### 4.3 Kugelgleichung
Eine Kugel $K$ mit Mittelpunkt $M(m_1|m_2|m_3)$ und Radius $r > 0$ besteht aus allen Punkten $X(x|y|z)$ mit $|\overrightarrow{MX}| = r$:

$$(x - m_1)^2 + (y - m_2)^2 + (z - m_3)^2 = r^2$$

- **Lage Ebene $E$ – Kugel $K$:** Berechne $d = d(M, E)$ mit der HNF:
  - $d > r$: kein Schnittpunkt (Passante).
  - $d = r$: **Tangentialebene** (genau ein Berührpunkt $B$, Lotfusspunkt von $M$ auf $E$).
  - $d < r$: **Schnittkreis** mit Mittelpunkt $M_K = F$ und Radius $r_K = \sqrt{r^2 - d^2}$ (Pythagoras!).

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Ebenengleichung aus 3 Punkten & Abstand
> **Aufgabe:** Bestimme die Koordinatenform der Ebene $E$ durch $A(1|0|2)$, $B(3|1|2)$ und $C(1|2|4)$ sowie den Abstand des Punktes $P(4|5|1)$ von $E$.
>
> **Lösung:**
> 1. **Spannvektoren:** $\vec{u} = \overrightarrow{AB} = \begin{pmatrix} 2 \\ 1 \\ 0 \end{pmatrix}$, $\vec{v} = \overrightarrow{AC} = \begin{pmatrix} 0 \\ 2 \\ 2 \end{pmatrix}$.
> 2. **Normalenvektor:**
>    $$\vec{n} = \vec{u} \times \vec{v} = \begin{pmatrix} 1\cdot 2 - 0\cdot 2 \\ 0\cdot 0 - 2\cdot 2 \\ 2\cdot 2 - 1\cdot 0 \end{pmatrix} = \begin{pmatrix} 2 \\ -4 \\ 4 \end{pmatrix} \xrightarrow{:2} \vec{n}_E = \begin{pmatrix} 1 \\ -2 \\ 2 \end{pmatrix}$$
>    *(Probe: $\vec{n}_E \cdot \vec{u} = 2 - 2 + 0 = 0$; $\vec{n}_E \cdot \vec{v} = 0 - 4 + 4 = 0$. Stimmt!)*
> 3. **Koordinatenform:** $x - 2y + 2z + d = 0$. Punkt $A(1|0|2)$ einsetzen:
>    $1 - 0 + 4 + d = 0 \implies d = -5$. Also $E: \; x - 2y + 2z - 5 = 0$.
> 4. **Abstand $d(P, E)$ via HNF:** $|\vec{n}_E| = \sqrt{1^2 + (-2)^2 + 2^2} = \sqrt{9} = 3$.
>    $$d(P, E) = \frac{|4 - 2(5) + 2(1) - 5|}{3} = \frac{|4 - 10 + 2 - 5|}{3} = \frac{|-9|}{3} = 3$$

> [!example] Musterbeispiel 2: Schnittgerade zweier Ebenen
> **Aufgabe:** Bestimme die Schnittgerade $s$ der Ebenen $E_1: \; x + y + z = 4$ und $E_2: \; 2x - y + z = 1$.
>
> **Lösung:**
> $\vec{n}_1 = \begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix}$ und $\vec{n}_2 = \begin{pmatrix} 2 \\ -1 \\ 1 \end{pmatrix}$ sind nicht kollinear $\implies$ Schnittgerade existiert.
> Wir addieren $E_1 + E_2$, um $y$ zu eliminieren:
> $$3x + 2z = 5$$
> Wähle $x = t$ (oder eleganter $z = 3t$, oder $x = 1 + 2t$; wir wählen standardmässig $z = t$):
> - $3x = 5 - 2t \implies x = \frac{5}{3} - \frac{2}{3}t$.
> - In $E_1$ einsetzen: $y = 4 - x - z = 4 - \left(\frac{5}{3} - \frac{2}{3}t\right) - t = \frac{7}{3} - \frac{1}{3}t$.
> - Schnittgerade: $s: \; \vec{r} = \begin{pmatrix} 5/3 \\ 7/3 \\ 0 \end{pmatrix} + t \begin{pmatrix} -2/3 \\ -1/3 \\ 1 \end{pmatrix}$ (oder ganzzahlig mit $t=1 \Rightarrow A(1|2|1)$ und Richtungsvektor $\times 3$: $\vec{r} = \begin{pmatrix} 1 \\ 2 \\ 1 \end{pmatrix} + k \begin{pmatrix} -2 \\ -1 \\ 3 \end{pmatrix}$).

> [!example] Musterbeispiel 3: Abstand windschiefer Geraden
> **Aufgabe:** Berechne den Abstand der windschiefen Geraden $g: \vec{r} = \begin{pmatrix} 1 \\ 0 \\ 1 \end{pmatrix} + t \begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix}$ und $h: \vec{r} = \begin{pmatrix} 0 \\ 2 \\ 3 \end{pmatrix} + s \begin{pmatrix} 0 \\ 1 \\ 1 \end{pmatrix}$.
>
> **Lösung:**
> 1. $\vec{n} = \vec{u} \times \vec{v} = \begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix} \times \begin{pmatrix} 0 \\ 1 \\ 1 \end{pmatrix} = \begin{pmatrix} 1 \\ -1 \\ 1 \end{pmatrix}$, $|\vec{n}| = \sqrt{3}$.
> 2. $\overrightarrow{AB} = \vec{b} - \vec{a} = \begin{pmatrix} -1 \\ 2 \\ 2 \end{pmatrix}$.
> 3. Abstand: $d(g, h) = \dfrac{|\overrightarrow{AB} \cdot \vec{n}|}{|\vec{n}|} = \dfrac{|-1 - 2 + 2|}{\sqrt{3}} = \dfrac{1}{\sqrt{3}} = \dfrac{\sqrt{3}}{3} \approx 0.577$.

---

## Übungsaufgaben

> [!question] Aufgabe 1 (Dreiecksfläche & Winkel)
> Gegeben ist das Dreieck mit $A(1|2|0)$, $B(4|2|4)$ und $C(1|6|0)$. Berechne den Flächeninhalt des Dreiecks und den Innenwinkel $\alpha$ bei $A$.

> [!success]- Lösung anzeigen
> $\vec{u} = \overrightarrow{AB} = \begin{pmatrix} 3 \\ 0 \\ 4 \end{pmatrix}$ mit $|\vec{u}| = 5$; $\quad \vec{v} = \overrightarrow{AC} = \begin{pmatrix} 0 \\ 4 \\ 0 \end{pmatrix}$ mit $|\vec{v}| = 4$.
> - **Winkel $\alpha$:** $\vec{u} \cdot \vec{v} = 3\cdot 0 + 0\cdot 4 + 4\cdot 0 = 0 \implies \alpha = 90^\circ$ (rechtwinkliges Dreieck!).
> - **Flächeninhalt:** $A_\triangle = \frac{1}{2}|\vec{u} \times \vec{v}| = \frac{1}{2}\left|\begin{pmatrix} -16 \\ 0 \\ 12 \end{pmatrix}\right| = \frac{1}{2}\sqrt{256 + 144} = \frac{1}{2}\cdot 20 = 10\,\text{FE}$.
>   *(Probe wegen rechtem Winkel: $\frac{1}{2}\cdot 5 \cdot 4 = 10$.)*

> [!question] Aufgabe 2 (Durchstosspunkt & Schnittwinkel Gerade–Ebene)
> Bestimme den Schnittpunkt $S$ und den Schnittwinkel $\alpha$ zwischen der Geraden $g: \vec{r} = \begin{pmatrix} 1 \\ 2 \\ -1 \end{pmatrix} + t \begin{pmatrix} 2 \\ -1 \\ 2 \end{pmatrix}$ und der Ebene $E: \; 2x + 2y - z = 11$.

> [!success]- Lösung anzeigen
> **Schnittpunkt:** $g$ in $E$ einsetzen:
> $$2(1 + 2t) + 2(2 - t) - (-1 + 2t) = 11 \implies 2 + 4t + 4 - 2t + 1 - 2t = 11 \implies 7 = 11 \text{ (Widerspruch!)}$$
> **Ergebnis:** Die Gerade $g$ ist **echt parallel** zur Ebene $E$! Es gibt keinen Schnittpunkt, und der Schnittwinkel beträgt $\alpha = 0^\circ$.
> *(Prüfung: $\vec{v} \cdot \vec{n} = 2\cdot 2 + (-1)\cdot 2 + 2\cdot (-1) = 4 - 2 - 2 = 0 \implies \vec{v} \perp \vec{n}$.)*

> [!question] Aufgabe 3 (Abstand Punkt – Gerade)
> Berechne den Abstand des Punktes $P(3|1|2)$ von der Geraden $g: \vec{r} = \begin{pmatrix} 1 \\ 1 \\ 0 \end{pmatrix} + t \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix}$.

> [!success]- Lösung anzeigen
> $\overrightarrow{AP} = \begin{pmatrix} 2 \\ 0 \\ 2 \end{pmatrix}$, $\vec{v} = \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix}$ mit $|\vec{v}| = \sqrt{1+4+4} = 3$.
> Kreuzprodukt: $\overrightarrow{AP} \times \vec{v} = \begin{pmatrix} 0\cdot 2 - 2\cdot 2 \\ 2\cdot 1 - 2\cdot 2 \\ 2\cdot 2 - 0\cdot 1 \end{pmatrix} = \begin{pmatrix} -4 \\ -2 \\ 4 \end{pmatrix}$.
> Betrag: $|\overrightarrow{AP} \times \vec{v}| = \sqrt{16 + 4 + 16} = \sqrt{36} = 6$.
> Abstand: $d(P, g) = \frac{6}{3} = 2$.

> [!question] Aufgabe 4 (Kugel und Tangentialebene)
> Eine Kugel $K$ hat die Gleichung $x^2 + y^2 + z^2 - 4x + 2y - 6z = 11$.
> a) Bestimme Mittelpunkt $M$ und Radius $r$.
> b) Prüfe, wie die Ebene $E: \; 2x + 2y + z = 22$ zur Kugel liegt.

> [!success]- Lösung anzeigen
> a) **Quadratische Ergänzung:**
> $$(x - 2)^2 - 4 + (y + 1)^2 - 1 + (z - 3)^2 - 9 = 11 \iff (x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 25$$
> Also $M(2 \mid -1 \mid 3)$ und $r = \sqrt{25} = 5$.
>
> b) **Abstand $d(M, E)$ mit HNF** ($E: 2x + 2y + z - 22 = 0$, $|\vec{n}| = \sqrt{4+4+1} = 3$):
> $$d(M, E) = \frac{|2(2) + 2(-1) + 1(3) - 22|}{3} = \frac{|4 - 2 + 3 - 22|}{3} = \frac{|-17|}{3} \approx 5.67 > 5 = r$$
> Da $d > r$, ist $E$ eine **Passante** (kein Schnittpunkt mit der Kugel).

---

## Active Recall (Selbsttest)

#flashcards

**Woran erkennt man sofort, ob zwei Vektoren orthogonal (senkrecht) zueinander sind?** :: Ihr Skalarprodukt ist gleich $0$: $\vec{a} \cdot \vec{b} = 0$.
**Was liefert der Betrag des Kreuzprodukts $|\vec{a} \times \vec{b}|$ geometrisch?** :: Den Flächeninhalt des von $\vec{a}$ und $\vec{b}$ aufgespannten Parallelogramms (und die Hälfte davon ist die Dreiecksfläche).
**Warum steht in der Schnittwinkelformel zwischen Gerade und Ebene $\sin\alpha$ statt $\cos\alpha$?** :: Weil wir den Winkel zwischen dem Richtungsvektor $\vec{v}$ und dem **Normalenvektor** $\vec{n}$ (der senkrecht auf der Ebene steht) berechnen. Der gesuchte Winkel zur Ebene ist der Komplementärwinkel $90^\circ - \beta$, und $\cos(90^\circ - \alpha) = \sin\alpha$.
**Was bedeutet es, wenn zwei Geraden im Raum «windschief» sind?** :: Sie sind nicht parallel und haben keinen gemeinsamen Schnittpunkt (sie liegen in keiner gemeinsamen Ebene – dies ist erst ab dem $\mathbb{R}^3$ möglich).
**Wie berechnet man den Schnittkreisradius $r_K$, wenn eine Ebene eine Kugel (Radius $r$) im Abstand $d < r$ schneidet?** :: Nach dem Satz des Pythagoras gilt $r_K = \sqrt{r^2 - d^2}$.
**Wofür nutzt man das Spatprodukt $(\vec{a} \times \vec{b}) \cdot \vec{c}$?** :: Sein Betrag ist das Volumen des von $\vec{a}, \vec{b}, \vec{c}$ aufgespannten Spats (und $\frac{1}{6}$ davon das Volumen des Tetraeders). Ist es $0$, sind die drei Vektoren komplanar (linear abhängig).

---

## Vernetzungen

- **Innerhalb der Mathematik:**
  - Vorheriges Kapitel: [[01_Algebra_Gleichungen_und_Grundlagen]] (Gauss-Verfahren für Schnittpunkte und Schnittgeraden).
  - Weiterführend: [[06_Trigonometrie_und_Geometrie]] (Kosinussatz als Herleitung des Skalarprodukts; Stereometrie-Körper).
- **Interdisziplinär:**
  - Physik: [[01_Kinematik_und_Dynamik_Mechanik]] (Kräfte als Vektoren), [[02_Arbeit_Energie_Impuls_und_Drehbewegung]] (Arbeit als Skalarprodukt $W = \vec{F} \cdot \vec{s}$, Drehmoment als Kreuzprodukt $\vec{M} = \vec{r} \times \vec{F}$), [[05_Magnetismus_und_Elektromagnetische_Induktion]] (Lorentzkraft $\vec{F}_L = q(\vec{v} \times \vec{B})$).
  - Überblick: [[00_MOC_Mathematik]] | [[04_Vernetzung_Interdisziplinaer]]
