# Mathematik (Passerelle 2027) – Komplettes NotebookLM-Quellenpaket

> Lade diese einzelne Datei auf `notebooklm.google.com` hoch und klicke auf **Audio Overview (Deutsch)** mit dem Prompt: *«Erkläre den Stoff spannend und locker im Stil von OverSimplified / The Science of Everything mit Fun Facts und Prüfungsfallen für einen Schweizer Passerelle-Kandidaten (Technische BM).»*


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

---

# 06 Trigonometrie und Geometrie

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP09_Mathematik_Vektorgeometrie_und_Stochastik|EP09: 3D-Vektorgeometrie & Stochastik]]
> ![[EP09_Mathematik_Vektorgeometrie_und_Stochastik.mp3]]

> [!abstract] 🖼️ Trigonometrie am Einheitskreis & Wachstumsmodelle
> ![[Grafik_Mathe_Trigonometrie_Wachstum.png]]

⬅️ [[05_Vektorgeometrie_im_Raum|05 Vektorgeometrie im Raum]] | 🏠 [[00_HOME_Passerelle_2027|Dashboard]] | 📐 [[00_MOC_Mathematik|MOC Mathematik]] | ➡️ [[07_Stochastik_Kombinatorik_und_Wahrscheinlichkeit|07 Stochastik]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Bekannt aus der TALS:** Rechtwinklige Dreiecke, Sinus-/Kosinussatz, Strahlensätze, Pythagoras sowie einfache Flächen- und Körperberechnungen sitzen aus der Technischen BM meist schon sehr gut!
> **Neu / vertieft an der Passerelle:** Sicherer Umgang mit dem **Einheitskreis** (Symmetriebeziehungen, exakte Sonderwerte ohne TR), **Bogenmass** als Standard der Analysis, **Additionstheoreme & Doppelwinkelformeln**, systematisches Lösen **trigonometrischer Gleichungen** (alle Lösungen im Intervall $[0; 2\pi[$ finden!) sowie das Kombinieren von Planimetrie/Stereometrie mit **Extremwertaufgaben** aus der Analysis.

---

## Lernziele (SMK-Richtlinien)

- [ ] Ich kann Winkel sicher zwischen Gradmass und Bogenmass umrechnen und die exakten trigonometrischen Werte für $0, \frac{\pi}{6}, \frac{\pi}{4}, \frac{\pi}{3}, \frac{\pi}{2}$ am Einheitskreis herleiten.
- [ ] Ich beherrsche Berechnungen im rechtwinkligen und allgemeinen Dreieck mit Pythagoras, Sinussatz, Kosinussatz und Flächenformel.
- [ ] Ich kenne wichtige trigonometrische Identitäten (trigonometrischer Pythagoras, Additionstheoreme, Doppelwinkelformeln) und kann sie zum Umformen und Lösen von Gleichungen einsetzen.
- [ ] Ich kann trigonometrische Gleichungen exakt und vollständig über einem vorgegebenen Intervall lösen.
- [ ] Ich beherrsche die Grundlagen der Planimetrie (Strahlensätze, Ähnlichkeit, Kreisgeometrie inkl. Satz des Thales, Peripherie-/Zentriwinkel) und Stereometrie (Prisma, Pyramide, Zylinder, Kegel, Kugel).

---

## 1. Einheitskreis, Bogenmass und exakte Werte

### 1.1 Gradmass vs. Bogenmass
Am Einheitskreis (Radius $r = 1$) entspricht ein Winkel $\alpha$ der Länge $x$ des zugehörigen Kreisbogens. Da der gesamte Umfang $U = 2\pi \cdot 1 = 2\pi$ beträgt, gilt:

$$360^\circ \widehat{=} 2\pi \quad \Longleftrightarrow \quad x_{\text{rad}} = \frac{\pi}{180^\circ} \cdot \alpha^\circ \quad \text{und} \quad \alpha^\circ = \frac{180^\circ}{\pi} \cdot x_{\text{rad}}$$

### 1.2 Definition am Einheitskreis
Ein Punkt $P(\cos\varphi \mid \sin\varphi)$ auf dem Einheitskreis liefert die Definition für **alle** Winkel $\varphi \in \mathbb{R}$:
- $\cos\varphi$ = **$x$-Koordinate** von $P$
- $\sin\varphi$ = **$y$-Koordinate** von $P$
- $\tan\varphi = \dfrac{\sin\varphi}{\cos\varphi}$ = Steigung der Ursprungsgeraden durch $P$.

Aus $x^2 + y^2 = 1$ folgt sofort der **trigonometrische Pythagoras**:
$$\sin^2(\varphi) + \cos^2(\varphi) = 1$$

### 1.3 Exakte Sonderwerte (Auswendig-Merktabelle!)

| Grad $\alpha$ | $0^\circ$ | $30^\circ$ | $45^\circ$ | $60^\circ$ | $90^\circ$ |
|---|---|---|---|---|---|
| **Bogenmass $x$** | $0$ | $\dfrac{\pi}{6}$ | $\dfrac{\pi}{4}$ | $\dfrac{\pi}{3}$ | $\dfrac{\pi}{2}$ |
| $\sin(x)$ | $\frac{\sqrt{0}}{2} = 0$ | $\frac{\sqrt{1}}{2} = \frac{1}{2}$ | $\frac{\sqrt{2}}{2}$ | $\frac{\sqrt{3}}{2}$ | $\frac{\sqrt{4}}{2} = 1$ |
| $\cos(x)$ | $1$ | $\frac{\sqrt{3}}{2}$ | $\frac{\sqrt{2}}{2}$ | $\frac{1}{2}$ | $0$ |
| $\tan(x)$ | $0$ | $\frac{1}{\sqrt{3}} = \frac{\sqrt{3}}{3}$ | $1$ | $\sqrt{3}$ | n. def. |

**Symmetrien am Einheitskreis (entscheidend für trigonometrische Gleichungen!):**
- $\sin(-\varphi) = -\sin\varphi$ (ungerade), $\quad \cos(-\varphi) = \cos\varphi$ (gerade).
- **Supplementwinkel:** $\sin(\pi - \varphi) = \sin\varphi$ (zweite Lösung für Sinus!), $\quad \cos(\pi - \varphi) = -\cos\varphi$.
- **Gegenwinkel:** $\cos(2\pi - \varphi) = \cos\varphi$ (zweite Lösung für Kosinus!).

---

## 2. Dreiecksberechnungen (Trigonometrie)

### 2.1 Rechtwinkliges Dreieck ($\gamma = 90^\circ$)
- $\sin\alpha = \frac{\text{Gegenkathete}}{\text{Hypotenuse}} = \frac{a}{c}$, $\quad \cos\alpha = \frac{\text{Ankathete}}{\text{Hypotenuse}} = \frac{b}{c}$, $\quad \tan\alpha = \frac{\text{Gegenkathete}}{\text{Ankathete}} = \frac{a}{b}$.
- Satz des Pythagoras: $a^2 + b^2 = c^2$; Höhensatz: $h_c^2 = p \cdot q$; Kathetensatz: $a^2 = c \cdot p, \; b^2 = c \cdot q$.

### 2.2 Allgemeines Dreieck ($a, b, c$ gegenüber $\alpha, \beta, \gamma$)

> [!info] Sinussatz, Kosinussatz und Flächenformel
> - **Sinussatz:** $\dfrac{a}{\sin\alpha} = \dfrac{b}{\sin\beta} = \dfrac{c}{\sin\gamma} = 2R$ ($R$: Umkreisradius)
> - **Kosinussatz:**
>   $$c^2 = a^2 + b^2 - 2ab \cos\gamma \quad (\text{analog für } a^2 \text{ und } b^2)$$
> - **Trigonometrische Flächenformel:** $A = \dfrac{1}{2} a b \sin\gamma = \dfrac{1}{2} b c \sin\alpha = \dfrac{1}{2} a c \sin\beta$.

```mermaid
flowchart TD
    D["Allgemeines Dreieck (3 Groessen gegeben)"] --> F1{"Sind 3 Seiten (SSS) oder 2 Seiten + eingeschl. Winkel (SWS) gegeben?"}
    F1 -->|"Ja"| KS["Kosinussatz anwenden"]
    F1 -->|"Nein"| F2{"Gegenueberliegendes Paar (z.B. a und alpha) bekannt?"}
    F2 -->|"Ja"| SS["Sinussatz anwenden (Bei SSW: 2. Loesung 180-beta pruefen!)"]
    F2 -->|"Nein (Winkelsumme)"| WS["3. Winkel ueber alpha+beta+gamma = 180 Grad, dann Sinussatz"]
```

> [!warning] Häufiger Prüfungsfehler: Der Zweideutige Fall (SSW) beim Sinussatz!
> Berechnet man mit dem Sinussatz einen Winkel $\beta$ aus $\sin\beta = k$, liefert der Taschenrechner mit $\arcsin(k)$ **nur den spitzen Winkel** $\beta_1 \in ]0^\circ; 90^\circ[$.
> Da $\sin(180^\circ - \beta_1) = \sin(\beta_1)$ gilt, muss **immer geprüft werden**, ob auch der stumpfe Winkel $\beta_2 = 180^\circ - \beta_1$ zulässig ist (d. h. $\alpha + \beta_2 < 180^\circ$)!

---

## 3. Additionstheoreme und trigonometrische Gleichungen

### 3.1 Additionstheoreme & Doppelwinkelformeln (stehen im Fundamentum!)
- $\sin(\alpha \pm \beta) = \sin\alpha\cos\beta \pm \cos\alpha\sin\beta$
- $\cos(\alpha \pm \beta) = \cos\alpha\cos\beta \mp \sin\alpha\sin\beta$
- **Doppelwinkel ($\alpha = \beta$):**
  - $\sin(2\alpha) = 2\sin\alpha\cos\alpha$
  - $\cos(2\alpha) = \cos^2\alpha - \sin^2\alpha = 2\cos^2\alpha - 1 = 1 - 2\sin^2\alpha$

### 3.2 Lösen trigonometrischer Gleichungen
Standardstrategien für Gleichungen im Intervall $[0; 2\pi[$:
1. **Grundform $\sin(u) = c$ (mit $|c| \le 1$):**
   Basislösung $u_1 = \arcsin(c)$, zweite Lösung $u_2 = \pi - u_1$. Alle Lösungen: $u_1 + 2k\pi$ und $u_2 + 2k\pi$ ($k \in \mathbb{Z}$).
2. **Grundform $\cos(u) = c$ (mit $|c| \le 1$):**
   Basislösung $u_1 = \arccos(c)$, zweite Lösung $u_2 = -u_1$ (bzw. $2\pi - u_1$). Alle Lösungen: $\pm u_1 + 2k\pi$ ($k \in \mathbb{Z}$).
3. **Gemischte Funktionen ($\sin$ und $\cos$):** Mit $\sin^2 x + \cos^2 x = 1$ auf **eine** Funktion umformen (führt oft auf eine quadratische Gleichung in $\sin x$ oder $\cos x$ via Substitution!) oder ausklammern (Satz vom Nullprodukt).

---

## 4. Planimetrie und Stereometrie

### 4.1 Planimetrie-Grundlagen
- **Ähnlichkeit & Strahlensätze:** Werden zwei von $Z$ ausgehende Strahlen von Parallelen $g \parallel h$ geschnitten, so verhalten sich:
  - *1. Strahlensatz:* Abschnitte auf einem Strahl wie entsprechende Abschnitte auf dem anderen Strahl.
  - *2. Strahlensatz:* Parallelenabschnitte wie die von $Z$ aus gemessenen Strahlenabschnitte!
  - *Skalierung ähnlicher Figuren (Streckfaktor $k$):* Längen $\propto k$, Flächen $\propto k^2$, Volumina $\propto k^3$.
- **Kreisgeometrie:**
  - **Satz des Thales:** Jeder Winkel über dem Durchmesser $AB$ auf dem Halbkreis ist $90^\circ$.
  - **Zentriwinkel–Peripheriewinkel-Satz:** Der Zentriwinkel (Mittelpunktswinkel) über einer Sehne ist doppelt so gross wie der Peripheriewinkel (Umfangswinkel) über demselben Bogen.
  - **Kreissektor** (Winkel $\varphi$ im Bogenmass): Bogenlänge $b = r \cdot \varphi$, Sektorfläche $A = \frac{1}{2} r^2 \varphi$.

### 4.2 Stereometrie-Formelsammlung (Körper)

| Körper | Volumen $V$ | Oberfläche $O$ / Mantelfläche $M$ |
|---|---|---|
| **Prisma** (Grundfläche $G$, Höhe $h$) | $V = G \cdot h$ | $O = 2G + M$ |
| **Pyramide** (Grundfläche $G$, Höhe $h$) | $V = \dfrac{1}{3} G \cdot h$ | $O = G + M$ |
| **Kreiszylinder** (Radius $r$, Höhe $h$) | $V = \pi r^2 h$ | $M = 2\pi r h$; $\quad O = 2\pi r^2 + 2\pi r h$ |
| **Kreiskegel** (Radius $r$, Höhe $h$, Mantellinie $s = \sqrt{r^2+h^2}$) | $V = \dfrac{1}{3}\pi r^2 h$ | $M = \pi r s$; $\quad O = \pi r^2 + \pi r s$ |
| **Kugel** (Radius $r$) | $V = \dfrac{4}{3}\pi r^3$ | $O = 4\pi r^2$ |

*(Merke: Alle «spitzen» Körper – Pyramide und Kegel – haben den Faktor $\frac{1}{3}$ im Volumen!)*

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Trigonometrische Gleichung mit Substitution
> **Aufgabe:** Bestimme alle Lösungen von $2\cos^2(x) + \sin(x) - 1 = 0$ im Intervall $[0; 2\pi[$.
>
> **Lösung:**
> 1. $\cos^2(x)$ mittels $\cos^2(x) = 1 - \sin^2(x)$ ersetzen:
>    $$2\big(1 - \sin^2(x)\big) + \sin(x) - 1 = 0 \iff -2\sin^2(x) + \sin(x) + 1 = 0 \iff 2\sin^2(x) - \sin(x) - 1 = 0$$
> 2. Substitution $u = \sin(x)$:
>    $$2u^2 - u - 1 = 0 \implies u_{1,2} = \frac{1 \pm \sqrt{1 + 8}}{4} = \frac{1 \pm 3}{4} \implies u_1 = 1, \quad u_2 = -\frac{1}{2}$$
> 3. Rücksubstitution auf $[0; 2\pi[$:
>    - $\sin(x) = 1 \implies x_1 = \frac{\pi}{2}$.
>    - $\sin(x) = -\frac{1}{2}$ (3. und 4. Quadrant, Referenzwinkel $\frac{\pi}{6}$):
>      $x_2 = \pi + \frac{\pi}{6} = \frac{7\pi}{6}$ und $x_3 = 2\pi - \frac{\pi}{6} = \frac{11\pi}{6}$.
> 4. **Lösungsmenge:** $\mathbb{L} = \left\{\frac{\pi}{2};\; \frac{7\pi}{6};\; \frac{11\pi}{6}\right\}$.

> [!example] Musterbeispiel 2: Allgemeines Dreieck (Zweideutiger Fall SSW)
> **Aufgabe:** In einem Dreieck sind $a = 6\,\text{cm}$, $b = 8\,\text{cm}$ und $\alpha = 40^\circ$ gegeben. Berechne alle möglichen Winkel $\beta$ und $\gamma$.
>
> **Lösung:**
> Mit dem Sinussatz:
> $$\frac{\sin\beta}{b} = \frac{\sin\alpha}{a} \implies \sin\beta = \frac{8 \cdot \sin(40^\circ)}{6} \approx 0.8571$$
> - **Lösung 1 (spitz):** $\beta_1 = \arcsin(0.8571) \approx 59.0^\circ \implies \gamma_1 = 180^\circ - 40^\circ - 59.0^\circ = 81.0^\circ$.
> - **Lösung 2 (stumpf):** $\beta_2 = 180^\circ - 59.0^\circ = 121.0^\circ$. Prüfung: $\alpha + \beta_2 = 40^\circ + 121.0^\circ = 161.0^\circ < 180^\circ$ $\implies$ **gültig!**
>   Dann ist $\gamma_2 = 180^\circ - 161.0^\circ = 19.0^\circ$.
> Es existieren also **zwei** verschiedene Dreiecke!

---

## Übungsaufgaben

> [!question] Aufgabe 1 (Trigonometrische Gleichung mit Doppelwinkel)
> Löse $\sin(2x) = \cos(x)$ exakt für $x \in [0; 2\pi[$.

> [!success]- Lösung anzeigen
> Doppelwinkelformel $\sin(2x) = 2\sin(x)\cos(x)$ einsetzen und alles auf eine Seite bringen (**nicht durch $\cos(x)$ dividieren**, sonst verliert man Lösungen!):
> $$2\sin(x)\cos(x) - \cos(x) = 0 \iff \cos(x)\big(2\sin(x) - 1\big) = 0$$
> Satz vom Nullprodukt:
> - $\cos(x) = 0 \implies x_1 = \frac{\pi}{2}, \; x_2 = \frac{3\pi}{2}$.
> - $2\sin(x) - 1 = 0 \iff \sin(x) = \frac{1}{2} \implies x_3 = \frac{\pi}{6}, \; x_4 = \frac{5\pi}{6}$.
>
> **Lösungsmenge:** $\mathbb{L} = \left\{\frac{\pi}{6};\; \frac{\pi}{2};\; \frac{5\pi}{6};\; \frac{3\pi}{2}\right\}$.

> [!question] Aufgabe 2 (Kosinussatz & Fläche)
> Ein Dreieck hat die Seitenlängen $a = 7\,\text{cm}$, $b = 9\,\text{cm}$ und $c = 12\,\text{cm}$. Berechne den grössten Innenwinkel und den Flächeninhalt.

> [!success]- Lösung anzeigen
> Der grösste Winkel liegt der längsten Seite $c = 12$ gegenüber ($\gamma$).
> Kosinussatz nach $\cos\gamma$ umstellen:
> $$\cos\gamma = \frac{a^2 + b^2 - c^2}{2ab} = \frac{49 + 81 - 144}{2 \cdot 7 \cdot 9} = \frac{-14}{126} = -\frac{1}{9} \implies \gamma = \arccos\!\left(-\frac{1}{9}\right) \approx 96.38^\circ$$
> Flächeninhalt:
> $$A = \frac{1}{2} a b \sin\gamma = \frac{1}{2} \cdot 7 \cdot 9 \cdot \sin(96.38^\circ) \approx 31.30\,\text{cm}^2$$

> [!question] Aufgabe 3 (Stereometrie – Kegel aus Kreissektor)
> Aus einem Halbkreis mit Radius $R = 10\,\text{cm}$ wird durch Zusammenkleben der geraden Kanten ein gerader Kreiskegel geformt. Berechne Radius $r$, Höhe $h$ und Volumen $V$ des Kegels.

> [!success]- Lösung anzeigen
> - Die Mantellinie des Kegels ist der Radius des Halbkreises: $s = R = 10\,\text{cm}$.
> - Der Grundkreisumfang des Kegels entspricht der Bogenlänge des Halbkreises:
>   $$2\pi r = \pi R \implies r = \frac{R}{2} = 5\,\text{cm}$$
> - Höhe mit Pythagoras: $h = \sqrt{s^2 - r^2} = \sqrt{100 - 25} = \sqrt{75} = 5\sqrt{3} \approx 8.66\,\text{cm}$.
> - Volumen: $V = \frac{1}{3}\pi r^2 h = \frac{1}{3}\pi \cdot 25 \cdot 5\sqrt{3} = \frac{125\sqrt{3}}{3}\pi \approx 226.7\,\text{cm}^3$.

> [!question] Aufgabe 4 (Ähnlichkeit & Skalierung)
> Eine Pyramide wird auf halber Höhe parallel zur Grundfläche abgeschnitten. Welchen Anteil am Gesamtvolumen hat die obere kleine Spitze, und welchen Anteil der untere Pyramidenstumpf?

> [!success]- Lösung anzeigen
> Die obere kleine Pyramide ist ähnlich zur grossen Pyramide mit dem Längen-Streckfaktor $k = \frac{1}{2}$.
> Da Volumina mit $k^3$ skalieren, hat die obere Spitze das Volumen:
> $$V_{\text{Spitze}} = k^3 \cdot V_{\text{ges}} = \left(\frac{1}{2}\right)^3 V_{\text{ges}} = \frac{1}{8} V_{\text{ges}} = 12.5\,\%$$
> Der untere Pyramidenstumpf umfasst folglich die restlichen $\frac{7}{8} = 87.5\,\%$ des Gesamtvolumens!

---

## Active Recall (Selbsttest)

#flashcards

**Warum darf man bei $\sin(2x) = \cos(x)$ nicht einfach beide Seiten durch $\cos(x)$ teilen?** :: Weil $\cos(x) = 0$ sein kann; durch Division würde man alle Lösungen mit $\cos(x) = 0$ ($x = \frac{\pi}{2}, \frac{3\pi}{2}$) verlieren. Korrekt ist Ausklammern!
**Wie rechnet man $\frac{5\pi}{6}$ ins Gradmass um?** :: $\frac{5\pi}{6} \cdot \frac{180^\circ}{\pi} = 5 \cdot 30^\circ = 150^\circ$.
**Wann verwendet man im allgemeinen Dreieck den Kosinussatz statt des Sinussatzes?** :: Wenn alle drei Seiten (SSS) oder zwei Seiten und der eingeschlossene Winkel (SWS) gegeben sind (kein gegenüberliegendes Paar bekannt).
**Was besagt der Satz des Thales?** :: Liegt der Punkt $C$ eines Dreiecks $ABC$ auf dem Halbkreis über dem Durchmesser $AB$, so ist der Winkel bei $C$ ein rechter Winkel ($90^\circ$).
**Wie ändern sich Oberfläche und Volumen einer Kugel, wenn man ihren Radius verdreifacht?** :: Die Oberfläche verneunfacht sich ($k^2 = 3^2 = 9$), das Volumen versiebenundzwanzigfacht sich ($k^3 = 3^3 = 27$).
**Wie lautet $\sin(2\alpha)$ gemäss Doppelwinkelformel?** :: $\sin(2\alpha) = 2\sin(\alpha)\cos(\alpha)$.

---

## Vernetzungen

- **Innerhalb der Mathematik:**
  - Rückbezug: [[02_Funktionen_und_Funktionsklassen]] (trigonometrische Funktionen im Bogenmass), [[04_Integralrechnung_und_Flaechen]] (Herleitung von Kegel- und Kugelvolumen durch Rotation), [[05_Vektorgeometrie_im_Raum]] (Skalarprodukt als Verallgemeinerung des Kosinussatzes).
- **Interdisziplinär:**
  - Physik: [[01_Kinematik_und_Dynamik_Mechanik]] (Kräftezerlegung an der schiefen Ebene mit $\sin/\cos$), [[06_Schwingungen_Wellen_und_Akustik]] (Additionstheoreme bei Interferenz und Schwebungen von Wellen).
  - Überblick: [[00_MOC_Mathematik]] | [[04_Vernetzung_Interdisziplinaer]]

---

# 07 Stochastik, Kombinatorik und Wahrscheinlichkeit

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP09_Mathematik_Vektorgeometrie_und_Stochastik|EP09: 3D-Vektorgeometrie & Stochastik]]
> ![[EP09_Mathematik_Vektorgeometrie_und_Stochastik.mp3]]

> [!abstract] 🖼️ Visuelle Übersicht: Binomial- & Standardnormalverteilung
> ![[Grafik_Mathe_Binomial_Normalverteilung.png]]

⬅️ [[06_Trigonometrie_und_Geometrie|06 Trigonometrie & Geometrie]] | 🏠 [[00_HOME_Passerelle_2027|Dashboard]] | 📐 [[00_MOC_Mathematik|MOC Mathematik]] | ➡️ [[08_Folgen_Reihen_und_Wachstum|08 Folgen, Reihen & Wachstum]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Bekannt aus der TALS:** In der Technischen BM wird Stochastik (wenn überhaupt) nur als beschreibende Statistik oder elementares Baumdiagramm behandelt.
> **Neu an der Passerelle (SEHR HOHER GAP):** Die gymnasiale Stochastik ist ein fester Prüfungsbestandteil (oft 20–25 % der schriftlichen Prüfung!). Du lernst das komplette Urnenmodell der **Kombinatorik**, die Axiome der Wahrscheinlichkeit, **Vierfeldertafeln**, **bedingte Wahrscheinlichkeit & Satz von Bayes**, **Zufallsvariablen** ($E(X), \text{Var}(X), \sigma$), die **Binomialverteilung** sowie Grundlagen der **Normalverteilung** und die Grundidee von **Hypothesentests**.

---

## Lernziele (SMK-Richtlinien)

- [ ] Ich kann kombinatorische Zählprobleme (Permutation, Variation, Kombination – jeweils mit/ohne Wiederholung) sicher unterscheiden und berechnen.
- [ ] Ich beherrsche die Laplace-Wahrscheinlichkeit, Mengenalgebra ($A \cup B, A \cap B, \bar{A}$), Additionssatz und Gegenereignis.
- [ ] Ich kann mehrstufige Zufallsexperimente mit Baumdiagrammen (Pfadregeln) und Vierfeldertafeln modellieren.
- [ ] Ich verstehe bedingte Wahrscheinlichkeiten $P(A \mid B)$, stochastische Unabhängigkeit und kann den Satz von Bayes (z. B. bei medizinischen Tests) anwenden.
- [ ] Ich kann für diskrete Zufallsvariablen $X$ die Wahrscheinlichkeitsverteilung, den Erwartungswert $E(X)$, die Varianz $\text{Var}(X)$ und die Standardabweichung $\sigma$ berechnen.
- [ ] Ich kann Bernoulli-Ketten erkennen und Wahrscheinlichkeiten mit der Binomialverteilung $B(n, p)$ (inkl. kumulierter Werte und mindestens-Aufgaben) berechnen.
- [ ] Ich kenne die Eigenschaften der Normalverteilung (Standardisierung $z$-Wert, $\sigma$-Regeln) und die Grundidee eines Hypothesentests (Nullhypothese, Signifikanzniveau, Fehler 1./2. Art).

---

## 1. Kombinatorik (Das Urnenmodell)

Bei der Auswahl von $k$ Elementen aus $n$ unterscheidbaren Elementen stellen wir immer **zwei Entscheidungsfragen**:
1. **Spielt die Reihenfolge eine Rolle?** (Ja $\to$ Variation/Permutation; Nein $\to$ Kombination)
2. **Ist Wiederholung (Zurücklegen) erlaubt?** (Ja / Nein)

```mermaid
flowchart TD
    K["k Elemente aus n waehlen"] --> R{"Spielt die Reihenfolge eine Rolle?"}
    R -->|"Ja (geordnet)"| W1{"Mit Wiederholung?"}
    W1 -->|"Ja"| VW["Variation mit Wdh: n^k"]
    W1 -->|"Nein"| VOW{"k = n?"}
    VOW -->|"Ja"| P["Permutation: n!"]
    VOW -->|"Nein"| V["Variation ohne Wdh: n! / (n-k)!"]
    R -->|"Nein (ungeordnet)"| W2{"Mit Wiederholung?"}
    W2 -->|"Nein"| KO["Kombination ohne Wdh: (n ueber k)"]
    W2 -->|"Ja"| KM["Kombination mit Wdh: (n+k-1 ueber k)"]
```

### Übersicht der Kombinatorik-Formeln

| Fall | Reihenfolge wichtig? | Mit Wiederholung? | Formel | Typisches Beispiel |
|---|---|---|---|---|
| **Permutation ohne Wdh.** | Ja ($k = n$) | Nein | $n! = n \cdot (n-1) \cdots 1$ | $5$ Bücher ins Regal stellen: $5! = 120$ |
| **Permutation mit Wdh.** | Ja ($k = n$) | Ja (Gruppen $k_1, \dots, k_m$) | $\dfrac{n!}{k_1! \cdot k_2! \cdots k_m!}$ | Anagramme von «MISSISSIPPI» |
| **Variation ohne Wdh.** | Ja ($k \le n$) | Nein | $\dfrac{n!}{(n - k)!}$ | Podestplätze (Gold/Silber/Bronze) aus $10$ Läufern |
| **Variation mit Wdh.** | Ja | Ja | $n^k$ | 4-stelliger PIN-Code ($0$–$9$): $10^4$ |
| **Kombination ohne Wdh.** | Nein | Nein | $\dbinom{n}{k} = \dfrac{n!}{k!(n-k)!}$ | Schweizer Zahlenlotto «6 aus 42»: $\binom{42}{6}$ |
| **Kombination mit Wdh.** | Nein | Ja | $\dbinom{n + k - 1}{k}$ | 3 Kugeln Eis aus 5 Sorten wählen |

*(Konvention: $0! = 1$ und $\binom{n}{0} = \binom{n}{n} = 1$.)*

---

## 2. Wahrscheinlichkeitsrechnung, Bedingung & Satz von Bayes

### 2.1 Grundregeln (Kolmogorow & Laplace)
- **Laplace-Experiment** (alle Ergebnisse gleich wahrscheinlich): $P(A) = \dfrac{\text{Anzahl günstiger Ergebnisse}}{\text{Anzahl möglicher Ergebnisse}} = \dfrac{|A|}{|\Omega|}$.
- **Gegenereignis (extrem wichtig bei «mindestens einmal»!):** $P(\bar{A}) = 1 - P(A)$.
- **Allgemeiner Additionssatz:** $P(A \cup B) = P(A) + P(B) - P(A \cap B)$. (Für disjunkte Ereignisse mit $A \cap B = \emptyset$ entfällt der letzte Term.)
- **Pfadregeln am Baumdiagramm:**
  1. *Produktregel:* Die Wahrscheinlichkeit eines Pfades ist das Produkt seiner Teilwahrscheinlichkeiten.
  2. *Summenregel:* Die Wahrscheinlichkeit eines Ereignisses ist die Summe aller zugehörigen Pfadwahrscheinlichkeiten.

### 2.2 Bedingte Wahrscheinlichkeit, Unabhängigkeit und Satz von Bayes

> [!info] Bedingte Wahrscheinlichkeit & Unabhängigkeit
> Die **bedingte Wahrscheinlichkeit** von $A$ unter der Bedingung, dass $B$ bereits eingetreten ist ($P(B) > 0$), lautet:
> $$P_B(A) = P(A \mid B) = \frac{P(A \cap B)}{P(B)}$$
> Zwei Ereignisse $A$ und $B$ heissen **stochastisch unabhängig**, wenn das Eintreten von $B$ die Wahrscheinlichkeit von $A$ nicht verändert:
> $$P(A \mid B) = P(A) \iff P(A \cap B) = P(A) \cdot P(B)$$

> [!info] Satz der totalen Wahrscheinlichkeit & Satz von Bayes
> Zerlegen $B$ und $\bar{B}$ den Ergebnisraum, gilt:
> $$P(A) = P(B) \cdot P(A \mid B) + P(\bar{B}) \cdot P(A \mid \bar{B})$$
> **Satz von Bayes** («Umkehrung der Bedingung»):
> $$P(B \mid A) = \frac{P(A \cap B)}{P(A)} = \frac{P(B) \cdot P(A \mid B)}{P(B) \cdot P(A \mid B) + P(\bar{B}) \cdot P(A \mid \bar{B})}$$

*Praxistipp:* Zeichne bei Bayes-Aufgaben immer eine **Vierfeldertafel** (oder einen umgekehrten Baum)! Damit kannst du $P(B \mid A) = \frac{P(A \cap B)}{P(A)}$ fehlerfrei ablesen, ohne die Formel auswendig zu verwechseln.

---

## 3. Zufallsvariablen und Binomialverteilung

### 3.1 Diskrete Zufallsvariable $X$
Eine Zufallsvariable $X$ ordnet jedem Ergebnis eine reelle Zahl $x_i$ zu (z. B. Gewinn in CHF oder Anzahl Treffer).
- **Erwartungswert (Mittelwert auf lange Sicht):** $\mu = E(X) = \sum_{i} x_i \cdot P(X = x_i)$.
  *(Ein Glücksspiel ist **fair**, wenn $E(\text{Reingewinn}) = 0$!)*
- **Varianz:** $\text{Var}(X) = \sigma^2 = \sum_{i} (x_i - \mu)^2 \cdot P(X = x_i) = E(X^2) - \big(E(X)\big)^2$.
- **Standardabweichung:** $\sigma = \sqrt{\text{Var}(X)}$ (hat dieselbe Einheit wie $X$).

### 3.2 Bernoulli-Kette und Binomialverteilung $B(n, p)$
Eine **Bernoulli-Kette der Länge $n$** liegt vor, wenn ein Zufallsexperiment mit genau **zwei Ausgängen** (Treffer mit Wahrscheinlichkeit $p$, Niete mit $q = 1 - p$) genau $n$-mal **unabhängig** wiederholt wird ($p$ bleibt konstant, z. B. Ziehen *mit* Zurücklegen).

> [!info] Formel der Binomialverteilung ($X \sim B(n, p)$)
> Die Wahrscheinlichkeit für genau $k$ Treffer ($k \in \{0, 1, \dots, n\}$) beträgt:
> $$P(X = k) = \binom{n}{k} \cdot p^k \cdot (1 - p)^{n - k}$$
> **Kenngrössen:**
> - **Erwartungswert:** $\mu = E(X) = n \cdot p$
> - **Varianz:** $\text{Var}(X) = n \cdot p \cdot (1 - p)$
> - **Standardabweichung:** $\sigma = \sqrt{n \cdot p \cdot (1 - p)}$

> [!warning] Häufige Prüfungsfehler bei der Binomialverteilung
> - **«Mindestens $k$» vs. «Höchstens $k$»:**
>   - «Höchstens $k$»: $P(X \le k) = P(X=0) + \dots + P(X=k)$.
>   - «Mindestens $k$»: $P(X \ge k) = 1 - P(X \le k - 1)$ (ACHTUNG: $k - 1$, nicht $k$!).
>   - «Mehr als $k$»: $P(X > k) = 1 - P(X \le k)$.
> - **Ziehen ohne Zurücklegen:** Bei kleiner Grundgesamtheit ändert sich $p$ bei jedem Zug $\implies$ **keine** Binomialverteilung (sondern hypergeometrische Verteilung / Baumdiagramm)!

---

## 4. Grundlagen der Normalverteilung & Hypothesentest-Idee

### 4.1 Normalverteilung $N(\mu, \sigma^2)$
Viele stetige Messgrössen in Natur und Technik (Körpergrösse, Messfehler, Abfüllmengen) folgen der **Gaussschen Glockenkurve** mit Erwartungswert $\mu$ (Symmetrieachse & Maximum) und Standardabweichung $\sigma$ (Wendepunkte bei $\mu \pm \sigma$).
Die Wahrscheinlichkeit entspricht der **Fläche unter der Dichtekurve**:
- **$\sigma$-Umgebungen (Faustregeln):**
  - $P(\mu - \sigma \le X \le \mu + \sigma) \approx 68.3\,\%$
  - $P(\mu - 2\sigma \le X \le \mu + 2\sigma) \approx 95.4\,\%$
  - $P(\mu - 3\sigma \le X \le \mu + 3\sigma) \approx 99.7\,\%$
- **Standardisierung ($z$-Transformation):** Um Tabellen der Standardnormalverteilung $\Phi(z)$ (mit $\mu = 0, \sigma = 1$) zu nutzen, rechnet man um:
  $$Z = \frac{X - \mu}{\sigma} \implies P(X \le a) = \Phi\!\left(\frac{a - \mu}{\sigma}\right)$$
- **Approximation von $B(n, p)$ durch $N(\mu, \sigma^2)$ (Moivre-Laplace):** Für $\sigma = \sqrt{np(1-p)} > 3$ lässt sich die Binomialverteilung gut durch eine Normalverteilung annähern (mit Stetigkeitskorrektur $\pm 0.5$).

### 4.2 Grundidee eines statistischen Hypothesentests
Um eine Behauptung über eine unbekannte Wahrscheinlichkeit $p$ anhand einer Stichprobe zu prüfen:
1. **Nullhypothese $H_0$** (z. B. $p = p_0$) und **Alternativhypothese $H_1$** (z. B. $p > p_0$, rechtsseitig) formulieren.
2. **Signifikanzniveau $\alpha$** festlegen (typisch $\alpha = 5\,\%$ oder $1\,\%$).
3. **Verwerfungsbereich (kritischer Bereich) $K$** so bestimmen, dass unter $H_0$ gilt: $P_{H_0}(X \in K) \le \alpha$.
4. **Entscheidung:** Fällt das Stichprobenergebnis in $K$, wird $H_0$ verworfen (signifikantes Ergebnis).
   - **Fehler 1. Art ($\alpha$-Fehler):** $H_0$ wird fälschlicherweise verworfen, obwohl $H_0$ wahr ist.
   - **Fehler 2. Art ($\beta$-Fehler):** $H_0$ wird fälschlicherweise beibehalten, obwohl $H_1$ wahr ist.

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Satz von Bayes (Medizinischer Test)
> **Aufgabe:** Eine Krankheit tritt in einer Bevölkerung mit der Häufigkeit $1\,\%$ auf ($P(K) = 0.01$). Ein Test erkennt Kranke zu $98\,\%$ richtig ($P(T^+ \mid K) = 0.98$, Sensitivität) und Gesunde zu $95\,\%$ richtig ($P(T^- \mid \bar{K}) = 0.95$, Spezifität).
> Wie gross ist die Wahrscheinlichkeit, dass eine positiv getestete Person tatsächlich krank ist?
>
> **Lösung:**
> Vierfeldertafel aufstellen:
> - $P(K \cap T^+) = 0.01 \cdot 0.98 = 0.0098$
> - $P(K \cap T^-) = 0.01 \cdot 0.02 = 0.0002$
> - $P(\bar{K} \cap T^-) = 0.99 \cdot 0.95 = 0.9405$
> - $P(\bar{K} \cap T^+) = 0.99 \cdot 0.05 = 0.0495$ (Falsch-Positive!)
> - Totale Wahrscheinlichkeit für positiven Test: $P(T^+) = 0.0098 + 0.0495 = 0.0593$.
>
> Mit Satz von Bayes:
> $$P(K \mid T^+) = \frac{P(K \cap T^+)}{P(T^+)} = \frac{0.0098}{0.0593} \approx 0.1653 = 16.53\,\%$$
> *(Überraschende Intuition: Obwohl der Test sehr genau wirkt, sind bei einer seltenen Krankheit über 83 % der positiven Ergebnisse Fehlalarme!)*

> [!example] Musterbeispiel 2: Binomialverteilung & «Mindestens-n»-Aufgabe (3M-Aufgabe)
> **Aufgabe:** Ein fairer Würfel wird geworfen (Treffer = «Sechs», $p = \frac{1}{6}$).
> a) Wie gross ist die Wahrscheinlichkeit, bei $10$ Würfen genau $2$-mal eine Sechs zu werfen?
> b) Wie oft muss man mindestens würfeln, damit mit mindestens $95\,\%$ Wahrscheinlichkeit mindestens eine Sechs fällt?
>
> **Lösung:**
> a) $X \sim B\!\left(10; \frac{1}{6}\right)$:
>    $$P(X = 2) = \binom{10}{2} \left(\frac{1}{6}\right)^2 \left(\frac{5}{6}\right)^8 = 45 \cdot \frac{1}{36} \cdot 0.23257 \approx 0.2907 = 29.07\,\%$$
> b) Gegenereignis: $P(X \ge 1) = 1 - P(X = 0) = 1 - \left(\frac{5}{6}\right)^n \ge 0.95$.
>    $$\left(\frac{5}{6}\right)^n \le 0.05 \quad \Big| \; \ln(\dots)$$
>    $$n \cdot \ln\!\left(\frac{5}{6}\right) \le \ln(0.05)$$
>    Da $\ln\!\left(\frac{5}{6}\right) < 0$ ist, **dreht sich beim Dividieren das Ungleichheitszeichen um**:
>    $$n \ge \frac{\ln(0.05)}{\ln(5/6)} \approx 16.43 \implies n_{\min} = 17 \text{ Würfe!}$$

---

## Übungsaufgaben

> [!question] Aufgabe 1 (Kombinatorik)
> In einer Klasse mit $12$ Schülerinnen und $8$ Schülern soll ein $4$-köpfiges Organisationskomitee gewählt werden.
> a) Wie viele verschiedene Komitees sind insgesamt möglich?
> b) Wie viele Komitees bestehen aus genau $2$ Schülerinnen und $2$ Schülern?
> c) Wie gross ist die Wahrscheinlichkeit (bei zufälliger Wahl), dass im Komitee mindestens eine Schülerin ist?

> [!success]- Lösung anzeigen
> a) Ungeordnete Auswahl ohne Wiederholung aus $20$ Personen:
>    $\binom{20}{4} = \frac{20 \cdot 19 \cdot 18 \cdot 17}{4 \cdot 3 \cdot 2 \cdot 1} = 4845$.
> b) Produktprinzip: $\binom{12}{2} \cdot \binom{8}{2} = 66 \cdot 28 = 1848$.
> c) Gegenereignis «keine Schülerin» (nur Schüler):
>    $P(\text{mind. 1 Schülerin}) = 1 - \frac{\binom{8}{4}}{\binom{20}{4}} = 1 - \frac{70}{4845} = 1 - 0.01445 \approx 98.56\,\%$.

