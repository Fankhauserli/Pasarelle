---
title: "Probetest Mathematik – Schriftlich (180 Min.) & Mündlich (15 Min.)"
subject: "Probetests"
tags: [passerelle2027, probetests, mathematik, pruefungssimulation]
bm_gap: "hoch"
status: "offen"
estimated_hours: 5
---

> [!abstract] Navigation
> [[00_MOC_Probetests|⬅️ MOC Probetests]] | [[00_MOC_Mathematik|📐 MOC Mathematik]] | [[02_Probetest_Naturwissenschaften_Bio_Chemie_Physik|Weiter: Probetest Naturwissenschaften ➡️]] | [[00_HOME_Passerelle_2027|🏠 Dashboard]]

# 📐 Probetest 1: Mathematik (Schriftlich & Mündlich)

> [!info] Offizielle Prüfungsbedingungen (SBFI / SMK)
> - **Schriftliche Prüfung:** **180 Minuten** | **Total: 60 Punkte**
> - **Mündliche Prüfung:** **15 Minuten Vorbereitung** + **15 Minuten Prüfungsgespräch**
> - **Zugelassene Hilfsmittel:** Formelsammlung (*Fundamentum Mathematik und Physik*, unbeschriftet), nicht-CAS / nicht-grafikfähiger Taschenrechner (gemäss SBFI-Liste).
> - **Wichtig:** Der Lösungsweg muss vollständig, nachvollziehbar und sauber dokumentiert sein. Endresultate ohne Herleitung geben 0 Punkte! Runde Zwischenresultate nicht zu früh (Endresultate auf 2–3 signifikante Nachkommastellen oder exakt mit $\pi, e, \sqrt{\phantom{x}}$ angeben).

> [!tip] GIBB Technische BM (TALS) Zeitstrategie (180 Min. = 3 Min. pro Punkt)
> - **Teil A (Analysis, 15 Pkt.):** max. 45 Min.
> - **Teil B (Integralrechnung, 12 Pkt.):** max. 35 Min.
> - **Teil C (3D-Vektorgeometrie, 13 Pkt.):** max. 40 Min.
> - **Teil D (Stochastik, 12 Pkt.):** max. 35 Min.
> - **Teil E (Folgen & Trigonometrie, 8 Pkt.):** max. 20 Min.
> - **Reserve & Kontrolle:** 5 Min. *(Bleibe niemals länger als 5 Min. an einer Teilaufgabe hängen – markieren, weitergehen, später zurückkommen!)*

---

## 📝 TEIL 1: SCHRIFTLICHE PRÜFUNG (180 Minuten | 60 Punkte)

### Teil A: Analysis & Differentialrechnung (15 Punkte)
*Relevante Kapitel: [[02_Funktionen_und_Funktionsklassen]], [[03_Differentialrechnung_und_Kurvendiskussion]]*

#### Aufgabe A1 – Vollständige Kurvendiskussion (9 Punkte)
Gegeben ist die Funktion $f$ mit der Funktionsgleichung:
$$f(x) = (x^2 - 3) \cdot e^{-x}, \quad x \in \mathbb{R}$$

1. Bestimme die **Nullstellen** und den **$y$-Achsenabschnitt** von $f$. *(1.5 Pkt.)*
2. Untersuche das **Verhalten für $x \to -\infty$ und $x \to +\infty$** und gib allfällige Asymptoten an. *(1.5 Pkt.)*
3. Berechne die erste und zweite Ableitung $f'(x)$ und $f''(x)$ in vereinfachter, faktorisierter bzw. ausgeklammerter Form. *(2 Pkt.)*
4. Bestimme alle **lokalen Extrempunkte** (inkl. Art des Extremums mit Nachweis) sowie die **Monotonieintervalle** von $f$. *(2.5 Pkt.)*
5. Bestimme die **$x$-Koordinaten aller Wendepunkte** exakt (Nachweis des Vorzeichenwechsels von $f''$ begründen). *(1.5 Pkt.)*

