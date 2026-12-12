---
title: "08 Folgen, Reihen und Wachstum"
subject: "Mathematik"
chapter: 8
tags:
  - passerelle2027
  - mathematik
  - folgen
  - reihen
  - wachstum
  - finanzmathematik
bm_gap: "hoch"
status: "offen"
estimated_hours: 10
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