> [!question] Aufgabe 2 (Erwartungswert & Faires Spiel)
> Ein Glücksrad hat $10$ gleich grosse Sektoren: $5$ rote, $3$ blaue und $2$ goldene. Der Einsatz pro Dreh beträgt $5\,\text{CHF}$. Bei Rot erhält man nichts, bei Blau $5\,\text{CHF}$ und bei Gold $15\,\text{CHF}$ ausbezahlt. Berechne den Erwartungswert und die Standardabweichung des **Reingewinns** $X$. Ist das Spiel fair?

> [!success]- Lösung anzeigen
> Reingewinn $X = \text{Auszahlung} - \text{Einsatz}$:
> - Rot ($p = 0.5$): $x_1 = -5\,\text{CHF}$
> - Blau ($p = 0.3$): $x_2 = 0\,\text{CHF}$
> - Gold ($p = 0.2$): $x_3 = +10\,\text{CHF}$
>
> **Erwartungswert:** $E(X) = (-5)\cdot 0.5 + 0\cdot 0.3 + 10\cdot 0.2 = -2.5 + 0 + 2.0 = -0.50\,\text{CHF}$.
> Da $E(X) \neq 0$, ist das Spiel **nicht fair** (man verliert im Schnitt $50\,\text{Rp.}$ pro Dreh).
>
> **Varianz & Standardabweichung:**
> $$\text{Var}(X) = (-5 - (-0.5))^2\cdot 0.5 + (0 - (-0.5))^2\cdot 0.3 + (10 - (-0.5))^2\cdot 0.2$$
> $$= 20.25\cdot 0.5 + 0.25\cdot 0.3 + 110.25\cdot 0.2 = 10.125 + 0.075 + 22.05 = 32.25\,\text{CHF}^2$$
> $$\sigma = \sqrt{32.25} \approx 5.68\,\text{CHF}$$

