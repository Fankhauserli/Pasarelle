---
title: "02 Funktionen und Funktionsklassen"
subject: "Mathematik"
chapter: 2
tags:
  - passerelle2027
  - mathematik
  - funktionen
  - analysis
bm_gap: "mittel"
status: "offen"
estimated_hours: 12
---

# 02 Funktionen und Funktionsklassen

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP08_Mathematik_Analysis_Differential_und_Integral|EP08: Analysis – Ableiten & Integrieren]]
> ![[EP08_Mathematik_Analysis_Differential_und_Integral.mp3]]

> [!abstract] 🖼️ Die 6 wichtigsten Funktionsklassen der Passerelle
> ![[Grafik_Mathe_Funktionsklassen.png]]

⬅️ [[01_Algebra_Gleichungen_und_Grundlagen|01 Algebra & Gleichungen]] | 🏠 [[00_HOME_Passerelle_2027|Dashboard]] | 📐 [[00_MOC_Mathematik|MOC Mathematik]] | ➡️ [[03_Differentialrechnung_und_Kurvendiskussion|03 Differentialrechnung]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Bekannt aus der TALS:** Lineare, quadratische, einfache Potenz-, Exponential-, Logarithmus- und Sinus-/Kosinusfunktionen sind bekannt.
> **Neu / vertieft an der Passerelle:** Strenge formale Analyse von **Symmetrie** (Achsen-/Punktsymmetrie), **Umkehrfunktionen** (Injektivität, Vertauschen von $D$ und $W$), **Transformationen** allgemeiner Graphen, **Polynomfunktionen $n$-ten Grades** (Vielfachheit von Nullstellen, Globalverhalten) sowie **gebrochenrationale Funktionen** inkl. **Polstellen** (mit/ohne Vorzeichenwechsel), **hebbarer Definitionslücken** und **waagrechter/schiefer Asymptoten** mittels Polynomdivision.

---

## Lernziele (SMK-Richtlinien)

- [ ] Ich kann den Funktionsbegriff präzise definieren sowie Definitionsbereich $D_f$ und Wertebereich $W_f$ bestimmen.
- [ ] Ich kann Funktionen rechnerisch auf Achsensymmetrie zur $y$-Achse und Punktsymmetrie zum Ursprung prüfen.
- [ ] Ich kann die Umkehrfunktion $f^{-1}(x)$ bestimmen, ihre Existenzbedingung (Monotonie/Injektivität) nennen und ihren Graphen spiegeln.
- [ ] Ich kann Graphen durch Verschieben, Strecken/Stauchen und Spiegeln transformieren und aus einem Graphen die Funktionsgleichung ablesen.
- [ ] Ich kenne alle wichtigen Funktionsklassen (linear, quadratisch, Potenz-, Polynom-, gebrochenrational, Exponential-, Logarithmus- und trigonometrische Funktionen) inkl. ihrer charakteristischen Eigenschaften.
- [ ] Ich kann bei gebrochenrationalen Funktionen Polstellen, hebbare Lücken sowie waagrechte und schiefe Asymptoten bestimmen.

---

## 1. Grundbegriffe der Funktionslehre

> [!info] Definition: Funktion (Abbildung)
> Eine **Funktion** $f: D_f \to \mathbb{R}$ ist eine eindeutige Zuordnung, die jedem Element $x$ aus dem **Definitionsbereich** $D_f$ **genau ein** Element $y = f(x)$ aus dem **Wertebereich** $W_f \subseteq \mathbb{R}$ zuordnet.
> *Geometrischer Test (Vertikalen-Test):* Jede Parallele zur $y$-Achse schneidet den Graphen $G_f$ höchstens einmal.

### 1.1 Definitionsbereich $D_f$ bestimmen
Falls $D_f$ nicht explizit vorgegeben ist, sucht man den **maximalen Definitionsbereich** in $\mathbb{R}$. Verboten sind:
1. **Division durch Null:** Nenner $= 0$ ausschliessen.
2. **Gerade Wurzeln aus negativen Zahlen:** Radikand $\ge 0$ fordern.
3. **Logarithmen aus $\le 0$:** Argument $> 0$ fordern.

### 1.2 Symmetrie
- **Achsensymmetrie zur $y$-Achse (gerade Funktion):** $f(-x) = f(x)$ für alle $x \in D_f$.
  *Bei Polynomen:* Nur **gerade** Exponenten von $x$ (inkl. $x^0 = 1$).
- **Punktsymmetrie zum Ursprung $(0|0)$ (ungerade Funktion):** $f(-x) = -f(x)$ für alle $x \in D_f$.
  *Bei Polynomen:* Nur **ungerade** Exponenten von $x$.

### 1.3 Umkehrfunktion $f^{-1}$
Eine Funktion $f$ ist genau dann **umkehrbar** (injektiv), wenn jedem $y \in W_f$ genau ein $x \in D_f$ entspricht (*Horizontalen-Test*: jede Parallele zur $x$-Achse schneidet den Graphen höchstens einmal). Insbesondere ist jede **streng monotone** Funktion umkehrbar.

**Bestimmung von $f^{-1}$:**
1. Gleichung $y = f(x)$ nach $x$ auflösen.
2. Variablen $x$ und $y$ vertauschen $\implies y = f^{-1}(x)$.
3. Definitions- und Wertebereich tauschen die Rollen: $D_{f^{-1}} = W_f$ und $W_{f^{-1}} = D_f$.
4. **Geometrisch:** Der Graph von $f^{-1}$ entsteht durch Spiegelung von $G_f$ an der ersten Winkelhalbierenden $y = x$.

### 1.4 Transformationen von Funktionsgraphen
Ausgehend von einer Grundfunktion $f(x)$ erzeugt die allgemeine Transformation:

$$g(x) = a \cdot f\big(b(x - c)\big) + d$$

| Parameter | Wirkung auf den Graphen | Spezialfall |
|---|---|---|
| $a$ | Streckung ($|a|>1$) / Stauchung ($0<|a|<1$) in **$y$-Richtung** | $a < 0$: Spiegelung an der $x$-Achse |
| $b$ | Stauchung ($|b|>1$) / Streckung ($0<|b|<1$) in **$x$-Richtung** (Faktor $\frac{1}{|b|}$) | $b < 0$: Spiegelung an der $y$-Achse |
| $c$ | Verschiebung in **$x$-Richtung** um $c$ (nach rechts für $c > 0$, links für $c < 0$) | Achtung auf das Minuszeichen in $(x - c)$! |
| $d$ | Verschiebung in **$y$-Richtung** um $d$ (nach oben für $d > 0$, unten für $d < 0$) | — |

---

## 2. Übersicht der wichtigsten Funktionsklassen

```mermaid
flowchart TD
    F["Reelle Funktionen"] --> A["Algebraische Funktionen"]
    F --> T["Transzendente Funktionen"]
    A --> R["Rationale Funktionen"]
    A --> W["Wurzelfunktionen"]
    R --> G["Ganzrationale / Polynome"]
    R --> B["Gebrochenrationale Funktionen"]
    G --> L["Linear Grad 1 & Quadratisch Grad 2"]
    T --> E["Exponential- & Logarithmusfunktionen"]
    T --> Tr["Trigonometrische Funktionen"]
```

### 2.1 Lineare und Quadratische Funktionen
- **Linear:** $f(x) = mx + q$ mit Steigung $m = \frac{\Delta y}{\Delta x}$ und $y$-Achsenabschnitt $q$. Zwei Geraden sind orthogonal (senkrecht), wenn $m_1 \cdot m_2 = -1$.
- **Quadratisch:**
  - *Normalform:* $f(x) = ax^2 + bx + c$ ($a > 0$: nach oben geöffnet; $a < 0$: nach unten geöffnet).
  - *Scheitelpunktform:* $f(x) = a(x - x_S)^2 + y_S$ mit Scheitelpunkt $S(x_S \mid y_S)$, wobei $x_S = -\frac{b}{2a}$ und $y_S = f(x_S)$.
  - *Faktorisierte Form:* $f(x) = a(x - x_1)(x - x_2)$ mit Nullstellen $x_1, x_2$.

### 2.2 Polynomfunktionen (Ganzrationale Funktionen)
$$f(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0 \quad (a_n \neq 0, \, n \in \mathbb{N}_0)$$

- **Globalverhalten (für $x \to \pm\infty$):** Wird ausschliesslich vom **Leitterm** $a_n x^n$ bestimmt!
  - $n$ gerade, $a_n > 0$: $\lim_{x\to\pm\infty} f(x) = +\infty$ (kommt von oben, geht nach oben).
  - $n$ ungerade, $a_n > 0$: $\lim_{x\to-\infty} f(x) = -\infty$, $\lim_{x\to+\infty} f(x) = +\infty$ (kommt von unten, geht nach oben).
- **Nullstellen und ihre Vielfachheit:** Lässt sich $f(x) = (x - x_0)^k \cdot g(x)$ mit $g(x_0) \neq 0$ schreiben, so ist $x_0$ eine **$k$-fache Nullstelle**:
  - $k = 1$ (einfach): Graph **schneidet** die $x$-Achse.
  - $k = 2$ (doppelt): Graph **berührt** die $x$-Achse (Extrempunkt auf der $x$-Achse, kein Vorzeichenwechsel).
  - $k = 3$ (dreifach): Graph durchquert die $x$-Achse mit waagrechter Tangente (**Sattelpunkt**).

### 2.3 Gebrochenrationale Funktionen
Eine gebrochenrationale Funktion ist der Quotient zweier Polynome:

$$f(x) = \frac{Z(x)}{N(x)}$$

mit Zählergrad $z = \deg(Z)$ und Nennergrad $n = \deg(N)$.

> [!info] Analyse gebrochenrationaler Funktionen
> 1. **Definitionslücken ($N(x_0) = 0$):**
>    - **Polstelle (senkrechte Asymptote $x = x_0$):** $N(x_0) = 0$ und $Z(x_0) \neq 0$ (nach vollständigem Kürzen). Bei ungerader Vielfachheit von $x_0$ im Nenner tritt ein **Vorzeichenwechsel** ($+\infty \leftrightarrow -\infty$) auf, bei gerader Vielfachheit **kein Vorzeichenwechsel**.
>    - **Hebbare Definitionslücke:** Sowohl $N(x_0) = 0$ als auch $Z(x_0) = 0$ (gemeinsamer Faktor $(x - x_0)$ lässt sich kürzen). Der Graph hat dort ein «Loch» bei $(x_0 \mid f_{\text{gekürzt}}(x_0))$.
> 2. **Verhalten für $x \to \pm\infty$ (Asymptoten):**
>    - **$z < n$:** Die $x$-Achse ($y = 0$) ist **waagrechte Asymptote**.
>    - **$z = n$:** Die Gerade $y = \frac{a_z}{b_n}$ (Quotient der Leitkoeffizienten) ist **waagrechte Asymptote**.
>    - **$z = n + 1$:** Es existiert eine **schiefe Asymptote** $y = mx + q$. Man erhält sie durch **Polynomdivision** $Z(x) : N(x) = (mx + q) + \frac{R(x)}{N(x)}$, da $\frac{R(x)}{N(x)} \to 0$ für $x \to \pm\infty$.
>    - **$z > n + 1$:** Näherungskurve ist ein Polynom vom Grad $z - n$ (ebenfalls via Polynomdivision).

### 2.4 Exponential- und Logarithmusfunktionen

| Eigenschaft | Natürliche Exponentialfunktion $f(x) = e^x$ | Natürlicher Logarithmus $g(x) = \ln(x)$ |
|---|---|---|
| **Definitionsbereich** | $D = \mathbb{R}$ | $D = ]0; \infty[$ |
| **Wertebereich** | $W = ]0; \infty[$ | $W = \mathbb{R}$ |
| **Achsenschnittpunkte** | $y$-Achse: $(0|1)$; keine Nullstelle | $x$-Achse: $(1|0)$; kein $y$-Achsenschnitt |
| **Asymptote** | Waagrechte Asymptote $y = 0$ für $x \to -\infty$ | Senkrechte Asymptote $x = 0$ für $x \to 0^+$ |
| **Monotonie** | Streng monoton wachsend | Streng monoton wachsend |
| **Zusammenhang** | $f$ und $g$ sind **Umkehrfunktionen** voneinander ($e^{\ln x} = x$, $\ln(e^x) = x$). | Spiegelung an $y = x$. |

*Allgemeine Exponentialfunktion:* $f(x) = c \cdot a^x = c \cdot e^{k \cdot x}$ mit $k = \ln(a)$. Für $a > 1$ ($k > 0$) liegt Wachstum vor, für $0 < a < 1$ ($k < 0$) Zerfall.

### 2.5 Trigonometrische Funktionen (im Bogenmass!)
In der Analysis arbeitet man **immer im Bogenmass** ($2\pi \widehat{=} 360^\circ$). Die allgemeine Sinusfunktion lautet:

$$f(x) = a \cdot \sin\big(b(x - c)\big) + d$$

- **Amplitude:** $|a|$ (maximaler Ausschlag um die Mittellage $y = d$).
- **Periode:** $T = \frac{2\pi}{|b|}$ (Abstand bis zur Wiederholung).
- **Phasenverschiebung:** $c$ (Verschiebung nach rechts für $c > 0$).
- **Mittellage / Ruhelage:** $y = d$.
- **Kosinus als verschobener Sinus:** $\cos(x) = \sin\!\left(x + \frac{\pi}{2}\right)$.
- **Tangens:** $\tan(x) = \frac{\sin(x)}{\cos(x)}$ mit Periode $\pi$ und senkrechten Asymptoten bei $x = \frac{\pi}{2} + k\pi$ ($k \in \mathbb{Z}$).

> [!warning] Häufige Prüfungsfehler bei Funktionen
> - **Falsches Ablesen von $c$ bei $a\sin(bx + \varphi)$:** Immer zuerst $b$ ausklammern! Beispiel: $\sin(2x - \pi) = \sin\!\big(2(x - \frac{\pi}{2})\big)$. Die Verschiebung nach rechts beträgt $\frac{\pi}{2}$, **nicht** $\pi$!
> - **Umkehrfunktion von $f(x) = x^2$:** Auf ganz $\mathbb{R}$ ist $x^2$ **nicht umkehrbar**! Erst nach Einschränkung auf z. B. $D_f = [0; \infty[$ existiert $f^{-1}(x) = \sqrt{x}$.
> - **Verwechslung von Polstelle und hebbarer Lücke:** Vor dem Bestimmen der Polstellen **immer** Zähler und Nenner faktorisieren und prüfen, ob sich ein Faktor kürzt!

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Vollständige Analyse einer gebrochenrationalen Funktion
> **Aufgabe:** Bestimme für $f(x) = \frac{x^2 - 4}{x - 1}$ den Definitionsbereich, die Nullstellen, alle Definitionslücken sowie die Asymptoten.
>
> **Lösung:**
> 1. **Definitionsbereich:** $x - 1 = 0 \implies x = 1$. Also $D_f = \mathbb{R} \setminus \{1\}$.
> 2. **Faktorisieren:** $f(x) = \frac{(x-2)(x+2)}{x-1}$. Kein gemeinsamer Faktor $\implies$ **keine hebbare Lücke**, sondern eine **Polstelle** bei $x = 1$ (einfache Nennernullstelle $\implies$ mit Vorzeichenwechsel: $\lim_{x\to 1^-} f(x) = +\infty$, $\lim_{x\to 1^+} f(x) = -\infty$).
> 3. **Nullstellen:** $Z(x) = 0 \implies x_1 = -2, \; x_2 = 2$ (beide in $D_f$).
> 4. **Asymptote für $x \to \pm\infty$:** Zählergrad $z = 2$, Nennergrad $n = 1 \implies z = n + 1 \implies$ **schiefe Asymptote**.
>    Polynomdivision $(x^2 + 0x - 4) : (x - 1)$:
>    - $x^2 : x = x \implies$ Rest $x - 4$.
>    - $x : x = 1 \implies$ Rest $-3$.
>    - Also $f(x) = x + 1 - \frac{3}{x - 1}$.
>    Da $\frac{3}{x-1} \to 0$ für $x \to \pm\infty$, lautet die **schiefe Asymptote** $a(x) = x + 1$.

> [!example] Musterbeispiel 2: Umkehrfunktion bestimmen
> **Aufgabe:** Bestimme die Umkehrfunktion $f^{-1}(x)$ von $f(x) = 2 + \ln(3x - 6)$ sowie $D_{f^{-1}}$ und $W_{f^{-1}}$.
>
> **Lösung:**
> 1. **Definitions- und Wertebereich von $f$:**
>    $3x - 6 > 0 \iff x > 2 \implies D_f = ]2; \infty[$. Da $\ln$ ganz $\mathbb{R}$ abdeckt, gilt $W_f = \mathbb{R}$.
>    Da $f$ streng monoton steigend ist, ist $f$ umkehrbar.
> 2. **Nach $x$ auflösen:**
>    $$y = 2 + \ln(3x - 6) \iff y - 2 = \ln(3x - 6) \iff e^{y - 2} = 3x - 6 \iff x = \frac{1}{3} e^{y - 2} + 2$$
> 3. **Variablen tauschen:**
>    $$f^{-1}(x) = \frac{1}{3} e^{x - 2} + 2$$
> 4. **Bereiche tauschen:** $D_{f^{-1}} = W_f = \mathbb{R}$ und $W_{f^{-1}} = D_f = ]2; \infty[$.

> [!example] Musterbeispiel 3: Symmetrieprüfung
> **Aufgabe:** Untersuche $f(x) = \frac{x^3 - 2x}{x^2 + 1}$ rechnerisch auf Symmetrie.
>
> **Lösung:**
> 1. $D_f = \mathbb{R}$ ist symmetrisch zum Ursprung.
> 2. $f(-x)$ berechnen:
>    $$f(-x) = \frac{(-x)^3 - 2(-x)}{(-x)^2 + 1} = \frac{-x^3 + 2x}{x^2 + 1} = -\frac{x^3 - 2x}{x^2 + 1} = -f(x)$$
> 3. **Schlussfolgerung:** Da $f(-x) = -f(x)$ für alle $x \in \mathbb{R}$ gilt, ist der Graph von $f$ **punktsymmetrisch zum Ursprung $(0|0)$**.

---

## Übungsaufgaben

> [!question] Aufgabe 1 (Hebbare Lücke vs. Polstelle)
> Untersuche $f(x) = \frac{x^2 - x - 6}{x^2 - 9}$ auf Definitionsbereich, hebbare Lücken, Polstellen, Nullstellen und waagrechte Asymptote.

> [!success]- Lösung anzeigen
> Zähler und Nenner faktorisieren:
> $$f(x) = \frac{(x - 3)(x + 2)}{(x - 3)(x + 3)}$$
> - **Definitionsbereich:** $D_f = \mathbb{R} \setminus \{-3; 3\}$.
> - **Hebbare Lücke:** Der Faktor $(x - 3)$ kürzt sich heraus $\implies$ hebbare Lücke bei $x = 3$. Der gekürzte Term lautet $\tilde{f}(x) = \frac{x + 2}{x + 3}$, also liegt das Loch bei $\left(3 \;\big|\; \frac{5}{6}\right)$.
> - **Polstelle:** Bei $x = -3$ (senkrechte Asymptote $x = -3$ mit Vorzeichenwechsel).
> - **Nullstelle:** Nur $x = -2$ ($x = 3$ ist nicht in $D_f$!).
> - **Waagrechte Asymptote:** $z = n = 2$, Quotient der Leitkoeffizienten ist $\frac{1}{1} = 1 \implies y = 1$.

> [!question] Aufgabe 2 (Trigonometrische Funktion modellieren)
> Eine periodische Schwingung hat ein Maximum von $y_{\max} = 7$ bei $x = \frac{\pi}{4}$ und das darauffolgende Minimum von $y_{\min} = 1$ bei $x = \frac{3\pi}{4}$. Bestimme eine Funktionsgleichung der Form $f(x) = a \cdot \sin\big(b(x - c)\big) + d$.

> [!success]- Lösung anzeigen
> - **Mittellage $d$:** $d = \frac{y_{\max} + y_{\min}}{2} = \frac{7 + 1}{2} = 4$.
> - **Amplitude $a$:** $a = \frac{y_{\max} - y_{\min}}{2} = \frac{7 - 1}{2} = 3$.
> - **Periode $T$ und $b$:** Vom Maximum zum nächsten Minimum vergeht eine halbe Periode: $\frac{T}{2} = \frac{3\pi}{4} - \frac{\pi}{4} = \frac{\pi}{2} \implies T = \pi$.
>   Damit ist $b = \frac{2\pi}{T} = \frac{2\pi}{\pi} = 2$.
> - **Phasenverschiebung $c$:** Ein normaler Sinus startet bei $x = c$ auf der Mittellage steigend und erreicht nach $\frac{T}{4} = \frac{\pi}{4}$ das Maximum. Da das Maximum bei $x = \frac{\pi}{4}$ liegt, muss $c = \frac{\pi}{4} - \frac{\pi}{4} = 0$ sein!
> - **Funktionsgleichung:** $f(x) = 3 \sin(2x) + 4$.
>   *(Probe: $f(\frac{\pi}{4}) = 3\sin(\frac{\pi}{2}) + 4 = 7$; $f(\frac{3\pi}{4}) = 3\sin(\frac{3\pi}{2}) + 4 = 1$. Stimmt!)*

> [!question] Aufgabe 3 (Umkehrfunktion einer Wurzelfunktion)
> Gegeben ist $f(x) = \sqrt{2x - 4} + 1$. Bestimme $D_f$, $W_f$ sowie die Umkehrfunktion $f^{-1}(x)$ inkl. $D_{f^{-1}}$ und $W_{f^{-1}}$.

> [!success]- Lösung anzeigen
> - $D_f$: $2x - 4 \ge 0 \iff x \ge 2 \implies D_f = [2; \infty[$.
> - $W_f$: Da $\sqrt{2x-4} \ge 0$, gilt $W_f = [1; \infty[$.
> - Nach $x$ auflösen:
>   $$y - 1 = \sqrt{2x - 4} \implies (y - 1)^2 = 2x - 4 \implies x = \frac{1}{2}(y - 1)^2 + 2$$
> - Variablen tauschen:
>   $$f^{-1}(x) = \frac{1}{2}(x - 1)^2 + 2 \quad \text{mit } D_{f^{-1}} = [1; \infty[, \; W_{f^{-1}} = [2; \infty[$$
>   *(Hinweis: Ohne die Einschränkung $D_{f^{-1}} = [1; \infty[$ wäre die Parabel nicht der gespiegelte Ast von $f$!)*

> [!question] Aufgabe 4 (Transformationen)
> Der Graph von $f(x) = x^2$ wird zuerst um $3$ Einheiten nach links verschoben, dann mit dem Faktor $2$ in $y$-Richtung gestreckt, anschliessend an der $x$-Achse gespiegelt und schliesslich um $5$ Einheiten nach oben verschoben. Wie lautet die Funktionsgleichung von $g(x)$?

> [!success]- Lösung anzeigen
> Schrittweise:
> 1. $3$ nach links: $f_1(x) = (x + 3)^2$
> 2. Streckung um $2$ in $y$-Richtung: $f_2(x) = 2(x + 3)^2$
> 3. Spiegelung an $x$-Achse: $f_3(x) = -2(x + 3)^2$
> 4. $5$ nach oben: $g(x) = -2(x + 3)^2 + 5$ (ausmultipliziert: $g(x) = -2x^2 - 12x - 13$).

---

## Active Recall (Selbsttest)

#flashcards

**Wann hat eine gebrochenrationale Funktion eine schiefe Asymptote und wie findet man sie?** :: Wenn der Zählergrad genau um $1$ grösser ist als der Nennergrad ($z = n + 1$). Man findet sie durch Polynomdivision $Z(x) : N(x)$; der ganzrationale Anteil $mx + q$ ist die schiefe Asymptote.
**Wie prüft man rechnerisch auf Punktsymmetrie zum Ursprung?** :: Man prüft, ob $D_f$ symmetrisch zu $0$ ist und ob $f(-x) = -f(x)$ für alle $x \in D_f$ gilt.
**Wie verhalten sich Definitions- und Wertebereich bei der Bildung der Umkehrfunktion?** :: Sie vertauschen sich: $D_{f^{-1}} = W_f$ und $W_{f^{-1}} = D_f$.
**Was passiert mit dem Graphen einer Polynomfunktion an einer doppelten Nullstelle?** :: Der Graph berührt die $x$-Achse ohne sie zu durchqueren (kein Vorzeichenwechsel; die Nullstelle ist zugleich ein lokaler Extrempunkt).
**Wie berechnet man die Periode $T$ von $f(x) = a \cdot \cos(b(x - c)) + d$?** :: $T = \frac{2\pi}{|b|}$.
**Was ist der Unterschied zwischen einer Polstelle und einer hebbaren Definitionslücke?** :: Bei einer Polstelle ist $N(x_0) = 0$ und $Z(x_0) \neq 0$ (nach Kürzen) – die Funktionswerte gehen gegen $\pm\infty$. Bei einer hebbaren Lücke lässt sich der Faktor $(x - x_0)$ aus Zähler und Nenner vollständig kürzen; der Graph hat nur ein punktförmiges Loch.

---

## Vernetzungen

- **Innerhalb der Mathematik:**
  - Vorheriges Kapitel: [[01_Algebra_Gleichungen_und_Grundlagen]] (Polynomdivision, Logarithmen, Gleichungen).
  - Nächstes Kapitel: [[03_Differentialrechnung_und_Kurvendiskussion]] (Kurvendiskussion aller hier eingeführten Funktionsklassen).
  - Weiterführend: [[06_Trigonometrie_und_Geometrie]] (Einheitskreis und Bogenmass als Grundlage der trig. Funktionen), [[08_Folgen_Reihen_und_Wachstum]] (Exponentialfunktionen als kontinuierliches Wachstum).
- **Interdisziplinär:**
  - Physik: [[06_Schwingungen_Wellen_und_Akustik]] (harmonische Schwingung $y(t) = A\sin(\omega t + \varphi_0)$), [[08_Atom_Kernphysik_und_Radioaktivitaet]] (Zerfallsgesetz $N(t) = N_0 e^{-\lambda t}$).
  - Geografie: [[04_Bevoelkerungsgeografie_und_Demografie]] (exponentielle & logistische Bevölkerungskurven).
  - Überblick: [[00_MOC_Mathematik]] | [[04_Vernetzung_Interdisziplinaer]]
