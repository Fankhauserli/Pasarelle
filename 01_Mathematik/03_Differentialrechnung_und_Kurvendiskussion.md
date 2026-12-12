---
title: "03 Differentialrechnung und Kurvendiskussion"
subject: "Mathematik"
chapter: 3
tags:
  - passerelle2027
  - mathematik
  - analysis
  - differentialrechnung
  - kurvendiskussion
bm_gap: "sehr hoch"
status: "offen"
estimated_hours: 20
---

# 03 Differentialrechnung und Kurvendiskussion

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP08_Mathematik_Analysis_Differential_und_Integral|EP08: Analysis – Ableiten & Integrieren]]
> ![[EP08_Mathematik_Analysis_Differential_und_Integral.mp3]]

> [!abstract] 🖼️ Visuelle Übersicht: Zusammenhang f(x), f'(x), f''(x) & Integral
> ![[Grafik_Mathe_Kurvendiskussion_Integral.jpg]]

⬅️ [[02_Funktionen_und_Funktionsklassen|02 Funktionen & Funktionsklassen]] | 🏠 [[00_HOME_Passerelle_2027|Dashboard]] | 📐 [[00_MOC_Mathematik|MOC Mathematik]] | ➡️ [[04_Integralrechnung_und_Flaechen|04 Integralrechnung]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Bekannt aus der TALS:** An der GIBB TALS wird die Differentialrechnung höchstens ansatzweise oder gar nicht behandelt (im Rahmenlehrplan BM Technik ist Analysis kein Pflichtstoff).
> **Neu an der Passerelle (SEHR HOHER GAP):** Dieses Kapitel ist das **Herzstück der Passerelle-Mathematik**! Du erlernst die gesamte gymnasiale Differentialrechnung von Grund auf: Grenzwert & Stetigkeit, Differenzen- und Differentialquotient, alle Ableitungsregeln (inkl. Produkt-, Quotienten- und Kettenregel), Ableitungen von $e^x, \ln(x), \sin(x), \cos(x)$, die komplette Kurvendiskussion, Tangenten/Normalen, Extremwertaufgaben (Optimierung), Steckbriefaufgaben und die Regel von l'Hôpital.

---

## Lernziele (SMK-Richtlinien)

- [ ] Ich verstehe den Grenzwertbegriff, Stetigkeit und die Herleitung der Ableitung als Grenzwert des Differenzenquotienten (h-Methode).
- [ ] Ich beherrsche alle Ableitungsregeln (Potenz-, Faktor-, Summen-, Produkt-, Quotienten- und Kettenregel) sicher und fehlerfrei.
- [ ] Ich kenne die Ableitungen der Grundfunktionen $x^n, e^x, a^x, \ln(x), \sin(x), \cos(x), \tan(x)$.
- [ ] Ich kann eine vollständige Kurvendiskussion (Definitionsbereich, Symmetrie, Asymptoten, Achsenschnittpunkte, Monotonie, Extrempunkte, Krümmung, Wendepunkte, Sattelpunkte) durchführen und den Graphen skizzieren.
- [ ] Ich kann Tangenten- und Normalengleichungen (auch von einem externen Punkt aus) bestimmen.
- [ ] Ich kann Extremwertaufgaben (Optimierungsprobleme) und Steckbriefaufgaben (Funktionsrekonstruktion) systematisch lösen.
- [ ] Ich kann unbestimmte Ausdrücke ($\frac{0}{0}, \frac{\infty}{\infty}$) mit der Regel von l'Hôpital auswerten.

---

## 1. Grenzwert, Stetigkeit und Ableitungsbegriff

### 1.1 Grenzwert und Stetigkeit
Der Ausdruck $\lim_{x \to x_0} f(x) = L$ bedeutet, dass sich die Funktionswerte $f(x)$ beliebig nahe an $L$ annähern, wenn $x$ (von links $x \to x_0^-$ und von rechts $x \to x_0^+$) gegen $x_0$ strebt.

> [!info] Definition: Stetigkeit
> Eine Funktion $f$ ist an einer Stelle $x_0 \in D_f$ **stetig**, wenn der linksseitige und rechtsseitige Grenzwert existieren und mit dem Funktionswert übereinstimmen:
> $$\lim_{x \to x_0^-} f(x) = \lim_{x \to x_0^+} f(x) = f(x_0)$$
> *Anschaulich:* Der Graph lässt sich bei $x_0$ ohne Absetzen des Stifts zeichnen (keine Sprungstelle, keine Polstelle, kein Loch).

### 1.2 Vom Differenzenquotienten zum Differentialquotienten
Wie misst man die **momentane Änderungsrate** (Steigung der Tangente) einer gekrümmten Kurve $f(x)$ an einer Stelle $x_0$?
Man legt zunächst eine **Sekante** durch die Punkte $P(x_0 \mid f(x_0))$ und $Q(x_0 + h \mid f(x_0 + h))$:

$$\text{Sekantensteigung (Differenzenquotient)} = \frac{\Delta y}{\Delta x} = \frac{f(x_0 + h) - f(x_0)}{h}$$

Lässt man nun den Abstand $h$ gegen $0$ schrumpfen, wandert $Q$ auf $P$ zu, und die Sekante geht in die **Tangente** über:

> [!info] Definition: Ableitung (Differentialquotient)
> Eine Funktion $f$ heisst an der Stelle $x_0$ **differenzierbar**, wenn der folgende Grenzwert existiert:
> $$f'(x_0) = \frac{\mathrm{d}f}{\mathrm{d}x}\Big|_{x_0} = \lim_{h \to 0} \frac{f(x_0 + h) - f(x_0)}{h}$$
> **Geometrische Bedeutung:** $f'(x_0)$ ist die **Steigung der Tangente** an den Graphen von $f$ im Punkt $(x_0 \mid f(x_0))$.
> **Physikalische Bedeutung:** Ist $s(t)$ der Weg, so ist $s'(t) = v(t)$ die Momentangeschwindigkeit und $s''(t) = v'(t) = a(t)$ die Momentanbeschleunigung.

*Wichtiger Satz:* Jede differenzierbare Funktion ist stetig, aber nicht jede stetige Funktion ist differenzierbar (Gegenbeispiel: $f(x) = |x|$ hat bei $x = 0$ einen «Knick» – stetig, aber nicht differenzierbar!).

---

## 2. Grundableitungen und Ableitungsregeln

### 2.1 Tabelle der Grundableitungen

| Funktion $f(x)$ | Ableitung $f'(x)$ | Bemerkung |
|---|---|---|
| $c$ (Konstante) | $0$ | Waagrechte Gerade hat Steigung $0$ |
| $x^n$ ($n \in \mathbb{R}$) | $n \cdot x^{n-1}$ | Gilt auch für negative & gebrochene Exponenten! |
| $\sqrt{x} = x^{\frac{1}{2}}$ | $\frac{1}{2\sqrt{x}}$ | Spezialfall der Potenzregel |
| $\frac{1}{x} = x^{-1}$ | $-\frac{1}{x^2}$ | Spezialfall der Potenzregel |
| $e^x$ | $e^x$ | **Einzige Funktion**, die sich selbst reproduziert |
| $a^x$ ($a > 0$) | $a^x \cdot \ln(a)$ | Herleitung über $a^x = e^{x \ln a}$ |
| $\ln(x)$ | $\frac{1}{x}$ | Für $x > 0$ (für $\ln|x|$ gilt ebenfalls $\frac{1}{x}$) |
| $\sin(x)$ | $\cos(x)$ | **Nur im Bogenmass!** |
| $\cos(x)$ | $-\sin(x)$ | Achtung auf das Minuszeichen! |
| $\tan(x)$ | $\frac{1}{\cos^2(x)} = 1 + \tan^2(x)$ | Via Quotientenregel aus $\frac{\sin x}{\cos x}$ |

### 2.2 Die fünf Ableitungsregeln

> [!info] Übersicht der Ableitungsregeln
> Seien $u(x)$ und $v(x)$ differenzierbare Funktionen und $c \in \mathbb{R}$ eine Konstante:
> 1. **Faktorregel:** $(c \cdot u)' = c \cdot u'$
> 2. **Summenregel:** $(u \pm v)' = u' \pm v'$
> 3. **Produktregel:** $(u \cdot v)' = u' \cdot v + u \cdot v'$
> 4. **Quotientenregel:** $\left(\dfrac{u}{v}\right)' = \dfrac{u' \cdot v - u \cdot v'}{v^2}$
> 5. **Kettenregel:** $\big(u(v(x))\big)' = u'\big(v(x)\big) \cdot v'(x)$ («Äussere Ableitung mal innere Ableitung»)

> [!warning] Häufige Prüfungsfehler beim Ableiten
> - **Vergessen der inneren Ableitung (Kettenregel):** $(e^{3x})' = 3e^{3x}$, **nicht** $e^{3x}$! Und $(\sin(x^2))' = \cos(x^2) \cdot 2x$.
> - **Falsches Produkt-Ableiten:** $(u \cdot v)' \neq u' \cdot v'$! Immer die Produktregel $u'v + uv'$ nutzen.
> - **Vorzeichen in der Quotientenregel:** Im Zähler steht ein **Minus**: $u'v - uv'$ (erst Zähler ableiten!).
> - **Ableiten vor dem Vereinfachen:** Oft spart Umschreiben enorm viel Zeit: $\frac{x^3 + 2x}{x} = x^2 + 2$ ableiten statt Quotientenregel!

---

## 3. Vollständige Kurvendiskussion

Die erste Ableitung $f'(x)$ beschreibt das **Steigungsverhalten (Monotonie)**, die zweite Ableitung $f''(x)$ das **Krümmungsverhalten** von $f(x)$.

```mermaid
flowchart TD
    F["f(x) Funktionswert"] -->|"Ableiten"| F1["f'(x) Steigung / Monotonie"]
    F1 -->|"Ableiten"| F2["f''(x) Kruemmung"]
    F2 -->|"Ableiten"| F3["f'''(x) Wendepunkt-Test"]
    F1 -->|"f'(x) = 0"| E["Kandidaten fuer Extrempunkte"]
    E -->|"f''(x) < 0"| H["Hochpunkt (Maximum)"]
    E -->|"f''(x) > 0"| T["Tiefpunkt (Minimum)"]
    F2 -->|"f''(x) = 0"| W["Kandidaten fuer Wendepunkte"]
    W -->|"f'''(x) != 0"| WP["Wendepunkt (mit f'=0: Sattelpunkt)"]
```

### 3.1 Kriterien für Monotonie, Extrempunkte, Krümmung und Wendepunkte

| Eigenschaft | Notwendige Bedingung | Hinreichende Bedingung |
|---|---|---|
| **Streng monoton steigend** | — | $f'(x) > 0$ auf Intervall $I$ |
| **Streng monoton fallend** | — | $f'(x) < 0$ auf Intervall $I$ |
| **Lokales Maximum (Hochpunkt)** | $f'(x_0) = 0$ | $f''(x_0) < 0$ **oder** VZW von $f'$ von $+$ nach $-$ |
| **Lokales Minimum (Tiefpunkt)** | $f'(x_0) = 0$ | $f''(x_0) > 0$ **oder** VZW von $f'$ von $-$ nach $+$ |
| **Linksgekrümmt (konvex)** | — | $f''(x) > 0$ (Steigung nimmt zu, «Smiley» $\smile$) |
| **Rechtsgekrümmt (konkav)** | — | $f''(x) < 0$ (Steigung nimmt ab, «Traurig» $\frown$) |
| **Wendepunkt (WP)** | $f''(x_0) = 0$ | $f'''(x_0) \neq 0$ **oder** VZW von $f''$ |
| **Sattelpunkt (Terrassenpunkt)** | $f'(x_0) = 0$ **und** $f''(x_0) = 0$ | $f'''(x_0) \neq 0$ (WP mit waagrechter Tangente) |

*Achtung – Globale vs. Lokale Extrema:* Auf einem abgeschlossenen Intervall $[a; b]$ können globale Maxima/Minima auch an den **Intervallrändern** $a$ und $b$ liegen! Immer Funktionswerte $f(a), f(b)$ mit den lokalen Extrema vergleichen (**Randwertbetrachtung**).

### 3.2 Checkliste einer kompletten Kurvendiskussion
1. **Definitionsbereich $D_f$** und ggf. Definitionslücken/Polstellen.
2. **Symmetrie:** $f(-x) = f(x)$ (gerade) oder $f(-x) = -f(x)$ (ungerade).
3. **Globalverhalten / Asymptoten:** $\lim_{x\to\pm\infty} f(x)$.
4. **Achsenschnittpunkte:** $y$-Achse $S_y(0 \mid f(0))$; Nullstellen $f(x) = 0$.
5. **Ableitungen:** $f'(x), f''(x), f'''(x)$ berechnen und faktorisieren.
6. **Extrempunkte:** $f'(x) = 0$ lösen, mit $f''$ (oder VZW) klassifizieren, $y$-Koordinaten berechnen!
7. **Wendepunkte & Wendetangente:** $f''(x) = 0$ lösen, mit $f''' \neq 0$ prüfen, $y$-Koordinaten berechnen.
8. **Skizze** mit allen markierten charakteristischen Punkten.

---

## 4. Tangenten, Normalen, Optimierung, Steckbriefaufgaben & l'Hôpital

### 4.1 Tangente und Normale im Punkt $P(x_0 \mid f(x_0))$
- **Tangentengleichung:** $t(x) = f'(x_0) \cdot (x - x_0) + f(x_0)$
- **Normalengleichung** (senkrecht zur Tangente, für $f'(x_0) \neq 0$):
  $$n(x) = -\frac{1}{f'(x_0)} \cdot (x - x_0) + f(x_0)$$
- **Tangente von einem externen Punkt $A(x_A \mid y_A)$ an $G_f$:** Man setzt den unbekannten Berührpunkt $(u \mid f(u))$ an und fordert, dass $A$ auf der Tangente liegt:
  $$y_A = f'(u) \cdot (x_A - u) + f(u)$$
  Diese Gleichung löst man nach $u$ auf!

### 4.2 Extremwertaufgaben (Optimierung) – 5-Schritte-Schema
1. **Zielfunktion aufstellen:** Grösse identifizieren, die maximal oder minimal werden soll (z. B. Fläche $A(a,b) = a \cdot b$ oder Volumen $V(r,h)$).
2. **Nebenbedingung (NB) formulieren:** Zusammenhang zwischen den Variablen (z. B. fester Umfang $U = 2a + 2b$).
3. **NB nach einer Variable auflösen** und in die Zielfunktion einsetzen $\implies$ Zielfunktion hängt nur noch von **einer** Variable ab (inkl. sinnvollem Definitionsbereich!).
4. **Extrema bestimmen:** $Z'(x) = 0$ lösen, Art des Extremums mit $Z''(x)$ prüfen.
5. **Randwerte prüfen** und Antwortsatz mit allen gesuchten Grössen und Einheiten schreiben.

### 4.3 Steckbriefaufgaben (Funktionsrekonstruktion)
Gesucht ist ein Polynom $n$-ten Grades (hat $n+1$ unbekannte Koeffizienten, z. B. Grad 3: $f(x) = ax^3 + bx^2 + cx + d$ mit 4 Unbekannten $\implies$ braucht 4 Bedingungen).
**Übersetzungstabelle:**
- «Geht durch $P(2|5)$» $\implies f(2) = 5$
- «Hat bei $x = 1$ eine waagrechte Tangente / ein Extremum» $\implies f'(1) = 0$
- «Hat bei $x = 3$ die Steigung $-2$» $\implies f'(3) = -2$
- «Hat einen Wendepunkt bei $W(0|4)$» $\implies f(0) = 4$ **und** $f''(0) = 0$
- «Berührt die $x$-Achse bei $x = 2$» $\implies f(2) = 0$ **und** $f'(2) = 0$
- «Ist punktsymmetrisch zum Ursprung» $\implies$ nur ungerade Exponenten ($f(x) = ax^3 + cx$).

### 4.4 Regel von l'Hôpital
> [!info] Regel von Bernoulli–de l'Hôpital
> Liegt bei einem Grenzwert $\lim_{x \to x_0} \frac{u(x)}{v(x)}$ (auch für $x_0 = \pm\infty$) ein **unbestimmter Ausdruck** vom Typ $\frac{0}{0}$ oder $\frac{\infty}{\infty}$ vor, so gilt (falls der rechte Grenzwert existiert):
> $$\lim_{x \to x_0} \frac{u(x)}{v(x)} = \lim_{x \to x_0} \frac{u'(x)}{v'(x)}$$
> *Achtung:* Zähler und Nenner werden **getrennt** abgeleitet (keine Quotientenregel!). Bei Typ $0 \cdot \infty$ schreibt man zuerst um: $u \cdot v = \frac{u}{1/v}$.

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Kurvendiskussion einer Exponentialfunktion
> **Aufgabe:** Führe eine Kurvendiskussion für $f(x) = (x - 1) \cdot e^{-x}$ durch (Definitionsbereich, Nullstellen, Globalverhalten, Extrema, Wendepunkte).
>
> **Lösung:**
> 1. **$D_f = \mathbb{R}$**, keine Symmetrie.
> 2. **Achsenschnittpunkte:**
>    - $y$-Achse: $f(0) = -1 \cdot e^0 = -1 \implies S_y(0 \mid -1)$.
>    - Nullstelle: $(x - 1)e^{-x} = 0$. Da $e^{-x} > 0$ für alle $x$, gilt $x = 1 \implies N(1 \mid 0)$.
> 3. **Globalverhalten:**
>    - $x \to -\infty$: $(x-1) \to -\infty$ und $e^{-x} \to +\infty \implies \lim_{x\to-\infty} f(x) = -\infty$.
>    - $x \to +\infty$: $f(x) = \frac{x-1}{e^x}$ (Typ $\frac{\infty}{\infty}$). Mit l'Hôpital: $\lim_{x\to\infty} \frac{1}{e^x} = 0$. Also ist $y = 0$ **waagrechte Asymptote** für $x \to +\infty$.
> 4. **Ableitungen (Produkt- & Kettenregel):**
>    - $f'(x) = 1 \cdot e^{-x} + (x - 1)(-e^{-x}) = (1 - x + 1)e^{-x} = (2 - x)e^{-x}$.
>    - $f''(x) = (-1)e^{-x} + (2 - x)(-e^{-x}) = (x - 3)e^{-x}$.
>    - $f'''(x) = (4 - x)e^{-x}$.
> 5. **Extrempunkte:** $f'(x) = 0 \iff 2 - x = 0 \iff x = 2$.
>    Test: $f''(2) = (2 - 3)e^{-2} = -e^{-2} < 0 \implies$ **Hochpunkt** bei $H\!\left(2 \;\big|\; e^{-2}\right) \approx (2 \mid 0.135)$.
> 6. **Wendepunkte:** $f''(x) = 0 \iff x - 3 = 0 \iff x = 3$.
>    Test: $f'''(3) = 1 \cdot e^{-3} \neq 0 \implies$ **Wendepunkt** bei $W\!\left(3 \;\big|\; 2e^{-3}\right) \approx (3 \mid 0.100)$.

> [!example] Musterbeispiel 2: Extremwertaufgabe (Zylinderdose mit minimalem Material)
> **Aufgabe:** Eine geschlossene zylindrische Konservendose soll das Volumen $V = 1\,\text{dm}^3 = 1000\,\text{cm}^3$ fassen. Welche Abmessungen (Radius $r$, Höhe $h$) minimieren den Blechverbrauch (Oberfläche $O$)?
>
> **Lösung:**
> 1. **Zielfunktion (Oberfläche):** $O(r, h) = 2\pi r^2 + 2\pi r h \to \min$.
> 2. **Nebenbedingung (Volumen):** $V = \pi r^2 h = 1000 \implies h = \frac{1000}{\pi r^2}$ (mit $r > 0$).
> 3. **Einsetzen:**
>    $$O(r) = 2\pi r^2 + 2\pi r \cdot \frac{1000}{\pi r^2} = 2\pi r^2 + \frac{2000}{r} = 2\pi r^2 + 2000 r^{-1}$$
> 4. **Ableiten & Nullsetzen:**
>    $$O'(r) = 4\pi r - \frac{2000}{r^2} = 0 \iff 4\pi r^3 = 2000 \iff r^3 = \frac{500}{\pi} \implies r = \sqrt[3]{\frac{500}{\pi}} \approx 5.42\,\text{cm}$$
> 5. **Hinreichende Bedingung:** $O''(r) = 4\pi + \frac{4000}{r^3} > 0$ für alle $r > 0 \implies$ lokales (und da $O(r)\to\infty$ für $r\to 0^+$ und $r\to\infty$, auch **globales**) Minimum!
> 6. **Höhe $h$:** $h = \frac{1000}{\pi r^2} = \frac{2 \cdot 500}{\pi r^2} = \frac{2 \cdot \pi r^3}{\pi r^2} = 2r \approx 10.84\,\text{cm}$.
>    *(Bemerkenswertes Resultat: Die optimale Dose hat immer $h = 2r$, ist also im Querschnitt quadratisch!)*

> [!example] Musterbeispiel 3: Steckbriefaufgabe
> **Aufgabe:** Bestimme eine ganzrationale Funktion 3. Grades, die punktsymmetrisch zum Ursprung ist, durch $P(2|4)$ geht und bei $x = 1$ eine waagrechte Tangente besitzt.
>
> **Lösung:**
> 1. **Ansatz (wegen Punktsymmetrie nur ungerade Exponenten):**
>    $f(x) = ax^3 + cx$, mit $f'(x) = 3ax^2 + c$.
> 2. **Bedingungen:**
>    - $f(2) = 4 \implies 8a + 2c = 4 \iff 4a + c = 2$
>    - $f'(1) = 0 \implies 3a + c = 0 \implies c = -3a$
> 3. **Lösen:** $4a + (-3a) = 2 \implies a = 2$, also $c = -6$.
> 4. **Funktion:** $f(x) = 2x^3 - 6x$.

---

## Übungsaufgaben

> [!question] Aufgabe 1 (Ableitungsregeln kombinieren)
> Berechne die erste Ableitung $f'(x)$ und vereinfache so weit wie möglich:
> a) $f(x) = \ln(x^2 + 1)$
> b) $g(x) = \frac{\sin(2x)}{x}$
> c) $h(x) = x^2 \cdot \sqrt{1 - x}$

> [!success]- Lösung anzeigen
> a) Kettenregel:
> $$f'(x) = \frac{1}{x^2 + 1} \cdot 2x = \frac{2x}{x^2 + 1}$$
> b) Quotienten- und Kettenregel:
> $$g'(x) = \frac{2\cos(2x) \cdot x - \sin(2x) \cdot 1}{x^2} = \frac{2x\cos(2x) - \sin(2x)}{x^2}$$
> c) Produkt- und Kettenregel ($h(x) = x^2(1-x)^{1/2}$):
> $$h'(x) = 2x\sqrt{1-x} + x^2 \cdot \frac{-1}{2\sqrt{1-x}} = \frac{4x(1-x) - x^2}{2\sqrt{1-x}} = \frac{4x - 5x^2}{2\sqrt{1-x}}$$

> [!question] Aufgabe 2 (Tangente von einem externen Punkt)
> Vom Punkt $A(0 \mid -4)$ werden Tangenten an die Parabel $f(x) = x^2$ gelegt. Bestimme die Berührpunkte und die Gleichungen beider Tangenten.

> [!success]- Lösung anzeigen
> Sei $B(u \mid u^2)$ ein Berührpunkt. Die Ableitung ist $f'(u) = 2u$.
> Allgemeine Tangentengleichung: $t(x) = 2u(x - u) + u^2 = 2ux - u^2$.
> Punkt $A(0 \mid -4)$ einsetzen:
> $$-4 = 2u \cdot 0 - u^2 \iff u^2 = 4 \implies u_1 = 2, \quad u_2 = -2$$
> - Für $u_1 = 2$: Berührpunkt $B_1(2 \mid 4)$, Tangente $t_1(x) = 4x - 4$.
> - Für $u_2 = -2$: Berührpunkt $B_2(-2 \mid 4)$, Tangente $t_2(x) = -4x - 4$.

> [!question] Aufgabe 3 (Kurvendiskussion eines Polynoms)
> Bestimme alle Extrem- und Wendepunkte der Funktion $f(x) = \frac{1}{4}x^4 - 2x^2$.

> [!success]- Lösung anzeigen
> Ableitungen:
> - $f'(x) = x^3 - 4x = x(x - 2)(x + 2)$
> - $f''(x) = 3x^2 - 4$
> - $f'''(x) = 6x$
>
> **Extrempunkte ($f'(x) = 0$):** $x_1 = 0, \; x_2 = 2, \; x_3 = -2$.
> - $f''(0) = -4 < 0 \implies$ **Hochpunkt** $H(0 \mid 0)$.
> - $f''(2) = 8 > 0 \implies$ **Tiefpunkt** $T_1(2 \mid -4)$.
> - $f''(-2) = 8 > 0 \implies$ **Tiefpunkt** $T_2(-2 \mid -4)$.
>
> **Wendepunkte ($f''(x) = 0$):** $3x^2 = 4 \implies x_{W1,2} = \pm\frac{2}{\sqrt{3}} \approx \pm 1.155$.
> Da $f'''(\pm\frac{2}{\sqrt{3}}) \neq 0$, liegen zwei Wendepunkte vor bei:
> $f\!\left(\pm\frac{2}{\sqrt{3}}\right) = \frac{1}{4}\cdot\frac{16}{9} - 2\cdot\frac{4}{3} = \frac{4}{9} - \frac{24}{9} = -\frac{20}{9} \approx -2.22$.
> Also $W_{1,2}\!\left(\pm\frac{2}{\sqrt{3}} \;\Big|\; -\frac{20}{9}\right)$.

> [!question] Aufgabe 4 (Regel von l'Hôpital)
> Berechne die folgenden Grenzwerte:
> a) $\lim_{x \to 0} \frac{\sin(3x)}{x}$
> b) $\lim_{x \to \infty} \frac{x^2}{e^x}$

> [!success]- Lösung anzeigen
> a) Typ $\frac{0}{0}$ $\implies$ l'Hôpital anwenden:
> $$\lim_{x \to 0} \frac{\sin(3x)}{x} \stackrel{\text{l'H}}{=} \lim_{x \to 0} \frac{3\cos(3x)}{1} = 3 \cdot \cos(0) = 3$$
> b) Typ $\frac{\infty}{\infty}$ $\implies$ zweimal l'Hôpital anwenden:
> $$\lim_{x \to \infty} \frac{x^2}{e^x} \stackrel{\text{l'H}}{=} \lim_{x \to \infty} \frac{2x}{e^x} \stackrel{\text{l'H}}{=} \lim_{x \to \infty} \frac{2}{e^x} = 0$$
> *(Merksatz: Die Exponentialfunktion $e^x$ wächst schneller als jede Potenzfunktion $x^n$!)*

---

## Active Recall (Selbsttest)

#flashcards

**Was ist der Unterschied zwischen Differenzenquotient und Differentialquotient?** :: Der Differenzenquotient $\frac{f(x_0+h)-f(x_0)}{h}$ ist die mittlere Änderungsrate (Sekantensteigung) über das Intervall $[x_0; x_0+h]$. Der Differentialquotient ist dessen Grenzwert für $h \to 0$ und gibt die momentane Änderungsrate (Tangentensteigung) $f'(x_0)$ an.
**Warum reicht $f'(x_0) = 0$ nicht aus, um ein lokales Extremum zu beweisen?** :: Es könnte auch ein Sattelpunkt vorliegen (wie bei $f(x) = x^3$ an $x_0 = 0$). Man braucht zusätzlich eine hinreichende Bedingung ($f''(x_0) \neq 0$ oder Vorzeichenwechsel von $f'$).
**Wie hängen die Steigungen von Tangente und Normale zusammen?** :: $m_t \cdot m_n = -1$, also $m_n = -\frac{1}{f'(x_0)}$.
**Welche Bedingung muss erfüllt sein, damit man die Regel von l'Hôpital anwenden darf?** :: Der Grenzwert muss ein unbestimmter Ausdruck vom Typ $\frac{0}{0}$ oder $\frac{\infty}{\infty}$ sein (sonst liefert l'Hôpital falsche Resultate!).
**Was gilt für die Krümmung einer Funktion, wenn $f''(x) > 0$ ist?** :: Die Funktion ist linksgekrümmt (konvex), d. h. die Steigung $f'(x)$ nimmt zu.
**Wie lautet die Ableitung von $a^x$ ($a > 0$)?** :: $(a^x)' = a^x \cdot \ln(a)$.
**Was ist ein Sattelpunkt (Terrassenpunkt)?** :: Ein Wendepunkt mit waagrechter Tangente, also $f'(x_0) = 0$, $f''(x_0) = 0$ und $f'''(x_0) \neq 0$.

---

## Vernetzungen

- **Innerhalb der Mathematik:**
  - Vorheriges Kapitel: [[02_Funktionen_und_Funktionsklassen]] (Funktionsklassen, Asymptoten, Symmetrie).
  - Nächstes Kapitel: [[04_Integralrechnung_und_Flaechen]] (Umkehrung der Ableitung, Hauptsatz).
  - Weiterführend: [[08_Folgen_Reihen_und_Wachstum]] (Differentialgleichungen für exponentielles & logistisches Wachstum).
- **Interdisziplinär:**
  - Physik: [[01_Kinematik_und_Dynamik_Mechanik]] ($v(t) = \dot{s}(t)$, $a(t) = \dot{v}(t)$), [[05_Magnetismus_und_Elektromagnetische_Induktion]] (Induktionsgesetz $U_{\text{ind}} = -N \frac{\mathrm{d}\Phi}{\mathrm{d}t}$), [[06_Schwingungen_Wellen_und_Akustik]] (Ableiten der Schwingungsgleichung).
  - Chemie: [[04_Reaktionskinetik_Energetik_und_Gleichgewicht]] (Reaktionsgeschwindigkeit $v = -\frac{\mathrm{d}c}{\mathrm{d}t}$).
  - Überblick: [[00_MOC_Mathematik]] | [[04_Vernetzung_Interdisziplinaer]]