> [!question] Aufgabe 3 (Stochastische Unabhängigkeit)
> In einer Schule spielen $60\,\%$ der Jugendlichen Fussball ($F$), $30\,\%$ spielen ein Instrument ($I$), und $18\,\%$ machen beides. Prüfe, ob die Ereignisse $F$ und $I$ stochastisch unabhängig sind.

> [!success]- Lösung anzeigen
> Gegeben: $P(F) = 0.6$, $P(I) = 0.3$, $P(F \cap I) = 0.18$.
> Prüfung der Unabhängigkeitsbedingung $P(F \cap I) \stackrel{?}{=} P(F) \cdot P(I)$:
> $$P(F) \cdot P(I) = 0.6 \cdot 0.3 = 0.18 = P(F \cap I)$$
> Ja, die Ereignisse $F$ und $I$ sind **stochastisch unabhängig**!

> [!question] Aufgabe 4 (Normalverteilung & Standardisierung)
> Die Abfüllmenge von Kaffeepackungen sei normalverteilt mit $\mu = 500\,\text{g}$ und $\sigma = 4\,\text{g}$.
> a) In welchem symmetrischen Intervall um $\mu$ liegen etwa $95.4\,\%$ aller Packungen?
> b) Berechne den $z$-Wert für eine Packung mit $494\,\text{g}$ und interpretiere ihn.