> [!success]- Musterlösung Aufgabe A1 (9 Punkte)
> **1. Nullstellen & $y$-Achsenabschnitt (1.5 Pkt.):**
> - Nullstellen: $f(x) = 0 \iff (x^2 - 3) \cdot e^{-x} = 0$. Da $e^{-x} > 0$ für alle $x \in \mathbb{R}$, gilt:
>   $$x^2 - 3 = 0 \implies x_1 = -\sqrt{3} \approx -1.73, \quad x_2 = \sqrt{3} \approx 1.73$$
>   Nullstellen: $N_1(-\sqrt{3} \mid 0)$ und $N_2(\sqrt{3} \mid 0)$. *(1 Pkt.)*
> - $y$-Achsenabschnitt: $f(0) = (0^2 - 3) \cdot e^0 = -3 \implies S_y(0 \mid -3)$. *(0.5 Pkt.)*
>
> **2. Grenzwertverhalten & Asymptoten (1.5 Pkt.):**
> - $\lim_{x \to -\infty} (x^2 - 3) e^{-x} = (+\infty) \cdot (+\infty) = +\infty$. *(0.5 Pkt.)*
> - $\lim_{x \to +\infty} \frac{x^2 - 3}{e^x} = 0$, da die Exponentialfunktion $e^x$ für $x \to +\infty$ schneller wächst als jedes Polynom (alternativ zweimal Regel von L'Hôpital: $\lim_{x\to\infty}\frac{2x}{e^x} = \lim_{x\to\infty}\frac{2}{e^x} = 0$). *(0.5 Pkt.)*
> - **Asymptote:** Die $x$-Achse ($y = 0$) ist waagrechte Asymptote für $x \to +\infty$. *(0.5 Pkt.)*
>
> **3. Ableitungen (2 Pkt.):**
> - Produkt- und Kettenregel:
>   $$f'(x) = 2x \cdot e^{-x} + (x^2 - 3) \cdot (-e^{-x}) = (-x^2 + 2x + 3) \cdot e^{-x} = -(x - 3)(x + 1) \cdot e^{-x}$$ *(1 Pkt.)*
> - Zweite Ableitung:
>   $$f''(x) = (-2x + 2) \cdot e^{-x} + (-x^2 + 2x + 3) \cdot (-e^{-x}) = (x^2 - 4x - 1) \cdot e^{-x}$$ *(1 Pkt.)*
>
> **4. Extrempunkte & Monotonie (2.5 Pkt.):**
> - Notwendige Bedingung $f'(x) = 0 \iff -(x - 3)(x + 1) = 0 \implies x_1 = -1,\; x_2 = 3$. *(0.5 Pkt.)*
> - Hinreichende Bedingung ($f''$):
>   - $f''(-1) = (1 + 4 - 1) \cdot e^{1} = 4e > 0 \implies$ **Tiefpunkt** (lokales Minimum).
>     $f(-1) = (1 - 3) \cdot e^{1} = -2e \approx -5.44 \implies T(-1 \mid -2e)$. *(0.75 Pkt.)*
>   - $f''(3) = (9 - 12 - 1) \cdot e^{-3} = -4e^{-3} < 0 \implies$ **Hochpunkt** (lokales Maximum).
>     $f(3) = (9 - 3) \cdot e^{-3} = 6e^{-3} \approx 0.30 \implies H(3 \mid 6e^{-3})$. *(0.75 Pkt.)*
> - **Monotonieintervalle:**
>   - Streng monoton fallend auf $(-\infty, -1]$ und $[3, +\infty)$, da dort $f'(x) \le 0$.
>   - Streng monoton steigend auf $[-1, 3]$, da dort $f'(x) \ge 0$. *(0.5 Pkt.)*
>
> **5. Wendepunkte (1.5 Pkt.):**
> - $f''(x) = 0 \iff x^2 - 4x - 1 = 0$ (da $e^{-x} > 0$).
> - Mit der Mitternachtsformel:
>   $$x_{3,4} = \frac{4 \pm \sqrt{(-4)^2 - 4 \cdot 1 \cdot (-1)}}{2} = \frac{4 \pm \sqrt{20}}{2} = 2 \pm \sqrt{5}$$
>   Also $x_3 = 2 - \sqrt{5} \approx -0.24$ und $x_4 = 2 + \sqrt{5} \approx 4.24$. *(1 Pkt.)*
> - **Nachweis:** Da die Parabel $p(x) = x^2 - 4x - 1$ zwei einfache Nullstellen besitzt (und $e^{-x} > 0$), wechselt $f''(x)$ an beiden Stellen das Vorzeichen (von $+$ nach $-$ bei $x_3$ und von $-$ nach $+$ bei $x_4$). Es liegen somit zwei echte Wendepunkte vor. *(0.5 Pkt.)*

---

#### Aufgabe A2 – Optimierungsaufgabe / Extremwertproblem (6 Punkte)
Ein Industrieunternehmen plant einen **oben offenen**, quaderförmigen Flüssigkeitstank mit **quadratischer Grundfläche** (Seitenlänge $x$, Höhe $h$), der genau ein Volumen von $V = 162\,\text{dm}^3$ fassen soll.
Das verstärkte Edelstahlblech für die Bodenfläche kostet **$6\,\text{CHF/dm}^2$**, während das dünnere Blech für die vier Seitenwände **$4\,\text{CHF/dm}^2$** kostet.

1. Stelle die Kostenfunktion $K(x)$ in Abhängigkeit von der Grundseitenlänge $x$ auf und gib den sinnvollen Definitionsbereich an. *(2 Pkt.)*
2. Berechne die Abmessungen $x$ und $h$, für welche die Materialkosten **minimal** werden, und weise das Minimum rechnerisch nach. *(3 Pkt.)*
3. Wie hoch sind die minimalen Materialkosten? *(1 Pkt.)*

> [!success]- Musterlösung Aufgabe A2 (6 Punkte)
> **1. Zielfunktion & Nebenbedingung (2 Pkt.):**
> - Nebenbedingung (Volumen): $V = x^2 \cdot h = 162 \implies h = \frac{162}{x^2}$ mit $D = \{x \in \mathbb{R} \mid x > 0\}$. *(0.5 Pkt.)*
> - Gesamtkosten $K$: Bodenfläche $A_{\text{Boden}} = x^2$ à $6\,\text{CHF/dm}^2$ plus 4 Seitenwände $A_{\text{Seite}} = 4 \cdot x \cdot h$ à $4\,\text{CHF/dm}^2$:
>   $$K(x) = 6x^2 + 4 \cdot (4xh) = 6x^2 + 16xh$$ *(0.5 Pkt.)*
> - Einsetzen von $h = \frac{162}{x^2}$:
>   $$K(x) = 6x^2 + 16x \cdot \frac{162}{x^2} = 6x^2 + \frac{2592}{x}$$ *(1 Pkt.)*
>
> **2. Minimum bestimmen & nachweisen (3 Pkt.):**
> - Erste Ableitung:
>   $$K'(x) = 12x - \frac{2592}{x^2}$$ *(0.75 Pkt.)*
> - Extremalbedingung $K'(x) = 0$:
>   $$12x = \frac{2592}{x^2} \iff x^3 = \frac{2592}{12} = 216 \implies x = \sqrt[3]{216} = 6\,\text{dm}$$ *(1 Pkt.)*
> - Nachweis des Minimums mit $K''(x)$:
>   $$K''(x) = 12 + \frac{5184}{x^3} \implies K''(6) = 12 + \frac{5184}{216} = 12 + 24 = 36 > 0 \implies \text{lokales Minimum}$$
>   Da $K(x)$ auf $(0, \infty)$ stetig ist, nur diese eine Extremstelle besitzt und $\lim_{x \to 0^+} K(x) = +\infty$ sowie $\lim_{x \to \infty} K(x) = +\infty$ gilt, liegt das **globale Minimum** vor. *(0.75 Pkt.)*
> - Höhe berechnen:
>   $$h = \frac{162}{6^2} = \frac{162}{36} = 4.5\,\text{dm}$$ *(0.5 Pkt.)*
>
> **3. Minimale Gesamtkosten (1 Pkt.):**
> $$K(6) = 6 \cdot 6^2 + \frac{2592}{6} = 216 + 432 = 648\,\text{CHF}$$
> *(Antwortsatz: Bei einer Grundseite von $6\,\text{dm}$ und einer Höhe von $4.5\,\text{dm}$ betragen die minimalen Materialkosten $648\,\text{CHF}$.)*

---

### Teil B: Integralrechnung, Flächen & Rotationskörper (12 Punkte)
*Relevante Kapitel: [[04_Integralrechnung_und_Flaechen]], [[01_Algebra_Gleichungen_und_Grundlagen]]*

#### Aufgabe B1 – Flächenberechnungen (7 Punkte)
Gegeben sind die Parabel $f(x) = -x^2 + 4x + 5$ und die Gerade $g(x) = x + 1$.

1. Berechne die Koordinaten der Schnittpunkte $S_1$ und $S_2$ von $f$ und $g$. *(2 Pkt.)*
2. Berechne den Inhalt der Fläche $A$, die von den Graphen von $f$ und $g$ vollständig eingeschlossen wird (exakt als Bruch und gerundet). *(3 Pkt.)*
3. Berechne zusätzlich den Flächeninhalt $A_1$, den der Graph von $f$ mit der $x$-Achse und der $y$-Achse im **1. Quadranten** einschliesst. *(2 Pkt.)*

> [!success]- Musterlösung Aufgabe B1 (7 Punkte)
> **1. Schnittpunkte (2 Pkt.):**
> $$-x^2 + 4x + 5 = x + 1 \iff x^2 - 3x - 4 = 0 \iff (x - 4)(x + 1) = 0$$
> Lösungen: $x_1 = -1$ und $x_2 = 4$. *(1 Pkt.)*
> Einsetzen in $g(x) = x + 1$:
> - $g(-1) = 0 \implies S_1(-1 \mid 0)$
> - $g(4) = 5 \implies S_2(4 \mid 5)$ *(1 Pkt.)*
>
> **2. Eingeschlossene Fläche $A$ (3 Pkt.):**
> Im Intervall $[-1, 4]$ liegt die nach unten geöffnete Parabel $f$ oberhalb der Geraden $g$ (Kontrolle bei $x=0$: $f(0) = 5 > g(0) = 1$).
> $$A = \int_{-1}^{4} \left(f(x) - g(x)\right)\,dx = \int_{-1}^{4} (-x^2 + 3x + 4)\,dx$$ *(1 Pkt.)*
> Stammfunktion:
> $$A = \left[-\frac{x^3}{3} + \frac{3}{2}x^2 + 4x\right]_{-1}^{4}$$ *(1 Pkt.)*
> Auswerten:
> - Obere Grenze ($x = 4$): $-\frac{64}{3} + \frac{3}{2}\cdot 16 + 16 = -\frac{64}{3} + 40 = \frac{56}{3}$
> - Untere Grenze ($x = -1$): $-\frac{-1}{3} + \frac{3}{2} - 4 = \frac{1}{3} - \frac{5}{2} = -\frac{13}{6}$
> - Differenz:
>   $$A = \frac{56}{3} - \left(-\frac{13}{6}\right) = \frac{112 + 13}{6} = \frac{125}{6} \approx 20.83\,\text{FE}$$ *(1 Pkt.)*
>
> **3. Fläche im 1. Quadranten (2 Pkt.):**
> Nullstellen von $f(x) = 0 \iff -(x - 5)(x + 1) = 0 \implies$ im 1. Quadranten gilt $x \in [0, 5]$ und $f(x) \ge 0$. *(0.5 Pkt.)*
> $$A_1 = \int_{0}^{5} (-x^2 + 4x + 5)\,dx = \left[-\frac{x^3}{3} + 2x^2 + 5x\right]_{0}^{5} = -\frac{125}{3} + 50 + 25 = 75 - \frac{125}{3} = \frac{100}{3} \approx 33.33\,\text{FE}$$ *(1.5 Pkt.)*

---

#### Aufgabe B2 – Rotationskörper (5 Punkte)
Gegeben ist die Wurzelfunktion $h(x) = \sqrt{2x + 1}$ für $x \ge 0$.

1. Die Fläche zwischen dem Graphen von $h$, der $x$-Achse und den Geraden $x = 0$ und $x = 4$ rotiert um die $x$-Achse. Berechne das Volumen $V_x$ des entstehenden Rotationskörpers (exakt in Vielfachen von $\pi$ und gerundet). *(2.5 Pkt.)*
2. Für welche obere Grenze $k > 0$ beträgt das Rotationsvolumen über dem Intervall $[0, k]$ genau $V = 42\pi\,\text{VE}$? *(2.5 Pkt.)*

> [!success]- Musterlösung Aufgabe B2 (5 Punkte)
> **1. Rotationsvolumen über $[0, 4]$ (2.5 Pkt.):**
> Formel für Rotation um die $x$-Achse: $V_x = \pi \int_a^b (h(x))^2\,dx$. *(0.5 Pkt.)*
> $$V_x = \pi \int_0^4 \left(\sqrt{2x + 1}\right)^2\,dx = \pi \int_0^4 (2x + 1)\,dx = \pi \left[x^2 + x\right]_0^4 = \pi (4^2 + 4 - 0) = 20\pi \approx 62.83\,\text{VE}$$ *(2 Pkt.)*
>
> **2. Obere Grenze $k$ bestimmen (2.5 Pkt.):**
> $$V(k) = \pi \int_0^k (2x + 1)\,dx = \pi (k^2 + k)$$ *(1 Pkt.)*
> Gleichsetzen mit $42\pi$:
> $$\pi(k^2 + k) = 42\pi \iff k^2 + k - 42 = 0 \iff (k + 7)(k - 6) = 0$$ *(1 Pkt.)*
> Da $k > 0$ gefordert ist, entfällt $k_1 = -7$ und es folgt eindeutig $k = 6$. *(0.5 Pkt.)*

---

### Teil C: Vektorgeometrie im 3D-Raum (13 Punkte)
*Relevantes Kapitel: [[05_Vektorgeometrie_im_Raum]]*

Gegeben sind die Punkte $A(1 \mid 2 \mid 3)$, $B(3 \mid 4 \mid 0)$ und $C(4 \mid 0 \mid 1)$, welche eine Ebene $E$ festlegen, sowie die Gerade $g$ und der Punkt $S$:
$$g: \vec{r} = \begin{pmatrix} 0 \\ 2 \\ 0 \end{pmatrix} + t \cdot \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix} \quad (t \in \mathbb{R}), \qquad S(7 \mid 7 \mid 8)$$

