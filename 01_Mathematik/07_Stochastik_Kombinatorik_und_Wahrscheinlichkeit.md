---
title: "07 Stochastik, Kombinatorik und Wahrscheinlichkeit"
subject: "Mathematik"
chapter: 7
tags:
  - passerelle2027
  - mathematik
  - stochastik
  - kombinatorik
  - wahrscheinlichkeit
bm_gap: "sehr hoch"
status: "offen"
estimated_hours: 14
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