> [!success]- Lösung anzeigen
> a) Die $95.4\,\%$-Umgebung ist das $2\sigma$-Intervall:
>    $[\mu - 2\sigma;\; \mu + 2\sigma] = [500 - 8;\; 500 + 8] = [492\,\text{g};\; 508\,\text{g}]$.
> b) $z = \frac{494 - 500}{4} = \frac{-6}{4} = -1.5$.
>    Die Packung liegt genau $1.5$ Standardabweichungen unter dem Mittelwert. (Aus der $\Phi$-Tabelle: $\Phi(-1.5) = 1 - \Phi(1.5) \approx 1 - 0.9332 = 6.68\,\%$ der Packungen wiegen höchstens $494\,\text{g}$.)

---

## Active Recall (Selbsttest)

#flashcards

**Wann verwendet man die Variation und wann die Kombination?** :: Variation, wenn die **Reihenfolge** eine Rolle spielt (z. B. Podestplätze, PIN); Kombination, wenn die Reihenfolge **egal** ist (z. B. Lotto, Komitee).
**Warum dreht sich bei der 3M-Aufgabe $\left(\frac{5}{6}\right)^n \le 0.05$ nach dem Logarithmieren das Ungleichheitszeichen um?** :: Weil $\ln(5/6) < 0$ ist (der Logarithmus jeder Zahl zwischen $0$ und $1$ ist negativ), und Division durch eine negative Zahl kehrt das Relationszeichen um.
**Wann sind zwei Ereignisse $A$ und $B$ stochastisch unabhängig?** :: Genau dann, wenn $P(A \cap B) = P(A) \cdot P(B)$ gilt (äquivalent: $P(A \mid B) = P(A)$).
**Welche zwei Voraussetzungen müssen für eine Binomialverteilung $B(n, p)$ erfüllt sein?** :: (1) Genau zwei mögliche Ausgänge pro Versuch (Treffer/Niete) und (2) die $n$ Versuche sind unabhängig mit konstanter Trefferwahrscheinlichkeit $p$.
**Wie lauten Erwartungswert und Standardabweichung einer binomialverteilten Zufallsvariable $X \sim B(n, p)$?** :: $E(X) = n \cdot p$ und $\sigma = \sqrt{n \cdot p \cdot (1 - p)}$.
**Was ist ein Fehler 1. Art bei einem Hypothesentest?** :: Das fälschliche Verwerfen der Nullhypothese $H_0$, obwohl $H_0$ in Wirklichkeit wahr ist (Wahrscheinlichkeit wird durch das Signifikanzniveau $\alpha$ begrenzt).

