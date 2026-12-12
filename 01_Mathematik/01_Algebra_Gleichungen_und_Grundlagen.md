---
title: "01 Algebra, Gleichungen und Grundlagen"
subject: "Mathematik"
chapter: 1
tags:
  - passerelle2027
  - mathematik
  - algebra
  - gleichungen
  - grundlagen
bm_gap: "niedrig"
status: "offen"
estimated_hours: 10
---

# 01 Algebra, Gleichungen und Grundlagen

> [!abstract] 🖼️ Zahlbereiche (ℕ ⊂ ℤ ⊂ ℚ ⊂ ℝ) & Algebra-Spickzettel
> ![[Grafik_Mathe_Algebra_Zahlbereiche.png]]

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP08_Mathematik_Analysis_Differential_und_Integral|EP08: Analysis – Ableiten & Integrieren]]
> ![[EP08_Mathematik_Analysis_Differential_und_Integral.mp3]]

⬅️ [[00_MOC_Mathematik|MOC Mathematik]] | 🏠 [[00_HOME_Passerelle_2027|Dashboard]] | ➡️ [[02_Funktionen_und_Funktionsklassen|02 Funktionen & Funktionsklassen]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Bekannt aus der TALS:** Zahlbereiche, binomische Formeln, Bruchterme, Potenz-, Wurzel- und Logarithmengesetze sowie lineare, quadratische und einfache Exponentialgleichungen sind das tägliche Brot der Technischen BM.
> **Neu / vertieft an der Passerelle:** Höhere Geschwindigkeit und absolute Fehlerfreiheit bei verschachtelten Termumformungen, **Polynomdivision** (zur Nullstellenbestimmung bei Polynomen $\ge 3.$ Grades), **systematisches Gauss-Verfahren** für $3\times 3$-LGS (inkl. Parameterdiskussion: eindeutig / unendlich viele / keine Lösung), **Bruch- und Wurzelgleichungen** mit strikter Definitionsbereichs- und Scheinlösungsprüfung sowie **Betragsgleichungen und quadratische/rationale Ungleichungen** mit Vorzeichentabellen.

---

## Lernziele (SMK-Richtlinien)

- [ ] Ich kenne die Zahlbereiche $\mathbb{N}, \mathbb{Z}, \mathbb{Q}, \mathbb{R}$ und die korrekte Intervall- und Mengenschreibweise.
- [ ] Ich kann algebraische Terme, Bruchterme, Potenzen, Wurzeln und Logarithmen sicher vereinfachen und faktorisieren.
- [ ] Ich beherrsche die Polynomdivision (und das Horner-Schema) zur Faktorisierung von Polynomen höheren Grades.
- [ ] Ich kann lineare, quadratische, biquadratische, Bruch-, Wurzel-, Exponential-, Logarithmus- und Betragsgleichungen exakt lösen und auf Scheinlösungen prüfen.
- [ ] Ich kann lineare Gleichungssysteme (LGS) mit dem Gauss-Verfahren lösen und die Lösungsmenge (eindeutig, leer, unendlich) geometrisch und algebraisch interpretieren.
- [ ] Ich kann lineare, quadratische und gebrochenrationale Ungleichungen mit Fallunterscheidung oder Vorzeichentabelle lösen.

---

## 1. Zahlbereiche, Mengen und Intervalle

Die reellen Zahlen $\mathbb{R}$ bilden das Fundament der Passerelle-Analysis. Sie sind hierarchisch aufgebaut:

$$\mathbb{N} \subset \mathbb{N}_0 \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R}$$

| Symbol | Bezeichnung | Beschreibung & Beispiele |
|---|---|---|
| $\mathbb{N}$ | Natürliche Zahlen | $\{1, 2, 3, \dots\}$ (mit Null: $\mathbb{N}_0 = \{0, 1, 2, \dots\}$) |
| $\mathbb{Z}$ | Ganze Zahlen | $\{\dots, -2, -1, 0, 1, 2, \dots\}$ |
| $\mathbb{Q}$ | Rationale Zahlen | Alle Brüche $\frac{p}{q}$ mit $p \in \mathbb{Z}, q \in \mathbb{N}$ (abbrechende oder periodische Dezimalzahlen, z. B. $\frac{1}{3}, -2.5$) |
| $\mathbb{R} \setminus \mathbb{Q}$ | Irrationale Zahlen | Nicht-periodische, unendliche Dezimalzahlen (z. B. $\sqrt{2}, \pi, e, \ln(2)$) |
| $\mathbb{R}$ | Reelle Zahlen | Vereinigung von rationalen und irrationalen Zahlen (vollständiger Zahlenstrahl) |