1. Bestimme eine **Koordinatengleichung der Ebene $E$** durch $A$, $B$ und $C$ in möglichst einfacher, ganzzahliger Form. *(3 Pkt.)*
2. Berechne die Koordinaten des **Schnittpunkts $F$** der Geraden $g$ mit der Ebene $E$ sowie den **Schnittwinkel $\alpha$** zwischen $g$ und $E$ (in Grad auf 2 Nachkommastellen). *(4 Pkt.)*
3. Berechne den **Abstand $d(S, E)$** des Punktes $S$ von der Ebene $E$ mithilfe der Hesseschen Normalform (HNF) sowie das **Volumen $V$ der dreiseitigen Pyramide $ABCS$**. *(4 Pkt.)*
4. Bestimme die Koordinaten des **Spiegelpunktes $S'$**, den man durch Spiegelung von $S$ an der Ebene $E$ erhält. *(2 Pkt.)*

> [!success]- Musterlösung Teil C (13 Punkte)
> **1. Koordinatengleichung von $E$ (3 Pkt.):**
> - Spannvektoren:
>   $$\overrightarrow{AB} = \begin{pmatrix} 3-1 \\ 4-2 \\ 0-3 \end{pmatrix} = \begin{pmatrix} 2 \\ 2 \\ -3 \end{pmatrix}, \qquad \overrightarrow{AC} = \begin{pmatrix} 4-1 \\ 0-2 \\ 1-3 \end{pmatrix} = \begin{pmatrix} 3 \\ -2 \\ -2 \end{pmatrix}$$ *(0.5 Pkt.)*
> - Kreuzprodukt (Normalenvektor):
>   $$\overrightarrow{AB} \times \overrightarrow{AC} = \begin{pmatrix} 2\cdot(-2) - (-3)\cdot(-2) \\ (-3)\cdot 3 - 2\cdot(-2) \\ 2\cdot(-2) - 2\cdot 3 \end{pmatrix} = \begin{pmatrix} -10 \\ -5 \\ -10 \end{pmatrix} = -5 \cdot \begin{pmatrix} 2 \\ 1 \\ 2 \end{pmatrix}$$ *(1.5 Pkt.)*
> - Wir wählen den vereinfachten Normalenvektor $\vec{n} = \begin{pmatrix} 2 \\ 1 \\ 2 \end{pmatrix}$.
>   Ansatz: $2x + y + 2z = d$. Einsetzen von $A(1|2|3)$: $2(1) + 2 + 2(3) = 10$.
>   *(Kontrolle mit $B$: $6+4+0=10$; mit $C$: $8+0+2=10$.)*
>   $$E: 2x + y + 2z = 10$$ *(1 Pkt.)*
>
> **2. Schnittpunkt $F$ & Schnittwinkel $\alpha$ (4 Pkt.):**
> - Geradenkoordinaten $x = t$, $y = 2 + 2t$, $z = 2t$ in $E$ einsetzen:
>   $$2(t) + (2 + 2t) + 2(2t) = 10 \iff 8t + 2 = 10 \iff 8t = 8 \implies t = 1$$ *(1 Pkt.)*
> - Einsetzen von $t = 1$ in $g$: $F(1 \mid 4 \mid 2)$. *(1 Pkt.)*
> - Schnittwinkel $\alpha$ zwischen Gerade (Richtungsvektor $\vec{v} = \begin{pmatrix} 1 \\ 2 \\ 2 \end{pmatrix}$) und Ebene ($\vec{n} = \begin{pmatrix} 2 \\ 1 \\ 2 \end{pmatrix}$):
>   **Achtung:** Bei Gerade–Ebene gilt $\sin(\alpha)$ (nicht $\cos$)!
>   $$|\vec{n}| = \sqrt{2^2 + 1^2 + 2^2} = \sqrt{9} = 3, \qquad |\vec{v}| = \sqrt{1^2 + 2^2 + 2^2} = \sqrt{9} = 3$$
>   $$\sin(\alpha) = \frac{|\vec{n} \cdot \vec{v}|}{|\vec{n}| \cdot |\vec{v}|} = \frac{|2\cdot 1 + 1\cdot 2 + 2\cdot 2|}{3 \cdot 3} = \frac{8}{9}$$ *(1.5 Pkt.)*
>   $$\alpha = \arcsin\left(\frac{8}{9}\right) \approx 62.73^\circ$$ *(0.5 Pkt.)*
>
> **3. Abstand $d(S, E)$ & Pyramidenvolumen $V$ (4 Pkt.):**
> - Hessesche Normalform von $E$ (mit $|\vec{n}| = 3$):
>   $$\frac{2x + y + 2z - 10}{3} = 0$$ *(0.5 Pkt.)*
> - Abstand $h = d(S, E)$ für $S(7|7|8)$:
>   $$h = \frac{|2\cdot 7 + 7 + 2\cdot 8 - 10|}{3} = \frac{|14 + 7 + 16 - 10|}{3} = \frac{27}{3} = 9\,\text{LE}$$ *(1.5 Pkt.)*
> - Grundfläche $G = A_{\triangle ABC}$:
>   $$G = \frac{1}{2} |\overrightarrow{AB} \times \overrightarrow{AC}| = \frac{1}{2} \sqrt{(-10)^2 + (-5)^2 + (-10)^2} = \frac{1}{2} \sqrt{225} = \frac{15}{2} = 7.5\,\text{FE}$$ *(1 Pkt.)*
> - Volumen der Pyramide $ABCS$:
>   $$V = \frac{1}{3} \cdot G \cdot h = \frac{1}{3} \cdot 7.5 \cdot 9 = 22.5\,\text{VE}$$ *(1 Pkt.)*
>
> **4. Spiegelpunkt $S'$ (2 Pkt.):**
> - Lotgerade $\ell$ durch $S$ senkrecht zu $E$:
>   $$\ell: \vec{r} = \begin{pmatrix} 7 \\ 7 \\ 8 \end{pmatrix} + s \cdot \begin{pmatrix} 2 \\ 1 \\ 2 \end{pmatrix}$$
> - Schnittpunkt (Lotfusspunkt $L$) mit $E$:
>   $$2(7 + 2s) + (7 + s) + 2(8 + 2s) = 10 \iff 37 + 9s = 10 \iff 9s = -27 \implies s = -3$$ *(1 Pkt.)*
> - Für den Spiegelpunkt $S'$ geht man den doppelten Parameterweg ($2s = -6$):
>   $$\overrightarrow{OS'} = \begin{pmatrix} 7 \\ 7 \\ 8 \end{pmatrix} + (-6) \cdot \begin{pmatrix} 2 \\ 1 \\ 2 \end{pmatrix} = \begin{pmatrix} -5 \\ 1 \\ -4 \end{pmatrix} \implies S'(-5 \mid 1 \mid -4)$$ *(1 Pkt.)*

---

### Teil D: Stochastik (12 Punkte)
*Relevantes Kapitel: [[07_Stochastik_Kombinatorik_und_Wahrscheinlichkeit]]*

#### Aufgabe D1 – Kombinatorik (4 Punkte)
In einer Entwicklungsabteilung arbeiten **8 Technikerinnen** und **6 Techniker**. Für ein neues Projekt wird ein **5-köpfiges Team** (ohne Rangordnung) zusammengestellt.

1. Wie viele verschiedene Teams sind insgesamt möglich? *(1 Pkt.)*
2. Wie gross ist die Wahrscheinlichkeit, bei zufälliger Auslosung genau **3 Technikerinnen und 2 Techniker** auszuwählen? *(1.5 Pkt.)*
3. Wie viele verschiedene Teams enthalten **mindestens eine Technikerin**? *(1.5 Pkt.)*

> [!success]- Musterlösung Aufgabe D1 (4 Punkte)
> **1. Gesamtanzahl (1 Pkt.):**
> Ziehen ohne Zurücklegen und ohne Berücksichtigung der Reihenfolge (Kombination):
> $$\binom{14}{5} = \frac{14 \cdot 13 \cdot 12 \cdot 11 \cdot 10}{5 \cdot 4 \cdot 3 \cdot 2 \cdot 1} = 2002$$
>
> **2. Genau 3 Technikerinnen und 2 Techniker (1.5 Pkt.):**
> - Anzahl günstiger Teams: $\binom{8}{3} \cdot \binom{6}{2} = 56 \cdot 15 = 840$. *(1 Pkt.)*
> - Wahrscheinlichkeit: $P = \frac{840}{2002} = \frac{60}{143} \approx 0.4196 = 41.96\,\%$. *(0.5 Pkt.)*
>
> **3. Mindestens eine Technikerin (1.5 Pkt.):**
> Gegenereignis: **0 Technikerinnen** (= alle 5 Personen sind Techniker): $\binom{6}{5} = 6$.
> $$\text{Anzahl} = \binom{14}{5} - \binom{6}{5} = 2002 - 6 = 1996\text{ Teams}$$

---

#### Aufgabe D2 – Bedingte Wahrscheinlichkeit & Satz von Bayes (4 Punkte)
Eine Firma produziert Präzisionssensoren auf zwei Maschinen:
- Maschine $M_1$ produziert **$60\,\%$** der gesamten Stückzahl; ihre Ausschussquote beträgt **$2\,\%$**.
- Maschine $M_2$ produziert **$40\,\%$** der gesamten Stückzahl; ihre Ausschussquote beträgt **$5\,\%$**.

1. Zeichne ein vollständiges Baumdiagramm und berechne die Wahrscheinlichkeit, dass ein zufällig ausgewähltes Bauteil defekt ($D$) ist. *(2 Pkt.)*
2. Bei der Qualitätskontrolle wird ein **defektes** Bauteil entdeckt. Wie gross ist die Wahrscheinlichkeit, dass es von Maschine $M_2$ produziert wurde? *(2 Pkt.)*

> [!success]- Musterlösung Aufgabe D2 (4 Punkte)
> **1. Totale Wahrscheinlichkeit $P(D)$ (2 Pkt.):**
> - Gegeben: $P(M_1) = 0.60$, $P(D \mid M_1) = 0.02$; $P(M_2) = 0.40$, $P(D \mid M_2) = 0.05$. *(Baumdiagramm korrekt beschriftet: 1 Pkt.)*
> - Satz der totalen Wahrscheinlichkeit:
>   $$P(D) = P(M_1) \cdot P(D \mid M_1) + P(M_2) \cdot P(D \mid M_2) = 0.60 \cdot 0.02 + 0.40 \cdot 0.05 = 0.012 + 0.020 = 0.032 = 3.2\,\%$$ *(1 Pkt.)*
>
> **2. Satz von Bayes $P(M_2 \mid D)$ (2 Pkt.):**
> $$P(M_2 \mid D) = \frac{P(M_2 \cap D)}{P(D)} = \frac{0.40 \cdot 0.05}{0.032} = \frac{0.020}{0.032} = \frac{5}{8} = 0.625 = 62.5\,\%$$
> *(Obwohl $M_2$ weniger produziert, stammen $62.5\,\%$ aller defekten Teile von ihr.)*

---

#### Aufgabe D3 – Binomialverteilung (4 Punkte)
In einer Großserie ist jedes Bauteil unabhängig voneinander mit Wahrscheinlichkeit $p = 0.10$ fehlerhaft. Es wird eine Stichprobe von $n = 20$ Bauteilen entnommen. Die Zufallsvariable $X$ beschreibt die Anzahl fehlerhafter Bauteile in der Stichprobe.

1. Berechne Erwartungswert $\mu$ und Standardabweichung $\sigma$ von $X$. *(1 Pkt.)*
2. Berechne die Wahrscheinlichkeit, dass **mindestens 2** Bauteile fehlerhaft sind. *(1.5 Pkt.)*
3. Wie viele Bauteile $n$ müssen mindestens geprüft werden, damit mit einer Wahrscheinlichkeit von **mindestens $99\,\%$** mindestens ein fehlerhaftes Bauteil entdeckt wird? *(1.5 Pkt.)*

> [!success]- Musterlösung Aufgabe D3 (4 Punkte)
> **1. Erwartungswert & Standardabweichung (1 Pkt.):**
> $X \sim B(20;\, 0.10)$:
> $$\mu = n \cdot p = 20 \cdot 0.10 = 2.0, \qquad \sigma = \sqrt{n \cdot p \cdot (1-p)} = \sqrt{20 \cdot 0.10 \cdot 0.90} = \sqrt{1.8} \approx 1.34$$
>
> **2. $P(X \ge 2)$ (1.5 Pkt.):**
> Über das Gegenereignis ($X = 0$ oder $X = 1$):
> $$P(X \ge 2) = 1 - P(X = 0) - P(X = 1) = 1 - 0.9^{20} - \binom{20}{1} \cdot 0.1^1 \cdot 0.9^{19}$$
> $$P(X \ge 2) = 1 - 0.12158 - 0.27017 = 0.60825 \approx 60.83\,\%$$
>
> **3. Mindestens-Aufgabe (1.5 Pkt.):**
> Bedingung: $P(X \ge 1) \ge 0.99 \iff 1 - P(X = 0) \ge 0.99 \iff 1 - 0.9^n \ge 0.99 \iff 0.9^n \le 0.01$. *(0.5 Pkt.)*
> Logarithmieren (Achtung: $\ln(0.9) < 0$, daher dreht sich das Ungleichheitszeichen um!):
> $$n \cdot \ln(0.9) \le \ln(0.01) \iff n \ge \frac{\ln(0.01)}{\ln(0.9)} \approx \frac{-4.6052}{-0.10536} \approx 43.71$$ *(0.5 Pkt.)*
> Es müssen mindestens **$n = 44$ Bauteile** geprüft werden. *(0.5 Pkt.)*

---

### Teil E: Folgen, Wachstum & Trigonometrie (8 Punkte)
*Relevante Kapitel: [[08_Folgen_Reihen_und_Wachstum]], [[06_Trigonometrie_und_Geometrie]]*

#### Aufgabe E1 – Geometrische Reihe / Medikamentenabbau (4 Punkte)
Ein Patient nimmt täglich um 08:00 Uhr eine Tablette mit $100\,\text{mg}$ eines Wirkstoffs ein. Innerhalb von 24 Stunden baut der Körper jeweils **$40\,\%$** der vorhandenen Wirkstoffmenge ab.

1. Berechne die Wirkstoffmenge im Körper **direkt nach der 5. Einnahme** (auf 2 Nachkommastellen). *(2 Pkt.)*
2. Welchem **langfristigen Grenzwert** (Gleichgewichtszustand) nähert sich die Wirkstoffmenge direkt nach einer Einnahme bei jahrelanger Therapie an? *(2 Pkt.)*

> [!success]- Musterlösung Aufgabe E1 (4 Punkte)
> **1. Wirkstoffmenge nach der 5. Einnahme (2 Pkt.):**
> Da $40\,\%$ abgebaut werden, verbleiben pro Tag $q = 1 - 0.40 = 0.60$ ($60\,\%$) im Körper.
> Direkt nach der $n$-ten Einnahme bildet die Gesamtmenge eine endliche geometrische Reihe mit $a_1 = 100\,\text{mg}$ und $q = 0.60$:
> $$s_5 = 100 + 100\cdot 0.6 + 100\cdot 0.6^2 + 100\cdot 0.6^3 + 100\cdot 0.6^4 = 100 \cdot \frac{1 - 0.6^5}{1 - 0.6}$$ *(1 Pkt.)*
> $$s_5 = 250 \cdot (1 - 0.07776) = 250 \cdot 0.92224 = 230.56\,\text{mg}$$ *(1 Pkt.)*
>
> **2. Langfristiger Grenzwert (2 Pkt.):**
> Da $|q| = 0.60 < 1$, konvergiert die unendliche geometrische Reihe:
> $$s_\infty = \frac{a_1}{1 - q} = \frac{100}{1 - 0.60} = \frac{100}{0.40} = 250\,\text{mg}$$
> *(Hinweis zur Plausibilität: Im Gleichgewicht baut der Körper pro Tag $40\,\%$ von $250\,\text{mg} = 100\,\text{mg}$ ab – genau so viel, wie täglich neu zugeführt wird!)*

---

#### Aufgabe E2 – Allgemeine Trigonometrie & Gleichung (4 Punkte)
1. In einem allgemeinen Dreieck $ABC$ sind $a = 7\,\text{cm}$, $b = 10\,\text{cm}$ und der eingeschlossene Winkel $\gamma = 60^\circ$ gegeben. Berechne die Länge der Seite $c$ (exakt und gerundet) sowie den Flächeninhalt $A$ des Dreiecks. *(2 Pkt.)*
2. Löse die folgende trigonometrische Gleichung exakt im Intervall $x \in [0, 2\pi)$:
   $$2\sin^2(x) - \sin(x) - 1 = 0$$ *(2 Pkt.)*

> [!success]- Musterlösung Aufgabe E2 (4 Punkte)
> **1. Dreiecksberechnung (2 Pkt.):**
> - Kosinussatz:
>   $$c^2 = a^2 + b^2 - 2ab\cos(\gamma) = 7^2 + 10^2 - 2 \cdot 7 \cdot 10 \cdot \cos(60^\circ) = 49 + 100 - 140 \cdot 0.5 = 79$$
>   $$c = \sqrt{79} \approx 8.89\,\text{cm}$$ *(1 Pkt.)*
> - Flächenformel:
>   $$A = \frac{1}{2} a b \sin(\gamma) = \frac{1}{2} \cdot 7 \cdot 10 \cdot \frac{\sqrt{3}}{2} = \frac{35\sqrt{3}}{2} \approx 30.31\,\text{cm}^2$$ *(1 Pkt.)*
>
> **2. Trigonometrische Gleichung (2 Pkt.):**
> Substitution $u = \sin(x)$:
> $$2u^2 - u - 1 = 0 \implies u_{1,2} = \frac{1 \pm \sqrt{1 + 8}}{4} = \frac{1 \pm 3}{4} \implies u_1 = 1,\; u_2 = -\frac{1}{2}$$ *(1 Pkt.)*
> Rücksubstitution im Intervall $[0, 2\pi)$:
> - $\sin(x) = 1 \implies x_1 = \frac{\pi}{2}$
> - $\sin(x) = -\frac{1}{2} \implies x_2 = \frac{7\pi}{6}$ (3. Quadrant) und $x_3 = \frac{11\pi}{6}$ (4. Quadrant).
> $$\mathbb{L} = \left\{\frac{\pi}{2},\; \frac{7\pi}{6},\; \frac{11\pi}{6}\right\}$$ *(1 Pkt.)*

---

## 📊 Notenskala Schriftliche Prüfung (60 Punkte)

$$\text{Note} = 1 + 5 \cdot \frac{\text{Erreichte Punkte}}{60}$$

| Erreichte Punkte | Prozent | Note (ungerundet) | Zeugnisnote (gerundet auf 0.5) | Bewertung |
|---|---|---|---|---|
| 57 – 60 Pkt. | 95 – 100 % | 5.75 – 6.00 | **6.0** | Sehr gut |
| 51 – 56.5 Pkt. | 85 – 94 % | 5.25 – 5.71 | **5.5** | Gut – Sehr gut |
| 45 – 50.5 Pkt. | 75 – 84 % | 4.75 – 5.21 | **5.0** | Gut |
| 39 – 44.5 Pkt. | 65 – 74 % | 4.25 – 4.71 | **4.5** | Befriedigend – Gut |
| 33 – 38.5 Pkt. | 55 – 64 % | 3.75 – 4.21 | **4.0** *(ab 36 Pkt. streng)* | Genügend |
| 27 – 32.5 Pkt. | 45 – 54 % | 3.25 – 3.71 | **3.5** | Ungenügend |
| < 27 Pkt. | < 45 % | < 3.25 | **≤ 3.0** | Deutlich ungenügend |

---

## 🗣️ TEIL 2: MÜNDLICHE PRÜFUNG (15 Min. Vorbereitung + 15 Min. Gespräch)

> [!info] Ablauf der mündlichen Mathematikprüfung (Passerelle)
> Du erhältst in der Vorbereitungszeit (15 Min.) 1–2 Aufgabenblätter (erlaubt: meist *Fundamentum* & TR, prüfe die aktuelle Einladung!). In der 15-minütigen Prüfung präsentierst du deine Lösungswege an der Wandtafel oder auf Papier. Die beiden Experten unterbrechen dich gezielt mit **Verständnis- und Transferfragen (Impulsfragen)**, um zu prüfen, ob du die Konzepte wirklich verstehst oder nur Rezepte auswendig gelernt hast.

### Mündliche Aufgabe M1: Funktionenschar & Integral (Analysis)
*Relevante Kapitel: [[03_Differentialrechnung_und_Kurvendiskussion]], [[04_Integralrechnung_und_Flaechen]]*

Gegeben ist die Funktionenschar $f_a(x) = x^3 - a x$ mit dem Parameter $a > 0$.

1. Bestimme in Abhängigkeit von $a$ die **Nullstellen** und die **lokalen Extrempunkte** von $f_a$.
2. Für welchen Wert von $a$ schliesst der Graph von $f_a$ mit der $x$-Achse im **4. Quadranten** (also für $x \ge 0$) eine Fläche vom Inhalt $A = 4\,\text{FE}$ ein?

**Typische Impulsfragen der Experten im Prüfungsgespräch:**
- *Impuls 1:* «Welche Symmetrie besitzt der Graph von $f_a$, und was folgt daraus sofort für die Lage der Wendepunkte und die Integralfläche von $-\sqrt{a}$ bis $+\sqrt{a}$?»
- *Impuls 2:* «Was passiert geometrisch mit den Extrempunkten, wenn wir den Parameter $a$ gegen $0$ laufen lassen oder sogar $a < 0$ wählen?»
- *Impuls 3:* «Wie lautet die Gleichung der **Ortskurve**, auf der alle Tiefpunkte von $f_a$ liegen?»

> [!success]- Musterlösung & Antworten auf Impulsfragen (M1)
> **1. Nullstellen & Extrempunkte:**
> - Nullstellen: $x^3 - ax = x(x^2 - a) = 0 \implies x_1 = 0,\; x_{2,3} = \pm\sqrt{a}$.
> - Ableitungen: $f_a'(x) = 3x^2 - a$, $f_a''(x) = 6x$.
> - $f_a'(x) = 0 \implies x = \pm\sqrt{\frac{a}{3}}$.
> - Für $x = +\sqrt{\frac{a}{3}}$: $f_a'' > 0 \implies$ **Tiefpunkt** $T\left(\sqrt{\frac{a}{3}} \,\middle|\, -\frac{2}{3}a\sqrt{\frac{a}{3}}\right)$.
> - Für $x = -\sqrt{\frac{a}{3}}$: $f_a'' < 0 \implies$ **Hochpunkt** $H\left(-\sqrt{\frac{a}{3}} \,\middle|\, +\frac{2}{3}a\sqrt{\frac{a}{3}}\right)$.
>
> **2. Parameter $a$ für Fläche $A = 4$ im 4. Quadranten:**
> Auf $[0, \sqrt{a}]$ verläuft $f_a(x) \le 0$, daher nehmen wir den Betrag (bzw. das negative Integral):
> $$A = -\int_0^{\sqrt{a}} (x^3 - ax)\,dx = -\left[\frac{x^4}{4} - \frac{a}{2}x^2\right]_0^{\sqrt{a}} = -\left(\frac{a^2}{4} - \frac{a^2}{2}\right) = \frac{a^2}{4}$$
> Gleichsetzen: $\frac{a^2}{4} = 4 \iff a^2 = 16 \implies a = 4$ (da $a > 0$).
>
> **Antworten auf die Experten-Impulsfragen:**
> - *Impuls 1:* $f_a(-x) = -f_a(x)$ $\implies$ **punktsymmetrisch zum Ursprung** $(0|0)$. Daraus folgt sofort: Der Ursprung ist der einzige Wendepunkt ($f_a''(0) = 0$), und $\int_{-\sqrt{a}}^{\sqrt{a}} f_a(x)\,dx = 0$ (orientierte Flächen heben sich auf!).
> - *Impuls 2:* Für $a \to 0^+$ wandern beide Extrempunkte in den Ursprung und verschmelzen bei $a = 0$ zu einem **Sattelpunkt** ($f_0(x) = x^3$). Für $a < 0$ gilt $f_a'(x) = 3x^2 - a > 0$ überall $\implies$ streng monoton steigend, **keine Extrempunkte** mehr!
> - *Impuls 3 (Ortskurve der Tiefpunkte):* Aus $x = \sqrt{\frac{a}{3}}$ folgt $a = 3x^2$. Eingesetzt in $y = x^3 - ax = x^3 - 3x^3 = -2x^3$ (für $x > 0$). Alle Tiefpunkte liegen auf der Kurve $y = -2x^3$!

---

### Mündliche Aufgabe M2: Lagebeziehungen im Raum & Wahrscheinlichkeit
*Relevante Kapitel: [[05_Vektorgeometrie_im_Raum]], [[07_Stochastik_Kombinatorik_und_Wahrscheinlichkeit]]*

Gegeben sind die beiden Geraden im $\mathbb{R}^3$:
$$g: \vec{r} = \begin{pmatrix} 1 \\ 0 \\ 2 \end{pmatrix} + t \cdot \begin{pmatrix} 2 \\ 1 \\ -1 \end{pmatrix}, \qquad h: \vec{r} = \begin{pmatrix} 3 \\ 2 \\ 1 \end{pmatrix} + s \cdot \begin{pmatrix} 1 \\ -1 \\ 2 \end{pmatrix}$$

1. Untersuche die **gegenseitige Lage** der beiden Geraden $g$ und $h$ (parallel, identisch, schneidend oder windschief?).
2. Beschreibe konzeptionell (ohne vollständige Rechnung), wie man den **kürzesten Abstand** zwischen zwei windschiefen Geraden im $\mathbb{R}^3$ berechnet.

**Typische Impulsfragen der Experten im Prüfungsgespräch:**
- *Impuls 1:* «Warum reicht es beim Nachweis auf Windschiefheit nicht aus, nur zu zeigen, dass die Richtungsvektoren nicht kollinear sind?»
- *Impuls 2:* «Wie ändert sich das Gleichungssystem für den Schnittpunkt, wenn die beiden Geraden tatsächlich einen Schnittpunkt hätten?»
- *Impuls 3 (Kurzer Themenwechsel Stochastik):* «Wann darf man eine Binomialverteilung verwenden, und was unterscheidet sie von der hypergeometrischen Verteilung (Lotto-Modell)?»

> [!success]- Musterlösung & Antworten auf Impulsfragen (M2)
> **1. Lagebeziehung von $g$ und $h$:**
> - **Richtungsvektoren prüfen:** $\vec{u} = \begin{pmatrix} 2 \\ 1 \\ -1 \end{pmatrix}$ und $\vec{v} = \begin{pmatrix} 1 \\ -1 \\ 2 \end{pmatrix}$ sind **nicht kollinear** (da $\frac{2}{1} \ne \frac{1}{-1}$). Somit sind $g$ und $h$ weder parallel noch identisch – sie sind entweder **schneidend** oder **windschief**.
> - **Schnittpunkt-Ansatz:**
>   1. $1 + 2t = 3 + s \implies s = 2t - 2$
>   2. $t = 2 - s$
>   3. $2 - t = 1 + 2s$
> - Aus (1) in (2): $t = 2 - (2t - 2) = 4 - 2t \implies 3t = 4 \implies t = \frac{4}{3}$, und $s = \frac{8}{3} - 2 = \frac{2}{3}$.
> - **Kontrolle in (3):** Links: $2 - \frac{4}{3} = \frac{2}{3}$. Rechts: $1 + 2 \cdot \frac{2}{3} = \frac{7}{3}$. Da $\frac{2}{3} \ne \frac{7}{3}$, liegt ein Widerspruch vor!
> - **Fazit:** Die Geraden $g$ und $h$ sind **windschief**.
>
> **2. Kürzester Abstand windschiefer Geraden (Konzept):**
> - **Methode (Hilfsebene + HNF):** Bilde den gemeinsamen Normalenvektor $\vec{n} = \vec{u} \times \vec{v}$ (steht senkrecht auf beiden Geraden). Stelle damit die Ebene $E$ auf, die $g$ enthält und parallel zu $h$ ist. Der Abstand eines beliebigen Punktes $Q \in h$ von $E$ (via HNF: $d = \frac{|\overrightarrow{PQ} \cdot \vec{n}|}{|\vec{n}|}$) ist der kürzeste Abstand der windschiefen Geraden!
>
> **Antworten auf die Experten-Impulsfragen:**
> - *Impuls 1:* Nicht-kollineare Richtungsvektoren schliessen nur Parallelität/Identität aus – im 3D-Raum können sich die Geraden trotzdem noch schneiden (dann liegen sie in einer gemeinsamen Ebene) oder aneinander vorbeilaufen (windschief).
> - *Impuls 2:* Das überbestimmte lineare Gleichungssystem (3 Gleichungen für 2 Unbekannte $t, s$) wäre dann widerspruchsfrei lösbar – die aus zwei Gleichungen gefundenen Werte $t, s$ würden auch die dritte Gleichung erfüllen!
> - *Impuls 3 (Stochastik):* Die **Binomialverteilung** setzt konstante Erfolgswahrscheinlichkeit $p$ und **Unabhängigkeit** der Ziehungen voraus (Ziehen **mit Zurücklegen**). Zieht man aus einer endlichen Gesamtheit **ohne Zurücklegen** (wie beim Lotto oder Ausschusswahl), ändert sich $p$ nach jedem Zug $\implies$ **hypergeometrische Verteilung**!

---

## 🔄 Nachbereitung & Fehleranalyse
- [ ] Alle Rechen- und Denkfehler im [[Template_Fehlerprotokoll]] eingetragen.
- [ ] Schwachstellen-Kapitel im [[00_MOC_Mathematik]] markiert und wiederholt.
- [ ] Notenergebnis im [[00_MOC_Probetests]] eingetragen.