---

## Vernetzungen

- **Innerhalb der Mathematik:**
  - Rückbezug: [[01_Algebra_Gleichungen_und_Grundlagen]] (Logarithmus-Ungleichungen für 3M-Aufgaben), [[04_Integralrechnung_und_Flaechen]] (Wahrscheinlichkeit bei stetigen Verteilungen als Integral unter der Dichtekurve).
- **Interdisziplinär:**
  - Biologie: [[04_Klassische_Genetik_Meiose_und_Gentechnik]] (Mendelsche Erbregeln als Binomial-/Laplace-Modelle, Stammbaumanalyse mit bedingten Wahrscheinlichkeiten), [[08_Evolutionsbiologie_und_Artbildung]] (Hardy-Weinberg-Gleichgewicht $p^2 + 2pq + q^2 = 1$).
  - Physik: [[08_Atom_Kernphysik_und_Radioaktivitaet]] (radioaktiver Zerfall als stochastischer Prozess).
  - Überblick: [[00_MOC_Mathematik]] | [[04_Vernetzung_Interdisziplinaer]]

---

# 08 Folgen, Reihen und Wachstum

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP08_Mathematik_Analysis_Differential_und_Integral|EP08: Analysis – Ableiten & Integrieren]]
> ![[EP08_Mathematik_Analysis_Differential_und_Integral.mp3]]

