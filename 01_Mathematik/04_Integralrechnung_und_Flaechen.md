---
title: "04 Integralrechnung und Flächen"
subject: "Mathematik"
chapter: 4
tags:
  - passerelle2027
  - mathematik
  - analysis
  - integralrechnung
  - flaechen
bm_gap: "sehr hoch"
status: "offen"
estimated_hours: 18
---

# 04 Integralrechnung und Flächen

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP08_Mathematik_Analysis_Differential_und_Integral|EP08: Analysis – Ableiten & Integrieren]]
> ![[EP08_Mathematik_Analysis_Differential_und_Integral.mp3]]

> [!abstract] 🖼️ Visuelle Übersicht: Zusammenhang Ableitung & Integral-Fläche
> ![[Grafik_Mathe_Kurvendiskussion_Integral.jpg]]

⬅️ [[03_Differentialrechnung_und_Kurvendiskussion|03 Differentialrechnung]] | 🏠 [[00_HOME_Passerelle_2027|Dashboard]] | 📐 [[00_MOC_Mathematik|MOC Mathematik]] | ➡️ [[05_Vektorgeometrie_im_Raum|05 Vektorgeometrie im Raum]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Bekannt aus der TALS:** Integralrechnung ist kein Bestandteil der Technischen BM (höchstens anschauliche Flächen unter einem $v$-$t$-Diagramm in Physik).
> **Neu an der Passerelle (SEHR HOHER GAP):** Du baust direkt auf Kapitel 3 auf und lernst Stammfunktionen, den Hauptsatz der Differential- und Integralrechnung (HDI), systematische Integrationstechniken (lineare Substitution, partielle Integration), Flächenberechnungen (inkl. Nullstellen-Aufspaltung), Rotationskörper um die $x$-Achse, uneigentliche Integrale sowie physikalische Anwendungen (Weg, Arbeit).

---

## Lernziele (SMK-Richtlinien)

- [ ] Ich verstehe den Begriff der Stammfunktion $F(x)$ und des unbestimmten Integrals $\int f(x)\,\mathrm{d}x = F(x) + C$.
- [ ] Ich kann das bestimmte Integral als Grenzwert von Ober- und Untersummen (orientierter Flächeninhalt) interpretieren und mit dem Hauptsatz der Differential- und Integralrechnung (HDI) berechnen.
- [ ] Ich beherrsche die Grundintegrale sowie Summen-, Faktor-, lineare Substitutionsregel und die partielle Integration.
- [ ] Ich kann Flächeninhalte zwischen einem Funktionsgraphen und der $x$-Achse sowie zwischen zwei Funktionsgraphen exakt berechnen.
- [ ] Ich kann das Volumen von Rotationskörpern bei Rotation um die $x$-Achse berechnen.
- [ ] Ich kann uneigentliche Integrale (unbeschränkte Integrationsgrenzen oder Polstellen) auf Konvergenz untersuchen und auswerten.
- [ ] Ich kann Integrale physikalisch deuten (z. B. Weg aus Geschwindigkeit, Arbeit aus Kraft).

---

## 1. Stammfunktion und unbestimmtes Integral

Integrieren ist die **Umkehrung des Differenzierens** (Aufleiten).

> [!info] Definition: Stammfunktion & Unbestimmtes Integral
> Eine differenzierbare Funktion $F$ heisst **Stammfunktion** von $f$ auf einem Intervall $I$, wenn für alle $x \in I$ gilt:
> $$F'(x) = f(x)$$
> Da jede additive Konstante $C \in \mathbb{R}$ beim Ableiten wegfällt, hat jede Funktion unendlich viele Stammfunktionen, die sich nur um eine Konstante unterscheiden. Ihre Gesamtheit nennt man das **unbestimmte Integral**:
> $$\int f(x)\,\mathrm{d}x = F(x) + C \quad (C \in \mathbb{R})$$

### Tabelle wichtiger Grundintegrale

| Funktion $f(x)$ | Stammfunktion $F(x)$ | Bedingung / Hinweis |
|---|---|---|
| $c$ (Konstante) | $c \cdot x$ | — |
| $x^n$ ($n \neq -1$) | $\dfrac{1}{n + 1} x^{n+1}$ | **Gilt für alle $n \in \mathbb{R} \setminus \{-1\}$!** |
| $\dfrac{1}{x} = x^{-1}$ | $\ln|x|$ | Betragsstriche nicht vergessen! |
| $e^x$ | $e^x$ | — |
| $a^x$ ($a > 0, a \neq 1$) | $\dfrac{a^x}{\ln(a)}$ | Probe durch Ableiten: $\frac{a^x \ln a}{\ln a} = a^x$ |
| $\sin(x)$ | $-\cos(x)$ | Achtung auf das Minuszeichen! |
| $\cos(x)$ | $\sin(x)$ | — |
| $\dfrac{1}{\cos^2(x)}$ | $\tan(x)$ | — |

---

## 2. Das bestimmte Integral und der Hauptsatz (HDI)

Teilt man ein Intervall $[a; b]$ in $n$ schmale Rechtecke der Breite $\Delta x = \frac{b-a}{n}$ und lässt $n \to \infty$ gehen, so nähern sich Untersumme und Obersumme demselben Grenzwert an – dem **bestimmten Integral** $\int_a^b f(x)\,\mathrm{d}x$.

> [!info] Hauptsatz der Differential- und Integralrechnung (HDI)
> Ist $f$ auf $[a; b]$ stetig und $F$ eine beliebige Stammfunktion von $f$ (also $F' = f$), so gilt:
> $$\int_a^b f(x)\,\mathrm{d}x = \Big[F(x)\Big]_a^b = F(b) - F(a)$$
> *(«Obergrenze minus Untergrenze»)*

**Wichtige Rechenregeln für bestimmte Integrale:**
1. **Vertauschen der Grenzen:** $\int_b^a f(x)\,\mathrm{d}x = -\int_a^b f(x)\,\mathrm{d}x$
2. **Gleiche Grenzen:** $\int_a^a f(x)\,\mathrm{d}x = 0$
3. **Intervalladditivität:** $\int_a^b f(x)\,\mathrm{d}x + \int_b^c f(x)\,\mathrm{d}x = \int_a^c f(x)\,\mathrm{d}x$
4. **Linearität:** $\int_a^b \big(c_1 f(x) + c_2 g(x)\big)\,\mathrm{d}x = c_1 \int_a^b f(x)\,\mathrm{d}x + c_2 \int_a^b g(x)\,\mathrm{d}x$

---

## 3. Integrationsmethoden

```mermaid
flowchart TD
    I["Integral loesen"] --> T1{"Grundintegral / Summe / Faktor?"}
    T1 -->|"Ja"| G["Direkt aus Tabelle + Linearitaet"]
    T1 -->|"Nein"| T2{"Innere Funktion linear: f(ax + b)?"}
    T2 -->|"Ja"| LS["Lineare Substitution: (1/a) * F(ax + b)"]
    T2 -->|"Nein"| T3{"Produkt u'(x)*v(x) oder ln(x)?"}
    T3 -->|"Ja"| PI["Partielle Integration"]
    T3 -->|"Nein"| T4{"Typ g'(x)/g(x) oder f(g(x))*g'(x)?"}
    T4 -->|"Ja"| AS["Allgemeine Substitution u = g(x)"]
```

### 3.1 Lineare Substitution
Für eine verkettete Funktion mit **linearer** innerer Funktion $g(x) = ax + b$ ($a \neq 0$) gilt:

$$\int f(ax + b)\,\mathrm{d}x = \frac{1}{a} \cdot F(ax + b) + C$$

*Beispiele:* $\int e^{3x-1}\,\mathrm{d}x = \frac{1}{3}e^{3x-1} + C$; $\quad \int \cos(2x)\,\mathrm{d}x = \frac{1}{2}\sin(2x) + C$.

### 3.2 Allgemeine Substitution (inkl. logarithmische Integration)
Steht im Integranden die innere Ableitung als Faktor, substituiert man $u = g(x) \implies \frac{\mathrm{d}u}{\mathrm{d}x} = g'(x) \implies \mathrm{d}x = \frac{\mathrm{d}u}{g'(x)}$:

$$\int f\big(g(x)\big) \cdot g'(x)\,\mathrm{d}x = \int f(u)\,\mathrm{d}u = F\big(g(x)\big) + C$$

**Spezialfall (sehr beliebt an der Passerelle!):** Steht im Zähler die Ableitung des Nenners:
$$\int \frac{g'(x)}{g(x)}\,\mathrm{d}x = \ln|g(x)| + C$$

*Bei bestimmten Integralen:* Entweder die Grenzen mitsubstituieren ($u_1 = g(a), u_2 = g(b)$) oder nach dem Integrieren rücksubstituieren und die ursprünglichen Grenzen $a, b$ einsetzen!

### 3.3 Partielle Integration (Umkehrung der Produktregel)
Aus $(u \cdot v)' = u'v + uv'$ folgt durch Integrieren:

> [!info] Formel der partiellen Integration
> $$\int u'(x) \cdot v(x)\,\mathrm{d}x = u(x) \cdot v(x) - \int u(x) \cdot v'(x)\,\mathrm{d}x$$

**Strategie (Wahl von $v$ und $u'$):** Wähle $v(x)$ so, dass es durch Ableiten **einfacher** wird (Polynome $x, x^2$ oder $\ln(x)$), und $u'(x)$ so, dass es sich leicht integrieren lässt ($e^x, \sin x, \cos x$).
*Klassiker:* $\int \ln(x)\,\mathrm{d}x = \int 1 \cdot \ln(x)\,\mathrm{d}x$ mit $u' = 1 \Rightarrow u = x$ und $v = \ln(x) \Rightarrow v' = \frac{1}{x}$.

---

## 4. Geometrische und physikalische Anwendungen

### 4.1 Orientierte Fläche vs. Absoluter Flächeninhalt
> [!warning] Häufigster Prüfungsfehler in der Integralrechnung!
> Das bestimmte Integral $\int_a^b f(x)\,\mathrm{d}x$ liefert die **orientierte (vorzeichenbehaftete) Flächenbilanz**: Flächen oberhalb der $x$-Achse zählen **positiv**, Flächen unterhalb **negativ**!
> Ist nach dem **geometrischen Flächeninhalt $A$** gefragt, müssen **zuerst alle Nullstellen** im Intervall $[a; b]$ bestimmt und die Teilintegrale einzeln in **Betragsstriche** gesetzt werden:
> $$A = \left|\int_a^{x_1} f(x)\,\mathrm{d}x\right| + \left|\int_{x_1}^{x_2} f(x)\,\mathrm{d}x\right| + \dots + \left|\int_{x_k}^{b} f(x)\,\mathrm{d}x\right|$$

### 4.2 Fläche zwischen zwei Funktionsgraphen $f$ und $g$
1. Bestimme alle **Schnittstellen** $f(x) = g(x)$ im betrachteten Intervall.
2. Integriere die Differenzfunktion $d(x) = f(x) - g(x)$ abschnittsweise zwischen je zwei benachbarten Schnittstellen und summiere die Beträge:
   $$A = \int_{x_1}^{x_2} \big|f(x) - g(x)\big|\,\mathrm{d}x$$
*(Ob die Graphen oberhalb oder unterhalb der $x$-Achse liegen, spielt bei der Differenz $f(x) - g(x)$ keine Rolle!)*

### 4.3 Volumen eines Rotationskörpers um die $x$-Achse
Rotiert der Graph von $f(x)$ über dem Intervall $[a; b]$ um die $x$-Achse, entsteht ein Rotationskörper aus unendlich vielen dünnen Kreisscheiben mit Radius $r = f(x)$ und Fläche $\pi r^2 = \pi [f(x)]^2$:

> [!info] Volumenformel (Rotation um die $x$-Achse)
> $$V_x = \pi \int_a^b \big(f(x)\big)^2\,\mathrm{d}x$$
> *Achtung bei Rotation der Fläche zwischen zwei Kurven $f(x) \ge g(x) \ge 0$:*
> $$V_x = \pi \int_a^b \Big(\big(f(x)\big)^2 - \big(g(x)\big)^2\Big)\,\mathrm{d}x \neq \pi \int_a^b \big(f(x) - g(x)\big)^2\,\mathrm{d}x$$
> (Zuerst quadrieren, dann subtrahieren – wie bei einem Hohlzylinder $\pi(R^2 - r^2)$!)

### 4.4 Uneigentliche Integrale
Ein Integral heisst **uneigentlich**, wenn mindestens eine Integrationsgrenze $\pm\infty$ ist oder der Integrand an einer Grenze eine Polstelle hat. Man ersetzt die problematische Grenze durch einen Parameter $t$ und bildet den Grenzwert:

$$\int_a^{\infty} f(x)\,\mathrm{d}x = \lim_{t \to \infty} \int_a^t f(x)\,\mathrm{d}x$$

Existiert der Grenzwert als endliche reelle Zahl, **konvergiert** das Integral; sonst **divergiert** es.
*Wichtiger Vergleich:* $\int_1^\infty \frac{1}{x^2}\,\mathrm{d}x = 1$ (konvergent), aber $\int_1^\infty \frac{1}{x}\,\mathrm{d}x = \lim_{t\to\infty} \ln(t) = \infty$ (divergent!).

### 4.5 Physikalische Anwendungen
Immer wenn eine Grösse als Produkt «Rate $\times$ Zeit» oder «Kraft $\times$ Weg» bei veränderlicher Rate/Kraft berechnet wird, ist das Integral das exakte Werkzeug:
- **Zurückgelegter Weg** aus Geschwindigkeit $v(t)$: $\Delta s = \int_{t_1}^{t_2} v(t)\,\mathrm{d}t$ (Einheit: $\text{m/s} \cdot \text{s} = \text{m}$).
- **Mechanische Arbeit** bei ortsabhängiger Kraft $F(s)$: $W = \int_{s_1}^{s_2} F(s)\,\mathrm{d}s$ (z. B. Federkraft $F(s) = D \cdot s \implies W = \int_0^x D s\,\mathrm{d}s = \frac{1}{2} D x^2$, Einheit: $\text{N} \cdot \text{m} = \text{J}$).

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Fläche zwischen zwei Graphen
> **Aufgabe:** Berechne den Inhalt der Fläche, die von den Graphen von $f(x) = -x^2 + 4$ und $g(x) = x + 2$ vollständig eingeschlossen wird.
>
> **Lösung:**
> 1. **Schnittstellen bestimmen:** $f(x) = g(x)$
>    $$-x^2 + 4 = x + 2 \iff x^2 + x - 2 = 0 \iff (x + 2)(x - 1) = 0 \implies x_1 = -2, \; x_2 = 1$$
> 2. **Differenzfunktion:** $d(x) = f(x) - g(x) = -x^2 - x + 2$.
> 3. **Integrieren:**
>    $$A = \left|\int_{-2}^{1} (-x^2 - x + 2)\,\mathrm{d}x\right| = \left|\left[-\frac{1}{3}x^3 - \frac{1}{2}x^2 + 2x\right]_{-2}^{1}\right|$$
>    - Obere Grenze ($x = 1$): $-\frac{1}{3} - \frac{1}{2} + 2 = \frac{7}{6}$
>    - Untere Grenze ($x = -2$): $-\frac{1}{3}(-8) - \frac{1}{2}(4) + 2(-2) = \frac{8}{3} - 2 - 4 = -\frac{10}{3} = -\frac{20}{6}$
>    - Differenz: $\frac{7}{6} - \left(-\frac{20}{6}\right) = \frac{27}{6} = \frac{9}{2} = 4.5\,\text{FE}$.

> [!example] Musterbeispiel 2: Partielle Integration
> **Aufgabe:** Berechne das bestimmte Integral $\int_0^1 x \cdot e^{2x}\,\mathrm{d}x$.
>
> **Lösung:**
> Wähle $v(x) = x \implies v'(x) = 1$ und $u'(x) = e^{2x} \implies u(x) = \frac{1}{2}e^{2x}$ (lineare Substitution).
> $$\int_0^1 x \cdot e^{2x}\,\mathrm{d}x = \left[\frac{1}{2}x e^{2x}\right]_0^1 - \int_0^1 \frac{1}{2}e^{2x} \cdot 1\,\mathrm{d}x$$
> $$= \left[\frac{1}{2}x e^{2x} - \frac{1}{4}e^{2x}\right]_0^1 = \left(\frac{1}{2}e^2 - \frac{1}{4}e^2\right) - \left(0 - \frac{1}{4}e^0\right) = \frac{1}{4}e^2 + \frac{1}{4} = \frac{e^2 + 1}{4} \approx 2.097$$

> [!example] Musterbeispiel 3: Rotationskörper (Herleitung des Kegelvolumens)
> **Aufgabe:** Die Gerade $f(x) = \frac{r}{h} \cdot x$ rotiert im Intervall $[0; h]$ um die $x$-Achse. Leite das Volumen des entstehenden Kegels her.
>
> **Lösung:**
> $$V_x = \pi \int_0^h \left(\frac{r}{h} x\right)^2\,\mathrm{d}x = \pi \frac{r^2}{h^2} \int_0^h x^2\,\mathrm{d}x = \pi \frac{r^2}{h^2} \left[\frac{1}{3}x^3\right]_0^h = \pi \frac{r^2}{h^2} \cdot \frac{1}{3}h^3 = \frac{1}{3}\pi r^2 h$$

---

## Übungsaufgaben

> [!question] Aufgabe 1 (Fläche mit Nullstellenwechsel)
> Berechne den gesamten Flächeninhalt zwischen dem Graphen von $f(x) = x^3 - 4x$ und der $x$-Achse im Intervall $[-2; 2]$.

> [!success]- Lösung anzeigen
> **Nullstellen:** $x(x^2 - 4) = 0 \implies x_1 = -2, \; x_2 = 0, \; x_3 = 2$.
> Da $f$ punktsymmetrisch zum Ursprung ist, gilt $\int_{-2}^2 f(x)\,\mathrm{d}x = 0$, aber der **Flächeninhalt** ist doppelt so gross wie der rechte Teil:
> $$A = 2 \cdot \left|\int_0^2 (x^3 - 4x)\,\mathrm{d}x\right| = 2 \cdot \left|\left[\frac{1}{4}x^4 - 2x^2\right]_0^2\right| = 2 \cdot |4 - 8 - 0| = 2 \cdot 4 = 8\,\text{FE}$$

> [!question] Aufgabe 2 (Substitution)
> Berechne das bestimmte Integral $\int_0^2 \frac{2x}{x^2 + 1}\,\mathrm{d}x$.

> [!success]- Lösung anzeigen
> Der Zähler $2x$ ist exakt die Ableitung des Nenners $g(x) = x^2 + 1$!
> Mit $\int \frac{g'(x)}{g(x)}\,\mathrm{d}x = \ln|g(x)| + C$ folgt:
> $$\int_0^2 \frac{2x}{x^2 + 1}\,\mathrm{d}x = \Big[\ln(x^2 + 1)\Big]_0^2 = \ln(5) - \ln(1) = \ln(5) \approx 1.609$$

> [!question] Aufgabe 3 (Uneigentliches Integral)
> Untersuche, ob das uneigentliche Integral $\int_0^{\infty} 3e^{-0.5x}\,\mathrm{d}x$ konvergiert, und berechne ggf. seinen Wert.

> [!success]- Lösung anzeigen
> $$\int_0^{\infty} 3e^{-0.5x}\,\mathrm{d}x = \lim_{t \to \infty} \int_0^t 3e^{-0.5x}\,\mathrm{d}x = \lim_{t \to \infty} \left[-6e^{-0.5x}\right]_0^t = \lim_{t \to \infty} \left(-6e^{-0.5t} - (-6e^0)\right)$$
> Da $\lim_{t \to \infty} e^{-0.5t} = 0$, folgt:
> $$\int_0^{\infty} 3e^{-0.5x}\,\mathrm{d}x = 0 + 6 = 6$$
> Das Integral konvergiert gegen den Wert $6$.

> [!question] Aufgabe 4 (Rotationskörper)
> Der Graph von $f(x) = \sqrt{x + 1}$ rotiert über dem Intervall $[0; 3]$ um die $x$-Achse. Berechne das Volumen des Rotationskörpers.

> [!success]- Lösung anzeigen
> $$V_x = \pi \int_0^3 \big(\sqrt{x + 1}\big)^2\,\mathrm{d}x = \pi \int_0^3 (x + 1)\,\mathrm{d}x = \pi \left[\frac{1}{2}x^2 + x\right]_0^3 = \pi \left(\frac{9}{2} + 3 - 0\right) = \frac{15}{2}\pi \approx 23.56\,\text{VE}$$

---

## Active Recall (Selbsttest)

#flashcards

**Was besagt der Hauptsatz der Differential- und Integralrechnung (HDI)?** :: Für eine stetige Funktion $f$ auf $[a; b]$ mit Stammfunktion $F$ ($F' = f$) gilt $\int_a^b f(x)\,\mathrm{d}x = F(b) - F(a)$. Er verknüpft das Flächenproblem (Integral) mit der Umkehrung der Ableitung.
**Warum kann $\int_a^b f(x)\,\mathrm{d}x = 0$ sein, obwohl $f$ nicht überall $0$ ist?** :: Weil das bestimmte Integral die orientierte Flächenbilanz misst; gleich grosse Flächen ober- und unterhalb der $x$-Achse heben sich gegenseitig auf (z. B. bei punktsymmetrischen Funktionen auf $[-a; a]$).
**Wie lautet die Stammfunktion von $\frac{1}{x}$ und von $\frac{g'(x)}{g(x)}$?** :: $\ln|x| + C$ bzw. $\ln|g(x)| + C$.
**Wie lautet die Volumenformel für einen Rotationskörper um die $x$-Achse?** :: $V_x = \pi \int_a^b (f(x))^2\,\mathrm{d}x$.
**Wann konvergiert ein uneigentliches Integral $\int_a^\infty f(x)\,\mathrm{d}x$?** :: Genau dann, wenn der Grenzwert $\lim_{t \to \infty} \int_a^t f(x)\,\mathrm{d}x$ als endliche reelle Zahl existiert.
**Wie integriert man $\int \ln(x)\,\mathrm{d}x$?** :: Mit partieller Integration als $\int 1 \cdot \ln(x)\,\mathrm{d}x$ ($u'=1, v=\ln x$), was $x\ln(x) - x + C$ ergibt.

---

## Vernetzungen

- **Innerhalb der Mathematik:**
  - Vorheriges Kapitel: [[03_Differentialrechnung_und_Kurvendiskussion]] (Ableitungsregeln als Basis jeder Integration).
  - Weiterführend: [[06_Trigonometrie_und_Geometrie]] (Stereometrie-Volumenformeln für Kegel, Kugel, Paraboloid via Rotationsintegrale), [[07_Stochastik_Kombinatorik_und_Wahrscheinlichkeit]] (Wahrscheinlichkeit bei stetigen Verteilungen als Integral über die Dichtefunktion).
- **Interdisziplinär:**
  - Physik: [[01_Kinematik_und_Dynamik_Mechanik]] ($s = \int v(t)\,\mathrm{d}t$), [[02_Arbeit_Energie_Impuls_und_Drehbewegung]] (Arbeit $W = \int F(s)\,\mathrm{d}s$ und Kraftstoss $\Delta p = \int F(t)\,\mathrm{d}t$).
  - Überblick: [[00_MOC_Mathematik]] | [[04_Vernetzung_Interdisziplinaer]]