> [!info] Intervallschreibweise (Standard an Schweizer Gymnasien)
> Für $a, b \in \mathbb{R}$ mit $a < b$ gilt:
> - **Abgeschlossenes Intervall:** $[a; b] = \{x \in \mathbb{R} \mid a \le x \le b\}$ (Randpunkte eingeschlossen)
> - **Offenes Intervall:** $]a; b[$ oder $(a; b) = \{x \in \mathbb{R} \mid a < x < b\}$ (Randpunkte ausgeschlossen)
> - **Halboffenes Intervall:** $[a; b[ = \{x \in \mathbb{R} \mid a \le x < b\}$
> - **Unbeschränkte Intervalle:** $[a; \infty[ = \{x \in \mathbb{R} \mid x \ge a\}$; $\infty$ und $-\infty$ sind **niemals** eingeschlossen!

---

## 2. Terme, Faktorisierung, Potenzen, Wurzeln & Logarithmen

### 2.1 Binomische Formeln & Faktorisierung
Faktorisieren bedeutet, eine Summe in ein Produkt umzuwandeln – unverzichtbar zum Kürzen von Bruchtermen und Lösen von Gleichungen via **Satz vom Nullprodukt** ($A \cdot B = 0 \iff A = 0 \lor B = 0$).

1. **Ausklammern:** $ax + ay = a(x + y)$
2. **Binomische Formeln:**
   - $(a + b)^2 = a^2 + 2ab + b^2$
   - $(a - b)^2 = a^2 - 2ab + b^2$
   - $(a + b)(a - b) = a^2 - b^2$
3. **Klammeransatz (Vieta):** $x^2 + px + q = (x + m)(x + n)$ mit $m + n = p$ und $m \cdot n = q$.

### 2.2 Potenz-, Wurzel- und Logarithmengesetze

> [!info] Potenz- und Wurzelgesetze ($a, b > 0; \, m, n \in \mathbb{R}$)
> - $a^0 = 1 \quad (a \neq 0)$ und $a^{-n} = \frac{1}{a^n}$
> - $a^{\frac{m}{n}} = \sqrt[n]{a^m} = (\sqrt[n]{a})^m \quad (n \in \mathbb{N}, n \ge 2)$
> - **Gleiche Basis:** $a^m \cdot a^n = a^{m+n}$ und $\frac{a^m}{a^n} = a^{m-n}$
> - **Gleicher Exponent:** $a^n \cdot b^n = (a \cdot b)^n$ und $\frac{a^n}{b^n} = \left(\frac{a}{b}\right)^n$
> - **Potenzieren einer Potenz:** $(a^m)^n = a^{m \cdot n}$

> [!info] Definition und Gesetze des Logarithmus
> Für $a > 0, a \neq 1$ und $b > 0$ ist der Logarithmus von $b$ zur Basis $a$ der eindeutige Exponent $x$, mit dem man $a$ potenzieren muss, um $b$ zu erhalten:
> $$a^x = b \iff x = \log_a(b)$$
> Spezielle Basen: $\lg(x) = \log_{10}(x)$ (Zehnerlogarithmus), $\ln(x) = \log_e(x)$ (natürlicher Logarithmus mit Eulerscher Zahl $e \approx 2.71828$).
>
> **Rechengesetze** (für $u, v > 0, \, r \in \mathbb{R}$):
> 1. $\log_a(u \cdot v) = \log_a(u) + \log_a(v)$
> 2. $\log_a\!\left(\frac{u}{v}\right) = \log_a(u) - \log_a(v)$
> 3. $\log_a(u^r) = r \cdot \log_a(u)$
> 4. **Basiswechsel:** $\log_a(b) = \frac{\ln(b)}{\ln(a)} = \frac{\lg(b)}{\lg(a)}$
> 5. **Spezialwerte:** $\log_a(1) = 0$, $\log_a(a) = 1$, $a^{\log_a(b)} = b$, $\log_a(a^x) = x$.

> [!warning] Häufige Prüfungsfehler bei Potenzen, Wurzeln & Logarithmen
> - **Falsch:** $\sqrt{a^2 + b^2} = a + b$ oder $(a+b)^2 = a^2 + b^2$. Wurzeln und Potenzen verteilen sich **niemals** über Summen!
> - **Falsch:** $\sqrt{x^2} = x$. Korrekt ist $\sqrt{x^2} = |x|$ (für $x = -3$ ist $\sqrt{(-3)^2} = \sqrt{9} = 3 = |-3|$).
> - **Falsch:** $\ln(a + b) = \ln(a) + \ln(b)$. Der Logarithmus wandelt **Produkte** in Summen um, nicht Summen in Summen!
> - **Kürzen aus Summen:** «Differenzen und Summen kürzen nur die Dummen!» Immer zuerst faktorisieren, dann kürzen.

---

## 3. Polynomdivision

Ein Polynom $n$-ten Grades hat die Form $P(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0$ mit $a_n \neq 0$.
Ist eine Nullstelle $x_1$ bekannt (z. B. durch Ausprobieren der Teiler des konstanten Glieds $a_0$), lässt sich der Linearfaktor $(x - x_1)$ mittels **Polynomdivision** abspalten:

$$P(x) = (x - x_1) \cdot Q(x)$$

wobei $Q(x)$ ein Polynom vom Grad $n-1$ ist. Das Verfahren entspricht exakt der schriftlichen Division von Zahlen:
1. Dividiere den höchsten Term des Dividenden durch den höchsten Term des Divisors.
2. Multipliziere das Teilresultat mit dem gesamten Divisor und subtrahiere es vom Dividenden.
3. Ziehe den nächsten Term herunter und wiederhole, bis der Rest $0$ (oder Grad kleiner als Divisorgrad) ist.

---

## 4. Gleichungstypen und Lösungsstrategien

```mermaid
flowchart TD
    G["Gegebene Gleichung"] --> T1{"Gleichungstyp?"}
    T1 -->|"Polynom Grad 2"| Q["Normalform / Mitternachtsformel"]
    T1 -->|"Polynom Grad >= 3"| P["Ausklammern, Substitution oder Polynomdivision"]
    T1 -->|"Variable im Nenner"| B["Definitionsbereich D bestimmen, mit HN multiplizieren"]
    T1 -->|"Variable unter Wurzel"| W["Isolieren, Quadrieren, PROBE Pflicht!"]
    T1 -->|"Variable im Exponent"| E["Exponentenvergleich, Substitution oder Logarithmieren"]
    T1 -->|"Variable im Logarithmus"| L["D bestimmen, Gesetze anwenden, Entlogarithmieren"]
    T1 -->|"Betragsstriche"| A["Fallunterscheidung an Nullstellen der Betraege"]
```

### 4.1 Quadratische und biquadratische Gleichungen
Eine quadratische Gleichung $ax^2 + bx + c = 0$ ($a \neq 0$) löst man mit der **abc-Formel (Mitternachtsformel)**:

$$x_{1,2} = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$

Die **Diskriminante** $D = b^2 - 4ac$ bestimmt die Anzahl der reellen Lösungen:
- $D > 0$: zwei verschiedene reelle Lösungen.
- $D = 0$: genau eine (doppelte) reelle Lösung.
- $D < 0$: keine reelle Lösung ($\mathbb{L} = \emptyset$).

**Biquadratische Gleichungen** ($ax^4 + bx^2 + c = 0$) löst man durch **Substitution** $u = x^2$ ($u \ge 0$), löst $au^2 + bu + c = 0$ und führt die Rücksubstitution $x = \pm\sqrt{u}$ durch.

### 4.2 Bruch-, Wurzel-, Exponential- und Logarithmusgleichungen

| Typ | Kritische Schritte | Warum? |
|---|---|---|
| **Bruchgleichung** | 1. Nenner faktorisieren & $D$ festlegen.<br>2. Mit Hauptnenner (HN) multiplizieren.<br>3. Lösung mit $D$ abgleichen. | Multiplikation mit einem Term, der $0$ werden kann, ist keine Äquivalenzumformung $\implies$ mögliche **Scheinlösungen** (Nullstellen des Nenners). |
| **Wurzelgleichung** | 1. Radikand $\ge 0$ ($D$ bestimmen).<br>2. Wurzel isolieren & quadrieren.<br>3. **Probe in der Ursprungsgleichung!** | Quadrieren ist keine Äquivalenzumformung ($-2 \neq 2$, aber $(-2)^2 = 2^2$). Scheinlösungen entstehen systematisch. |
| **Exponentialgleichung** | 1. Gleiche Basis herstellen ($a^u = a^v \Rightarrow u = v$), oder<br>2. Logarithmieren ($a^x = b \Rightarrow x = \frac{\ln b}{\ln a}$), oder<br>3. Substitution (z. B. $u = e^x$ bei $e^{2x} - 5e^x + 6 = 0$). | Da $e^x > 0$ für alle $x \in \mathbb{R}$, entfallen negative Lösungen für $u$. |
| **Logarithmusgleichung** | 1. Argumente $> 0$ ($D$ festlegen).<br>2. Mit Log-Gesetzen zu $\log_a(u) = \log_a(v)$ oder $\log_a(u) = c$ zusammenfassen.<br>3. Entlogarithmieren & mit $D$ prüfen. | $\log_a(x)$ ist nur für $x > 0$ definiert! |

### 4.3 Betragsgleichungen
Der Betrag ist stückweise definiert:

$$|u| = \begin{cases} u & \text{für } u \ge 0 \\ -u & \text{für } u < 0 \end{cases}$$

**Vorgehen bei Betragsgleichungen:**
1. Bestimme die Nullstellen aller Terme innerhalb der Betragsstriche. Sie zerlegen $\mathbb{R}$ in Teilintervalle (Fälle).
2. Löse die Gleichung in jedem Fall separat, indem du die Betragsstriche gemäss dem Vorzeichen des Arguments auflöst.
3. Prüfe jede gefundene Lösung gegen die **Fallbedingung**!
4. Die Gesamtlösungsmenge ist die Vereinigung aller gültigen Teillösungen: $\mathbb{L} = \mathbb{L}_1 \cup \mathbb{L}_2 \cup \dots$

---

## 5. Lineare Gleichungssysteme (LGS) und Gauss-Verfahren

Ein LGS mit $m$ Gleichungen und $n$ Unbekannten lässt sich übersichtlich als **erweiterte Koeffizientenmatrix** schreiben:

$$\left(\begin{array}{ccc|c} a_{11} & a_{12} & a_{13} & b_1 \\ a_{21} & a_{22} & a_{23} & b_2 \\ a_{31} & a_{32} & a_{33} & b_3 \end{array}\right)$$

> [!info] Elementare Zeilenumformungen (Äquivalenzumformungen)
> 1. Zwei Zeilen vertauschen.
> 2. Eine Zeile mit einer Zahl $c \neq 0$ multiplizieren.
> 3. Ein Vielfaches einer Zeile zu einer anderen Zeile addieren.

**Ziel des Gauss-Verfahrens:** Durch elementare Zeilenumformungen wird die Matrix auf **Zeilenstufenform** (obere Dreiecksform) gebracht. Anschliessend löst man durch **Rückwärtseinsetzen** von unten nach oben.

**Lösbarkeitsfälle bei einem $3 \times 3$-LGS (nach Erreichen der Stufenform):**
1. **Eindeutige Lösung:** Alle Diagonalelemente $\neq 0$, z. B. $a'_{33} z = b'_3$ mit $a'_{33} \neq 0$. Geometrisch im $\mathbb{R}^3$: drei Ebenen schneiden sich in genau einem Punkt.
2. **Keine Lösung ($\mathbb{L} = \emptyset$):** Widerspruchszeile der Form $(0 \; 0 \; 0 \mid c)$ mit $c \neq 0$ (entspricht $0 = c$).
3. **Unendlich viele Lösungen:** Nullzeile $(0 \; 0 \; 0 \mid 0)$. Man wählt einen freien Parameter (z. B. $z = t \in \mathbb{R}$) und drückt $y$ und $x$ in Abhängigkeit von $t$ aus. Geometrisch: Schnittgerade (oder identische Ebenen).

---

## 6. Ungleichungen

Bei Ungleichungen gilt dieselbe Regel wie bei Gleichungen, mit **einer zentralen Ausnahme**:

> [!warning] Multiplikation / Division mit negativen Zahlen
> Multipliziert oder dividiert man eine Ungleichung mit einer **negativen Zahl**, so **kehrt sich das Relationszeichen um**:
> $$-2x < 6 \iff x > -3$$
> **Achtung bei Bruchungleichungen:** Da man das Vorzeichen eines Nenners mit $x$ (z. B. $x - 2$) nicht kennt, darf man **nicht einfach mit dem Nenner multiplizieren**, ohne eine Fallunterscheidung zu machen!

**Bessere & sicherere Methode (Nullform + Vorzeichentabelle):**
1. Bringe alles auf eine Seite, sodass auf der anderen Seite $0$ steht (z. B. $\frac{P(x)}{Q(x)} \ge 0$).
2. Fasse zu einem einzigen Bruch zusammen und faktorisiere Zähler und Nenner vollständig.
3. Bestimme alle **Nullstellen des Zählers** (gehören bei $\ge, \le$ zur Lösung) und alle **Nullstellen des Nenners** (Polstellen, gehören **niemals** zur Lösung!).
4. Erstelle eine **Vorzeichentabelle** für alle entstandenen Intervalle und lies die Lösungsmenge ab.

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Polynomdivision und vollständige Nullstellenbestimmung
> **Aufgabe:** Bestimme alle reellen Lösungen der Gleichung $x^3 - 4x^2 + x + 6 = 0$.
>
> **Lösung:**
> 1. **Erste Nullstelle raten:** Teiler des konstanten Glieds $6$ sind $\pm 1, \pm 2, \pm 3, \pm 6$.
>    Test $x = -1$: $(-1)^3 - 4(-1)^2 + (-1) + 6 = -1 - 4 - 1 + 6 = 0$. Treffer! Also ist $(x + 1)$ ein Linearfaktor.
> 2. **Polynomdivision** $(x^3 - 4x^2 + x + 6) : (x + 1)$:
>    - $x^3 : x = x^2$. Subtrahiere $x^2(x+1) = x^3 + x^2 \implies$ Rest: $-5x^2 + x$.
>    - $-5x^2 : x = -5x$. Subtrahiere $-5x(x+1) = -5x^2 - 5x \implies$ Rest: $6x + 6$.
>    - $6x : x = 6$. Subtrahiere $6(x+1) = 6x + 6 \implies$ Rest: $0$.
>    - Ergebnis: $x^3 - 4x^2 + x + 6 = (x + 1)(x^2 - 5x + 6) = 0$.
> 3. **Restpolynom faktorisieren (Vieta):** $x^2 - 5x + 6 = (x - 2)(x - 3) = 0 \implies x_2 = 2, \; x_3 = 3$.
> 4. **Lösungsmenge:** $\mathbb{L} = \{-1; 2; 3\}$.

> [!example] Musterbeispiel 2: Wurzelgleichung mit Scheinlöschung
> **Aufgabe:** Löse $\sqrt{2x + 7} = x + 2$ über $\mathbb{R}$.
>
> **Lösung:**
> 1. **Definitionsbereich:** $2x + 7 \ge 0 \iff x \ge -3.5$, also $D = [-3.5; \infty[$.
>    (Zusatzbedingung: Da die linke Seite $\ge 0$ ist, muss auch $x + 2 \ge 0 \iff x \ge -2$ gelten!)
> 2. **Quadrieren:**
>    $$2x + 7 = (x + 2)^2 = x^2 + 4x + 4$$
>    $$0 = x^2 + 2x - 3 = (x + 3)(x - 1)$$
>    Kandidaten: $x_1 = -3$, $x_2 = 1$.
> 3. **Probe (zwingend!):**
>    - Für $x_1 = -3$: Links $\sqrt{2(-3)+7} = \sqrt{1} = 1$; Rechts $-3 + 2 = -1$. Da $1 \neq -1$, ist $x_1 = -3$ eine **Scheinlösung**!
>    - Für $x_2 = 1$: Links $\sqrt{2(1)+7} = \sqrt{9} = 3$; Rechts $1 + 2 = 3$. Stimmt!
> 4. **Lösungsmenge:** $\mathbb{L} = \{1\}$.

> [!example] Musterbeispiel 3: Gauss-Verfahren mit Parameterdiskussion
> **Aufgabe:** Untersuche das LGS in Abhängigkeit von $a \in \mathbb{R}$:
> $$\begin{aligned} x + y + z &= 2 \\ 2x + 3y + z &= 5 \\ x + 2y + az &= 3 \end{aligned}$$
>
> **Lösung:**
> 1. **Matrix aufstellen:**
>    $$\left(\begin{array}{ccc|c} 1 & 1 & 1 & 2 \\ 2 & 3 & 1 & 5 \\ 1 & 2 & a & 3 \end{array}\right)$$
> 2. **1. Spalte eliminieren:** $Z_2' = Z_2 - 2Z_1$ und $Z_3' = Z_3 - Z_1$:
>    $$\left(\begin{array}{ccc|c} 1 & 1 & 1 & 2 \\ 0 & 1 & -1 & 1 \\ 0 & 1 & a-1 & 1 \end{array}\right)$$
> 3. **2. Spalte eliminieren:** $Z_3'' = Z_3' - Z_2'$:
>    $$\left(\begin{array}{ccc|c} 1 & 1 & 1 & 2 \\ 0 & 1 & -1 & 1 \\ 0 & 0 & a & 0 \end{array}\right)$$
> 4. **Fallunterscheidung aus der 3. Zeile ($a \cdot z = 0$):**
>    - **Fall 1 ($a \neq 0$):** $z = 0 \implies y = 1 + z = 1 \implies x = 2 - y - z = 1$. Eindeutige Lösung: $\mathbb{L} = \{(1; 1; 0)\}$.
>    - **Fall 2 ($a = 0$):** Die 3. Zeile lautet $0 \cdot z = 0$ (immer wahr). Wähle $z = t \in \mathbb{R}$:
>      $y = 1 + t$, $x = 2 - (1 + t) - t = 1 - 2t$.
>      Unendlich viele Lösungen: $\mathbb{L} = \{(1 - 2t;\; 1 + t;\; t) \mid t \in \mathbb{R}\}$.

---

## Übungsaufgaben

> [!question] Aufgabe 1 (Exponentialgleichung mit Substitution)
> Löse die Gleichung exakt über $\mathbb{R}$:
> $$2^{2x+1} - 9 \cdot 2^x + 4 = 0$$

> [!success]- Lösung anzeigen
> Wir schreiben $2^{2x+1} = 2^1 \cdot 2^{2x} = 2 \cdot (2^x)^2$.
> Substitution $u = 2^x$ (mit $u > 0$):
> $$2u^2 - 9u + 4 = 0$$
> Mit der abc-Formel:
> $$u_{1,2} = \frac{9 \pm \sqrt{81 - 32}}{4} = \frac{9 \pm 7}{4} \implies u_1 = 4, \quad u_2 = \frac{1}{2}$$
> Beide Werte sind positiv. Rücksubstitution:
> - $2^{x_1} = 4 = 2^2 \implies x_1 = 2$
> - $2^{x_2} = \frac{1}{2} = 2^{-1} \implies x_2 = -1$
>
> **Lösungsmenge:** $\mathbb{L} = \{-1; 2\}$.

> [!question] Aufgabe 2 (Logarithmusgleichung)
> Bestimme den Definitionsbereich und die Lösungsmenge der Gleichung:
> $$\ln(x + 3) + \ln(x - 1) = \ln(5)$$

> [!success]- Lösung anzeigen
> **Definitionsbereich:** Beide Argumente müssen strikt positiv sein:
> $x + 3 > 0 \iff x > -3$ und $x - 1 > 0 \iff x > 1$.
> Gesamter Definitionsbereich: $D = ]1; \infty[$.
>
> **Lösen mit Logarithmengesetzen:**
> $$\ln\big((x + 3)(x - 1)\big) = \ln(5)$$
> Da $\ln$ streng monoton ist, folgt:
> $$(x + 3)(x - 1) = 5 \iff x^2 + 2x - 3 = 5 \iff x^2 + 2x - 8 = 0$$
> Faktorisieren: $(x + 4)(x - 2) = 0 \implies x_1 = -4, \; x_2 = 2$.
>
> **Prüfung mit $D = ]1; \infty[$:**
> - $x_1 = -4 \notin D$ (Scheinlösung!).
> - $x_2 = 2 \in D$.
>
> **Lösungsmenge:** $\mathbb{L} = \{2\}$.

> [!question] Aufgabe 3 (Bruchungleichung mit Vorzeichentabelle)
> Bestimme die Lösungsmenge der Ungleichung über $\mathbb{R}$:
> $$\frac{x + 1}{x - 2} \ge 2$$

> [!success]- Lösung anzeigen
> **Definitionsbereich:** $x \neq 2$, also $D = \mathbb{R} \setminus \{2\}$.
>
> **Auf Nullform bringen** (nicht mit $x-2$ multiplizieren!):
> $$\frac{x + 1}{x - 2} - 2 \ge 0 \iff \frac{x + 1 - 2(x - 2)}{x - 2} \ge 0 \iff \frac{-x + 5}{x - 2} \ge 0$$
>
> **Kritische Stellen:**
> - Zählernullstelle: $-x + 5 = 0 \implies x = 5$ (eingeschlossen wegen $\ge$).
> - Nennernullstelle: $x - 2 = 0 \implies x = 2$ (ausgeschlossen!).
>
> **Vorzeichentabelle:**
> | Intervall | $x < 2$ | $x = 2$ | $2 < x < 5$ | $x = 5$ | $x > 5$ |
> |---|---|---|---|---|---|
> | $-x + 5$ | $+$ | $+$ | $+$ | $0$ | $-$ |
> | $x - 2$ | $-$ | $0$ | $+$ | $+$ | $+$ |
> | Quotient | $-$ | n. def. | $+$ | $0$ | $-$ |
>
> Der Quotient ist $\ge 0$ für $2 < x \le 5$.
> **Lösungsmenge:** $\mathbb{L} = ]2; 5]$.

> [!question] Aufgabe 4 (Betragsgleichung)
> Löse die Betragsgleichung über $\mathbb{R}$:
> $$|2x - 4| = x + 1$$

> [!success]- Lösung anzeigen
> Die Nullstelle im Betrag ist $2x - 4 = 0 \iff x = 2$.
>
> **Fall 1: $x \ge 2$** (dann ist $2x - 4 \ge 0$, also $|2x - 4| = 2x - 4$):
> $$2x - 4 = x + 1 \iff x = 5$$
> Prüfung gegen Fallbedingung $x \ge 2$: $5 \ge 2$ ist wahr $\implies \mathbb{L}_1 = \{5\}$.
>
> **Fall 2: $x < 2$** (dann ist $2x - 4 < 0$, also $|2x - 4| = -(2x - 4) = -2x + 4$):
> $$-2x + 4 = x + 1 \iff 3 = 3x \iff x = 1$$
> Prüfung gegen Fallbedingung $x < 2$: $1 < 2$ ist wahr $\implies \mathbb{L}_2 = \{1\}$.
>
> **Gesamtlösungsmenge:** $\mathbb{L} = \mathbb{L}_1 \cup \mathbb{L}_2 = \{1; 5\}$.

> [!question] Aufgabe 5 (Termumformung mit Potenzen und Wurzeln)
> Vereinfache den Term so weit wie möglich (für $a, b > 0$):
> $$\frac{\sqrt[3]{a^2 b} \cdot a^{-\frac{1}{6}}}{(a \cdot b^2)^{\frac{1}{2}} \cdot b^{-\frac{2}{3}}}$$

> [!success]- Lösung anzeigen
> Alle Wurzeln in rationale Exponenten umschreiben:
> $$\frac{a^{\frac{2}{3}} \cdot b^{\frac{1}{3}} \cdot a^{-\frac{1}{6}}}{a^{\frac{1}{2}} \cdot b^{1} \cdot b^{-\frac{2}{3}}}$$
> Zähler und Nenner getrennt zusammenfassen:
> - Zähler: $a^{\frac{4}{6} - \frac{1}{6}} \cdot b^{\frac{1}{3}} = a^{\frac{3}{6}} \cdot b^{\frac{1}{3}} = a^{\frac{1}{2}} \cdot b^{\frac{1}{3}}$
> - Nenner: $a^{\frac{1}{2}} \cdot b^{1 - \frac{2}{3}} = a^{\frac{1}{2}} \cdot b^{\frac{1}{3}}$
>
> Quotient bilden:
> $$\frac{a^{\frac{1}{2}} \cdot b^{\frac{1}{3}}}{a^{\frac{1}{2}} \cdot b^{\frac{1}{3}}} = 1$$

---

## Active Recall (Selbsttest)

#flashcards

**Warum ist das Quadrieren beider Seiten einer Gleichung keine Äquivalenzumformung?** :: Weil $(-a)^2 = a^2$ gilt; aus einer falschen Gleichung wie $-3 = 3$ entsteht nach dem Quadrieren die wahre Aussage $9 = 9$. Deshalb können Scheinlösungen entstehen und die Probe in der Ursprungsgleichung ist Pflicht.
**Welchen Wert hat $\sqrt{x^2}$ für beliebige $x \in \mathbb{R}$?** :: $\sqrt{x^2} = |x|$ (da die Quadratwurzel per Definition immer nicht-negativ ist).
**Wie lautet die Basiswechselformel für $\log_a(b)$?** :: $\log_a(b) = \frac{\ln(b)}{\ln(a)} = \frac{\lg(b)}{\lg(a)}$ (für $a > 0, a \neq 1, b > 0$).
**Wann darf man bei einer Ungleichung beide Seiten mit einem Term $T(x)$ multiplizieren?** :: Nur wenn das Vorzeichen von $T(x)$ bekannt ist (bei $T(x) > 0$ bleibt das Zeichen gleich, bei $T(x) < 0$ dreht es sich um). Besser: Alles auf eine Seite bringen und eine Vorzeichentabelle verwenden.
**Woran erkennt man im Gauss-Verfahren, dass ein LGS unendlich viele Lösungen hat?** :: In der Zeilenstufenform entsteht eine Nullzeile $(0 \; 0 \; 0 \mid 0)$ (ohne Widerspruchszeile), sodass weniger linear unabhängige Gleichungen als Unbekannte vorliegen und mindestens ein Parameter frei wählbar ist.
**Was besagt der Satz vom Nullprodukt?** :: Ein Produkt reeller Zahlen ist genau dann null, wenn mindestens einer der Faktoren null ist: $A \cdot B = 0 \iff A = 0 \lor B = 0$.
**Welche Bedingung muss das Argument $u$ in $\ln(u)$ erfüllen?** :: $u > 0$ (strikt positiv; $\ln(0)$ und Logarithmen negativer Zahlen sind in $\mathbb{R}$ nicht definiert).

---

## Vernetzungen

- **Innerhalb der Mathematik:**
  - Nächstes Kapitel: [[02_Funktionen_und_Funktionsklassen]] (Polynomdivision für Nullstellen und schiefe Asymptoten, Definitionsbereiche).
  - Weiterführend: [[03_Differentialrechnung_und_Kurvendiskussion]] (Lösen von $f'(x) = 0$ und $f''(x) = 0$ mit algebraischen Methoden), [[05_Vektorgeometrie_im_Raum]] (Gauss-Verfahren für Schnittpunkte von Geraden und Ebenen).
- **Interdisziplinär:**
  - Chemie: [[05_Saeuren_Basen_pH_und_Puffer]] (Logarithmengesetze bei $\text{pH} = -\lg c(\text{H}_3\text{O}^+)$ und Henderson-Hasselbalch-Gleichung), [[04_Reaktionskinetik_Energetik_und_Gleichgewicht]] (Massenwirkungsgesetz als Bruch-/quadratische Gleichung).
  - Physik: [[08_Atom_Kernphysik_und_Radioaktivitaet]] (Exponentialgleichungen zur Berechnung von Halbwertszeiten).
  - Überblick: [[00_MOC_Mathematik]] | [[04_Vernetzung_Interdisziplinaer]]