> [!abstract] 🖼️ Die 4 Wachstumsmodelle (Linear, Exponentiell, Beschränkt, Logistisch)
> ![[Grafik_Mathe_Trigonometrie_Wachstum.png]]

⬅️ [[07_Stochastik_Kombinatorik_und_Wahrscheinlichkeit|07 Stochastik]] | 🏠 [[00_HOME_Passerelle_2027|Dashboard]] | 📐 [[00_MOC_Mathematik|MOC Mathematik]] | 📝 [[01_Probetest_Mathematik_Schriftlich_und_Muendlich|Probetest Mathematik]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Bekannt aus der TALS:** Einfache Zinseszinsrechnung ($K_n = K_0 \cdot q^n$) und lineares/exponentielles Wachstum sind teilweise bekannt.
> **Neu / vertieft an der Passerelle (HOHER GAP):** Formale Theorie von **expliziten und rekursiven Zahlenfolgen**, **arithmetischen und geometrischen Reihen** (Summenformeln inkl. **unendlicher geometrischer Reihen** und deren Konvergenzbedingung $|q| < 1$), **Grenzwerte von Folgen** ($\lim_{n\to\infty} a_n$), **Rentenrechnung** (Vor- und Nachschüssigkeit via geometrischer Reihe) sowie **beschränktes und logistisches Wachstum** inkl. Differentialgleichungen.

---

## Lernziele (SMK-Richtlinien)

- [ ] Ich kann Zahlenfolgen explizit ($a_n = f(n)$) und rekursiv ($a_{n+1} = g(a_n)$) darstellen und ineinander überführen.
- [ ] Ich kenne arithmetische und geometrische Folgen sowie die zugehörigen Partialsumme-Formeln (arithmetische und geometrische Reihen).
- [ ] Ich kann Grenzwerte von Folgen berechnen und die Konvergenz unendlicher geometrischer Reihen ($|q| < 1$) beurteilen und anwenden (z. B. periodische Dezimalzahlen, geometrische Figuren).
- [ ] Ich kann finanzmathematische Probleme (Zinseszins, unterjährige Verzinsung, stetige Verzinsung, Rentenrechnung / Sparpläne / Darlehen) mit Hilfe geometrischer Reihen lösen.
- [ ] Ich kann die vier zentralen Wachstumsmodelle (linear, exponentiell, beschränkt, logistisch) anhand ihrer Funktionsgleichung, Differentialgleichung und ihres Kurvenverlaufs unterscheiden und anwenden.

---

## 1. Zahlenfolgen und ihre Grenzwerte

Eine **Zahlenfolge** $(a_n)_{n \in \mathbb{N}}$ ist eine Funktion, die jeder natürlichen Zahl $n \in \{1, 2, 3, \dots\}$ (manchmal ab $n = 0$) eine reelle Zahl $a_n$ zuordnet.
- **Explizite Darstellung:** $a_n$ wird direkt aus $n$ berechnet (z. B. $a_n = 3n - 1$).
- **Rekursive Darstellung:** Startwert $a_1$ und Vorschrift für $a_{n+1}$ aus dem Vorgänger $a_n$ (z. B. $a_1 = 2, \; a_{n+1} = a_n + 3$).

### 1.1 Arithmetische und geometrische Folgen & Reihen

Eine **Reihe** $s_n = \sum_{k=1}^{n} a_k = a_1 + a_2 + \dots + a_n$ ist die Summe der ersten $n$ Folgenglieder (Partialsumme).

| Eigenschaft | Arithmetische Folge (AF) | Geometrische Folge (GF) |
|---|---|---|
| **Merkmal** | Konstante **Differenz** $d = a_{n+1} - a_n$ | Konstanter **Quotient** $q = \dfrac{a_{n+1}}{a_n}$ ($q \neq 0$) |
| **Rekursiv** | $a_{n+1} = a_n + d$ | $a_{n+1} = a_n \cdot q$ |
| **Explizit** | $a_n = a_1 + (n - 1) \cdot d$ | $a_n = a_1 \cdot q^{n - 1}$ |
| **Reihe $s_n$ (Summe)** | $s_n = \dfrac{n}{2} (a_1 + a_n) = \dfrac{n}{2}\big(2a_1 + (n-1)d\big)$ | $s_n = a_1 \cdot \dfrac{q^n - 1}{q - 1} = a_1 \cdot \dfrac{1 - q^n}{1 - q} \quad (q \neq 1)$ |
| **Unendliche Reihe $s_\infty$** | Divergiert immer (ausser $a_1 = d = 0$) | **Konvergiert genau für $|q| < 1$:** $s_\infty = \dfrac{a_1}{1 - q}$ |

### 1.2 Grenzwerte von Folgen
Eine Folge $(a_n)$ **konvergiert** gegen den Grenzwert $g$ ($\lim_{n \to \infty} a_n = g$), wenn ab einem bestimmten Index fast alle Folgenglieder beliebig nahe an $g$ liegen. Sonst heisst sie **divergent**.
- **Standard-Nullfolgen:** $\lim_{n\to\infty} \frac{1}{n^k} = 0$ ($k > 0$), $\lim_{n\to\infty} q^n = 0$ für $|q| < 1$.
- **Trick für Brüche aus Polynomen in $n$:** Zähler und Nenner durch die **höchste Potenz von $n$ im Nenner** kürzen!
- **Eulersche Zahl $e$:** $\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e \approx 2.71828$.

---

## 2. Finanzmathematik als Anwendung geometrischer Reihen

- **Zinseszinsformel:** Ein Startkapital $K_0$ wächst bei jährlichem Zinssatz $p$ (Zinsfaktor $q = 1 + p$, z. B. $p = 3\,\% = 0.03 \Rightarrow q = 1.03$) nach $n$ Jahren auf:
  $$K_n = K_0 \cdot q^n$$
- **Rentenrechnung (regelmässige jährliche Einzahlung $R$ über $n$ Jahre):**
  - **Nachschüssig** (Einzahlung am *Ende* jedes Jahres; letzte Rate wird $0$-mal verzinst):
    $$K_n^{\text{nach}} = R + Rq + Rq^2 + \dots + Rq^{n-1} = R \cdot \frac{q^n - 1}{q - 1}$$
  - **Vorschüssig** (Einzahlung am *Anfang* jedes Jahres; jede Rate wird ein Jahr länger verzinst):
    $$K_n^{\text{vor}} = R \cdot q \cdot \frac{q^n - 1}{q - 1}$$
- **Kredit / Darlehen (Annuitätentilgung):** Eine Schuld $K_0$ wird mit jährlich nachschüssigen Raten $R$ in $n$ Jahren auf $0$ abbezahlt:
  $$K_0 \cdot q^n = R \cdot \frac{q^n - 1}{q - 1}$$
  *(Die aufgezinste Schuld muss gleich dem Endwert aller Einzahlungen sein!)*

---

## 3. Die vier Wachstumsmodelle

```mermaid
flowchart LR
    W["Wachstumsmodelle"] --> L["Linear: f'(t) = const"]
    W --> E["Exponentiell: f'(t) = k * f(t)"]
    W --> B["Beschraenkt: f'(t) = k * (S - f(t))"]
    W --> Log["Logistisch: f'(t) = k * f(t) * (S - f(t))"]
```

| Modell | Funktionsgleichung $f(t)$ | Differentialgleichung (Änderungsrate) | Charakteristik & Beispiel |
|---|---|---|---|
| **Linear** | $f(t) = f_0 + m \cdot t$ | $f'(t) = m$ | Konstante Zunahme pro Zeiteinheit (z. B. regelmässiges Sparen ohne Zins). |
| **Exponentiell** | $f(t) = f_0 \cdot e^{kt} = f_0 \cdot a^t$ | $f'(t) = k \cdot f(t)$ | Änderungsrate proportional zum **aktuellen Bestand** ($k > 0$: Wachstum, $k < 0$: Zerfall). Halbwerts-/Verdopplungszeit $T = \frac{\ln 2}{|k|}$. |
| **Beschränkt** | $f(t) = S - (S - f_0) \cdot e^{-kt}$ | $f'(t) = k \cdot (S - f(t))$ | Änderungsrate proportional zum **Sättigungsmanko** $S - f(t)$ ($S$: Schranke). Startet steil, flacht asymptotisch gegen $S$ ab (z. B. Abkühlung von Kaffee, Kondensatoraufladung). |
| **Logistisch** | $f(t) = \dfrac{S}{1 + c \cdot e^{-kSt}}$ mit $c = \dfrac{S - f_0}{f_0}$ | $f'(t) = k \cdot f(t) \cdot (S - f(t))$ | Kombiniert exponentielles Wachstum (am Anfang) und Sättigung (am Ende): **S-Kurve**! Maximale Wachstumsgeschwindigkeit am Wendepunkt bei **genau der halben Schranke** $f(t_W) = \frac{S}{2}$ (z. B. Populationen, Epidemien). |

> [!warning] Häufige Prüfungsfehler bei Folgen, Reihen & Wachstum
> - **Index-Verschiebung bei der geometrischen Reihe:** Die Formel $s_n = a_1 \frac{q^n - 1}{q - 1}$ gilt für **genau $n$ Summanden**, beginnend bei $a_1$! Beginnt eine Summe bei $k = 0$ bis $k = n$ (wie $\sum_{k=0}^n q^k$), hat sie **$n + 1$ Summanden**!
> - **Verwechslung von vor- und nachschüssiger Rente:** «Am Jahresanfang» = vorschüssig (Faktor $q$ zusätzlich!); «am Jahresende» = nachschüssig.
> - **Wendepunkt beim logistischen Wachstum:** Er liegt **immer** bei $y_W = \frac{S}{2}$ – ein beliebter Trick, um sofort $S$ aus einer Grafik oder Textaufgabe abzulesen!

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Unendliche geometrische Reihe (Geometrie-Klassiker)
> **Aufgabe:** Einem Quadrat mit Seitenlänge $a_1 = 8\,\text{cm}$ wird ein zweites Quadrat einbeschrieben, indem die Seitenmitten verbunden werden. Dieser Vorgang wird unendlich oft wiederholt. Berechne die Summe der Flächeninhalte aller Quadrate.
>
> **Lösung:**
> 1. Fläche des 1. Quadrats: $A_1 = 8^2 = 64\,\text{cm}^2$.
> 2. Das 2. Quadrat hat nach Pythagoras die Seitenlänge $a_2 = \sqrt{4^2 + 4^2} = \sqrt{32}$, also die Fläche $A_2 = 32\,\text{cm}^2 = \frac{1}{2} A_1$.
> 3. Die Flächeninhalte bilden eine **geometrische Folge** mit $A_1 = 64$ und $q = \frac{1}{2}$.
> 4. Da $|q| = \frac{1}{2} < 1$, konvergiert die unendliche geometrische Reihe:
>    $$A_{\text{ges}} = \frac{A_1}{1 - q} = \frac{64}{1 - 0.5} = 128\,\text{cm}^2$$

> [!example] Musterbeispiel 2: Finanzmathematik (Sparplan / Rentenrechnung)
> **Aufgabe:** Eine Studentin zahlt $10$ Jahre lang jeweils am **Jahresanfang** $2000\,\text{CHF}$ auf ein Konto mit $2.5\,\%$ Jahreszins ein. Welches Kapital steht am Ende des 10. Jahres zur Verfügung?
>
> **Lösung:**
> Es handelt sich um eine **vorschüssige** Rente mit $R = 2000$, $q = 1.025$ und $n = 10$:
> $$K_{10}^{\text{vor}} = R \cdot q \cdot \frac{q^n - 1}{q - 1} = 2000 \cdot 1.025 \cdot \frac{1.025^{10} - 1}{0.025} = 2050 \cdot \frac{0.280085}{0.025} \approx 22\,966.93\,\text{CHF}$$

> [!example] Musterbeispiel 3: Beschränktes Wachstum (Abkühlungsgesetz)
> **Aufgabe:** Ein Kaffee mit $90\,^\circ\text{C}$ wird in einem $20\,^\circ\text{C}$ warmen Raum abgestellt. Nach $5\,\text{min}$ beträgt seine Temperatur $70\,^\circ\text{C}$. Wann erreicht er $40\,^\circ\text{C}$?
>
> **Lösung:**
> Schranke $S = 20$, Startwert $T_0 = 90$:
> $$T(t) = S - (S - T_0)e^{-kt} = 20 + 70 \cdot e^{-kt}$$
> Konstante $k$ bestimmen aus $T(5) = 70$:
> $$20 + 70 e^{-5k} = 70 \iff 70 e^{-5k} = 50 \iff e^{-5k} = \frac{5}{7} \implies k = -\frac{\ln(5/7)}{5} \approx 0.06729\,\text{min}^{-1}$$
> Zeit für $T(t) = 40$:
> $$20 + 70 e^{-kt} = 40 \iff e^{-kt} = \frac{2}{7} \implies t = -\frac{\ln(2/7)}{0.06729} \approx 18.6\,\text{min}$$

---

## Übungsaufgaben

> [!question] Aufgabe 1 (Grenzwert einer Folge)
> Berechne den Grenzwert $\lim_{n \to \infty} a_n$ für:
> a) $a_n = \frac{3n^2 - 5n + 1}{2n^2 + 7}$
> b) $b_n = \frac{4n + 3}{n^2 + 1}$

> [!success]- Lösung anzeigen
> a) Zähler und Nenner durch $n^2$ teilen:
> $$\lim_{n \to \infty} \frac{3 - \frac{5}{n} + \frac{1}{n^2}}{2 + \frac{7}{n^2}} = \frac{3 - 0 + 0}{2 + 0} = \frac{3}{2}$$
> b) Durch $n^2$ teilen:
> $$\lim_{n \to \infty} \frac{\frac{4}{n} + \frac{3}{n^2}}{1 + \frac{1}{n^2}} = \frac{0 + 0}{1 + 0} = 0$$

> [!question] Aufgabe 2 (Periodische Dezimalzahl als geometrische Reihe)
> Verwandle die periodische Dezimalzahl $0.\overline{27} = 0.272727\dots$ mithilfe einer unendlichen geometrischen Reihe in einen vollständig gekürzten Bruch.

> [!success]- Lösung anzeigen
> $$0.\overline{27} = 0.27 + 0.0027 + 0.000027 + \dots = 0.27 + 0.27 \cdot 10^{-2} + 0.27 \cdot 10^{-4} + \dots$$
> Geometrische Reihe mit $a_1 = 0.27 = \frac{27}{100}$ und $q = \frac{1}{100}$ ($|q| < 1$):
> $$s_\infty = \frac{a_1}{1 - q} = \frac{27/100}{99/100} = \frac{27}{99} = \frac{3}{11}$$

> [!question] Aufgabe 3 (Arithmetische Reihe – Kleiner Gauss)
> In einem Amphitheater hat die erste Reihe $18$ Sitzplätze, und jede weitere Reihe hat $4$ Plätze mehr als die vorherige. Wie viele Plätze hat die $15.$ Reihe, und wie viele Zuschauer fasst das Theater mit insgesamt $15$ Reihen?

> [!success]- Lösung anzeigen
> Arithmetische Folge mit $a_1 = 18$ und $d = 4$:
> - 15. Reihe: $a_{15} = a_1 + 14 \cdot d = 18 + 14 \cdot 4 = 74$ Plätze.
> - Gesamtkapazität: $s_{15} = \frac{15}{2}(a_1 + a_{15}) = \frac{15}{2}(18 + 74) = 15 \cdot 46 = 690$ Plätze.

> [!question] Aufgabe 4 (Logistisches Wachstum)
> Eine Bakterienkultur wächst logistisch mit einer Kapazitätsgrenze (Schranke) von $S = 10\,000$ Bakterien. Zum Zeitpunkt $t = 0$ sind $f(0) = 500$ Bakterien vorhanden, nach $t = 2\,\text{h}$ sind es $2000$ Bakterien.
> a) Bestimme die logistische Wachstumsfunktion $f(t)$.
> b) Bei welchem Bestand und zu welchem Zeitpunkt wächst die Population am schnellsten?

> [!success]- Lösung anzeigen
> a) Ansatz: $f(t) = \frac{10\,000}{1 + c \cdot e^{-a t}}$ (wobei $a = kS$).
>    Aus $f(0) = 500$: $\frac{10\,000}{1 + c} = 500 \implies 1 + c = 20 \implies c = 19$.
>    Aus $f(2) = 2000$: $\frac{10\,000}{1 + 19 e^{-2a}} = 2000 \implies 1 + 19 e^{-2a} = 5 \implies e^{-2a} = \frac{4}{19} \implies a = -\frac{\ln(4/19)}{2} \approx 0.7791\,\text{h}^{-1}$.
>    Also $f(t) = \frac{10\,000}{1 + 19 e^{-0.7791 t}}$.
> b) Maximale Wachstumsrate am Wendepunkt bei $f(t_W) = \frac{S}{2} = 5000$ Bakterien:
>    $$\frac{10\,000}{1 + 19 e^{-0.7791 t_W}} = 5000 \iff 19 e^{-0.7791 t_W} = 1 \implies t_W = \frac{\ln(19)}{0.7791} \approx 3.78\,\text{h}$$

---

## Active Recall (Selbsttest)

#flashcards

**Unter welcher Bedingung konvergiert eine unendliche geometrische Reihe $\sum_{k=1}^{\infty} a_1 q^{k-1}$ und wie lautet ihr Grenzwert?** :: Sie konvergiert genau dann, wenn $|q| < 1$ ist, und ihr Grenzwert beträgt $s_\infty = \frac{a_1}{1 - q}$.
**Wodurch unterscheiden sich arithmetische und geometrische Folgen?** :: Bei arithmetischen Folgen ist die **Differenz** $d = a_{n+1} - a_n$ konstant (lineares Wachstum), bei geometrischen Folgen ist der **Quotient** $q = \frac{a_{n+1}}{a_n}$ konstant (exponentielles Wachstum).
**Worin liegt der Unterschied zwischen vor- und nachschüssiger Rentenrechnung?** :: Vorschüssig bedeutet Zahlung am Jahresanfang (ein Zinsjahr mehr $\implies$ zusätzlicher Faktor $q$), nachschüssig bedeutet Zahlung am Jahresende.
**Bei welchem Funktionswert liegt der Wendepunkt (maximale Wachstumsrate) einer logistischen Wachstumskurve?** :: Immer exakt bei der halben Kapazitätsgrenze: $f(t_W) = \frac{S}{2}$.
**Wie berechnet man die Halbwertszeit $T_{1/2}$ einer exponentiellen Zerfallsfunktion $f(t) = f_0 e^{-kt}$?** :: Aus $e^{-k T_{1/2}} = \frac{1}{2}$ folgt $T_{1/2} = \frac{\ln(2)}{k}$.
**Welche Differentialgleichung beschreibt beschränktes Wachstum mit Schranke $S$?** :: $f'(t) = k \cdot (S - f(t))$ (die Wachstumsrate ist proportional zum verbleibenden Sättigungsmanko).

---

## Vernetzungen

- **Innerhalb der Mathematik:**
  - Rückbezug: [[02_Funktionen_und_Funktionsklassen]] (Exponentialfunktionen), [[03_Differentialrechnung_und_Kurvendiskussion]] (Differentialgleichungen und Wendepunkte der Wachstumsmodelle).
  - Prüfungsabschluss: [[01_Probetest_Mathematik_Schriftlich_und_Muendlich]].
- **Interdisziplinär:**
  - Biologie: [[09_Oekologie_und_Stoffkreislaeufe]] (logistisches Populationswachstum mit Umweltkapazität $K = S$).
  - Geografie: [[04_Bevoelkerungsgeografie_und_Demografie]] (exponentielles & logistisches Weltbevölkerungswachstum).
  - Physik: [[08_Atom_Kernphysik_und_Radioaktivitaet]] (radioaktiver Zerfall und Halbwertszeit).
  - Überblick: [[00_MOC_Mathematik]] | [[04_Vernetzung_Interdisziplinaer]]