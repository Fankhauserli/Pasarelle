---
title: "Stöchiometrie und Chemische Reaktionen"
subject: "Chemie"
chapter: 3
tags:
  - passerelle2027
  - chemie
  - stoechiometrie
  - mol
  - reaktionsgleichungen
bm_gap: "mittel"
status: "offen"
estimated_hours: 12
---

[[02_Chemische_Bindungen_und_Molekuelgeometrie|⬅️ Kapitel 2: Chemische Bindungen]] | [[00_MOC_Chemie|🧪 MOC Chemie]] | [[00_HOME_Passerelle_2027|🏠 Home]] | [[04_Reaktionskinetik_Energetik_und_Gleichgewicht|Kapitel 4: Kinetik & Gleichgewicht ➡️]]

# 3. Stöchiometrie und Chemische Reaktionen

> [!abstract] 🖼️ Die goldene Mol-Brücke der Stöchiometrie
> ![[Grafik_Chemie_Stoechiometrie_Molbruecke.png]]

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP12_Chemie_Atombau_Bindungen_und_Gleichgewicht|EP12: Atombau, VSEPR & Gleichgewicht]]
> ![[EP12_Chemie_Atombau_Bindungen_und_Gleichgewicht.mp3]]

> [!tip] GIBB Technische BM (TALS) Kontext
> Als TALS-Absolvent bist du im Umgang mit Gleichungen, Verhältnissen und physikalischen Einheiten sehr stark. Das ist dein grösster Vorteil in diesem Kapitel! **Neu bzw. entscheidend für die Passerelle** ist die konsequente Übersetzung zwischen makroskopischen Messgrössen (Masse $m$, Gasvolumen $V$, Konzentration $c$) und der zentralen chemischen Grösse **Stoffmenge $n$ (in $\text{mol}$)** sowie das sichere Erkennen von **limitierenden Reaktanden (Unterschuss/Überschuss)** und **prozentualer Ausbeute**.

## Lernziele (SMK-Richtlinien)
- [ ] Chemische Reaktionsgleichungen nach dem Gesetz der Massenerhaltung (und Ladungserhaltung bei Ionengleichungen) fehlerfrei aufstellen und ausgleichen.
- [ ] Die Begriffe Stoffmenge $n$, Avogadro-Konstante $N_A$, molare Masse $M$, molares Volumen idealer Gase $V_m$ sowie die allgemeine Gasgleichung $pV = nRT$ sicher anwenden.
- [ ] Konzentrationsangaben (Stoffmengenkonzentration $c$, Massenkonzentration $\beta$, Massenanteil $w$) ineinander umrechnen und Verdünnungsaufgaben ($c_1 V_1 = c_2 V_2$) lösen.
- [ ] Vollständige stöchiometrische Berechnungen (Masse, Gasvolumen, Lösungsvolumen) anhand des Stoffmengenverhältnisses durchführen.
- [ ] Bei vorgegebenen Eduktmengen den **limitierenden Reaktand** (Mangelstoff) rechnerisch identifizieren, die maximal mögliche Produktmenge bestimmen und die **Ausbeute $\eta$** berechnen.

---

## 3.1 Reaktionsgleichungen aufstellen und ausgleichen

Bei jeder chemischen Reaktion werden Atome weder erschaffen noch vernichtet (**Gesetz von der Erhaltung der Masse**, Lavoisier), sondern lediglich neu angeordnet. Deshalb gilt für jede Reaktionsgleichung:
1. Auf der Eduktseite (links) und der Produktseite (rechts) muss von **jeder Atomsorte exakt dieselbe Anzahl** stehen.
2. Bei Ionengleichungen muss zudem die **Summe der elektrischen Ladungen** links und rechts identisch sein.
3. **Niemals Indizes ändern!** Indizes ($\text{H}_2\text{O}$) bestimmen die chemische Identität eines Stoffes. Ausgeglichen wird ausschliesslich mit **stöchiometrischen Koeffizienten** vor den Formeln ($2\,\text{H}_2\text{O}$).
4. **Elementare Gase als Zweiatom-Moleküle merken (HOFBrINCl-Regel):** $\text{H}_2, \text{O}_2, \text{F}_2, \text{Br}_2, \text{I}_2, \text{N}_2, \text{Cl}_2$ treten als Elemente stets zweiatomig auf!

**Aggregatzustände (Phasenangaben):** $(s)$ = fest (*solid*), $(l)$ = flüssig (*liquid*), $(g)$ = gasförmig (*gaseous*), $(aq)$ = in Wasser gelöst (*aqueous*).

**Praxis-Strategie beim Ausgleichen (z. B. Verbrennung organischer Stoffe):**
1. Zuerst Kohlenstoff ($\text{C}$) und Metalle ausgleichen.
2. Dann Wasserstoff ($\text{H}$) ausgleichen.
3. Zuletzt elementaren Sauerstoff ($\text{O}_2$) ausgleichen (falls ein halbzahliger Koeffizient wie $\frac{7}{2}\,\text{O}_2$ entsteht, die gesamte Gleichung mit $2$ multiplizieren).

Beispiel (Verbrennung von Ethan):
$$\text{C}_2\text{H}_6 + \frac{7}{2}\,\text{O}_2 \longrightarrow 2\,\text{CO}_2 + 3\,\text{H}_2\text{O} \quad \big|\cdot 2$$
$$2\,\text{C}_2\text{H}_6\,(g) + 7\,\text{O}_2\,(g) \longrightarrow 4\,\text{CO}_2\,(g) + 6\,\text{H}_2\text{O}\,(g)$$

---

## 3.2 Der Mol-Begriff und die zentralen Umrechnungsformeln

Da einzelne Atome und Moleküle extrem winzig sind, zählt man sie in der Chemie in Paketen zu **$1\,\text{mol}$**.

> [!info] Definition: Stoffmenge $n$ und Avogadro-Konstante $N_A$
> **1 Mol ($1\,\text{mol}$)** ist die Stoffmenge eines Systems, das exakt so viele Einzelteilchen (Atome, Moleküle, Ionen, Elektronen) enthält wie durch die **Avogadro-Konstante** festgelegt:
> $$N_A = 6{,}022 \cdot 10^{23}\,\text{mol}^{-1}$$
> Zusammenhang zwischen Teilchenzahl $N$ und Stoffmenge $n$:
> $$n = \frac{N}{N_A} \quad \Longleftrightarrow \quad N = n \cdot N_A$$

Die **Stoffmenge $n$** ist die universelle «Drehscheibe» der Stöchiometrie. Alle Rechnungen laufen über den Pfad: **Gegebene Grösse $\to$ Stoffmenge $n_A$ $\to$ Stöchiometrieverhältnis $\to$ Stoffmenge $n_B$ $\to$ Gesuchte Grösse**.

```mermaid
flowchart LR
    N["Teilchenzahl N"] <-->|"n = N / NA"| nA["Stoffmenge n(A) in mol"]
    m["Masse m in g"] <-->|"n = m / M"| nA
    V["Gasvolumen V in L"] <-->|"n = V / Vm oder pV/(RT)"| nA
    c["Loesung c, V"] <-->|"n = c * V"| nA
    nA <-->|"Reaktionsgleichung: n(B)/n(A) = v(B)/v(A)"| nB["Stoffmenge n(B) in mol"]
    nB <--> mB["Masse m(B) / Volumen V(B) / Konz. c(B)"]
```

### Alle stöchiometrischen Grundformeln im Überblick

| Grösse | Formel | Einheiten & Konstanten | Anwendungsbereich |
| :--- | :--- | :--- | :--- |
| **Molare Masse** | $n = \dfrac{m}{M} \iff m = n \cdot M$ | $m$ in $\text{g}$, $M$ in $\text{g}\,\text{mol}^{-1}$ | Feststoffe, Flüssigkeiten, Gase ($M$ = Summe der Atommassen aus PSE) |
| **Dichte** | $\rho = \dfrac{m}{V} \iff m = \rho \cdot V$ | $\rho$ in $\text{g}\,\text{mL}^{-1}$ (oder $\text{g}\,\text{cm}^{-3}$) | Reine Flüssigkeiten und Feststoffe (Umrechnung $V \leftrightarrow m$) |
| **Molares Gasvolumen** | $n = \dfrac{V}{V_m} \iff V = n \cdot V_m$ | Normbedingungen ($0\,^\circ\text{C}$, $101{,}325\,\text{kPa}$): $V_m = 22{,}41\,\text{L}\,\text{mol}^{-1}$<br>Standard/Raumtemp. ($25\,^\circ\text{C}$, $101{,}325\,\text{kPa}$): $V_m = 24{,}47\,\text{L}\,\text{mol}^{-1}$ | **Nur für ideale Gase!** (Unabhängig von der Gasart, Satz von Avogadro) |
| **Ideale Gasgleichung** | $p \cdot V = n \cdot R \cdot T$ | $R = 8{,}314\,\text{J}\,\text{mol}^{-1}\,\text{K}^{-1}$; $T$ in $\text{K}$ ($T = \vartheta + 273{,}15$); $p$ in $\text{Pa}$ & $V$ in $\text{m}^3$ (oder $p$ in $\text{kPa}$ & $V$ in $\text{L}$) | Gase bei beliebigen Temperaturen und Drücken |
| **Stoffmengenkonzentration (Molarität)** | $c = \dfrac{n}{V_{\text{Lösung}}} \iff n = c \cdot V$ | $c$ in $\text{mol}\,\text{L}^{-1}$ (oft abgekürzt $\text{M}$), $V$ in $\text{L}$ | Gelöste Stoffe in Lösungen |
| **Massenanteil (Gewichtsprozent)** | $w = \dfrac{m_{\text{Stoff}}}{m_{\text{Lösung}}}$ | dimensionslos (oft in $\%$, z. B. $w = 0{,}10 = 10\,\%$) | Konzentrierte Säuren/Basen, Legierungen |
| **Verdünnungsformel** | $c_1 \cdot V_1 = c_2 \cdot V_2$ | Da beim Verdünnen mit Lösungsmittel gilt: $n_1 = n_2$ | Herstellen von verdünnten Lösungen |

> [!warning] Häufige Prüfungsfehler
> 1. **Volumen in $\text{mL}$ statt $\text{L}$:** Bei $n = c \cdot V$ muss $V$ zwingend in **Liter ($\text{L}$)** eingesetzt werden! $50\,\text{mL} = 0{,}050\,\text{L}$.
> 2. **$V_m$ für Flüssigkeiten anwenden:** $V_m = 22{,}41\,\text{L}\,\text{mol}^{-1}$ gilt **ausschliesslich für Gase**, niemals für flüssiges Wasser oder Salzlösungen!
> 3. **Kelvin vs. Celsius:** In $pV = nRT$ muss $T$ **immer in Kelvin ($\text{K}$)** stehen ($20\,^\circ\text{C} = 293{,}15\,\text{K}$).
> 4. **Einheit von $pV$ bei $R = 8{,}314\,\text{J}\,\text{mol}^{-1}\,\text{K}^{-1}$:** Da $1\,\text{Pa}\cdot\text{m}^3 = 1\,\text{J}$ und $1\,\text{kPa}\cdot\text{L} = 1\,\text{J}$, musst du entweder $(\text{Pa}, \text{m}^3)$ oder $(\text{kPa}, \text{L})$ kombinieren!

---

## 3.3 Stöchiometrische Berechnungen, Limitierender Reaktand und Ausbeute

Betrachten wir eine allgemeine Reaktion:
$$a\,\text{A} + b\,\text{B} \longrightarrow c\,\text{C} + d\,\text{D}$$
Das **stöchiometrische Stoffmengenverhältnis** lautet:
$$\frac{n(\text{A})}{a} = \frac{n(\text{B})}{b} = \frac{n(\text{C})}{c} = \frac{n(\text{D})}{d}$$

### Limitierender Reaktand (Mangelstoff) vs. Überschuss
In der Praxis werden zwei Edukte selten im exakt perfekten stöchiometrischen Verhältnis gemischt. Ein Edukt ist früher aufgebraucht – es stoppt die Reaktion und **limitiert** die maximal entstehende Produktmenge.
- **Vorgehen zur Bestimmung des limitierenden Reaktanden:**
  1. Berechne die vorhandenen Stoffmengen $n(\text{A})$ und $n(\text{B})$.
  2. Teile jede Stoffmenge durch ihren eigenen stöchiometrischen Koeffizienten: $\dfrac{n(\text{A})}{a}$ und $\dfrac{n(\text{B})}{b}$.
  3. **Der kleinere Quotient gehört zum limitierenden Reaktanden!**
  4. Alle weiteren Berechnungen (Produktmenge, verbrauchte Menge des Überschussstoffs) dürfen **nur** mit dem limitierenden Reaktanden durchgeführt werden!

### Prozentuale Ausbeute ($\eta$)
In realen Reaktionen erreicht man wegen Nebenreaktionen, unvollständiger Gleichgewichte oder Verlusten beim Aufarbeiten selten 100 % der berechneten Produktmenge:
$$\eta = \frac{m_{\text{tatsächlich}}}{m_{\text{theoretisch}}} \cdot 100\,\% = \frac{n_{\text{tatsächlich}}}{n_{\text{theoretisch}}} \cdot 100\,\%$$

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Gasvolumen aus Feststoff + Säure
> Wie viel Liter Wasserstoffgas ($\text{H}_2$) entstehen bei $25\,^\circ\text{C}$ und $101{,}3\,\text{kPa}$, wenn $4{,}86\,\text{g}$ Magnesium vollständig mit überschüssiger Salzsäure reagieren?
>
> **Lösung:**
> 1. **Reaktionsgleichung:**
>    $$\text{Mg}\,(s) + 2\,\text{HCl}\,(aq) \longrightarrow \text{MgCl}_2\,(aq) + \text{H}_2\,(g)$$
> 2. **Stoffmenge Magnesium:** $M(\text{Mg}) = 24{,}31\,\text{g}\,\text{mol}^{-1}$
>    $$n(\text{Mg}) = \frac{m(\text{Mg})}{M(\text{Mg})} = \frac{4{,}86\,\text{g}}{24{,}31\,\text{g}\,\text{mol}^{-1}} = 0{,}1999\,\text{mol} \approx 0{,}200\,\text{mol}$$
> 3. **Stöchiometrieverhältnis:** $n(\text{H}_2) : n(\text{Mg}) = 1 : 1 \implies n(\text{H}_2) = 0{,}200\,\text{mol}$.
> 4. **Gasvolumen (mit $pV = nRT$ oder $V_m = 24{,}47\,\text{L}\,\text{mol}^{-1}$):**
>    $$V(\text{H}_2) = \frac{n \cdot R \cdot T}{p} = \frac{0{,}200\,\text{mol} \cdot 8{,}314\,\text{J}\,\text{mol}^{-1}\,\text{K}^{-1} \cdot 298{,}15\,\text{K}}{101{,}3\,\text{kPa}} = \mathbf{4{,}89\,\text{L}}$$

> [!example] Musterbeispiel 2: Limitierender Reaktand und Ausbeute
> In der Ammoniaksynthese ($\text{N}_2 + 3\,\text{H}_2 \longrightarrow 2\,\text{NH}_3$) werden $140\,\text{g}$ Stickstoff ($\text{N}_2$) und $24{,}0\,\text{g}$ Wasserstoff ($\text{H}_2$) eingesetzt.
> a) Welcher Stoff ist der limitierende Reaktand?
> b) Wie viel Gramm $\text{NH}_3$ können theoretisch maximal entstehen?
> c) Wie hoch ist die Ausbeute, wenn real $102\,\text{g}$ $\text{NH}_3$ isoliert werden?
>
> **Lösung:**
> a) **Stoffmengen berechnen:**
>    - $M(\text{N}_2) = 28{,}01\,\text{g}\,\text{mol}^{-1} \implies n(\text{N}_2) = \dfrac{140\,\text{g}}{28{,}01\,\text{g}\,\text{mol}^{-1}} = 5{,}00\,\text{mol}$
>    - $M(\text{H}_2) = 2{,}016\,\text{g}\,\text{mol}^{-1} \implies n(\text{H}_2) = \dfrac{24{,}0\,\text{g}}{2{,}016\,\text{g}\,\text{mol}^{-1}} = 11{,}90\,\text{mol}$
>    - **Quotientenvergleich:**
>      $$\frac{n(\text{N}_2)}{1} = 5{,}00\,\text{mol} \quad \text{vs.} \quad \frac{n(\text{H}_2)}{3} = \frac{11{,}90}{3} = 3{,}97\,\text{mol}$$
>      Da $3{,}97 < 5{,}00$, ist **Wasserstoff ($\text{H}_2$) der limitierende Reaktand** ($\text{N}_2$ liegt im Überschuss vor).
> b) **Theoretische Masse $\text{NH}_3$:** (immer vom limitierenden Reaktand $\text{H}_2$ ausgehen!)
>    $$n(\text{NH}_3) = \frac{2}{3} \cdot n(\text{H}_2) = \frac{2}{3} \cdot 11{,}90\,\text{mol} = 7{,}937\,\text{mol}$$
>    $$m_{\text{theor}}(\text{NH}_3) = n \cdot M(\text{NH}_3) = 7{,}937\,\text{mol} \cdot 17{,}03\,\text{g}\,\text{mol}^{-1} = \mathbf{135{,}2\,\text{g}}$$
> c) **Ausbeute:**
>    $$\eta = \frac{102\,\text{g}}{135{,}2\,\text{g}} \cdot 100\,\% = \mathbf{75{,}4\,\%}$$

> [!example] Musterbeispiel 3: Konzentrierte Säure umrechnen und verdünnen
> Konzentrierte Salzsäure hat einen Massenanteil von $w = 37\,\%$ und eine Dichte von $\rho = 1{,}19\,\text{g}\,\text{mL}^{-1}$.
> a) Berechne die Stoffmengenkonzentration $c(\text{HCl})$.
> b) Wie viel $\text{mL}$ dieser konzentrierten Säure braucht man, um $500\,\text{mL}$ einer $0{,}50\,\text{mol}\,\text{L}^{-1}$ Salzsäure herzustellen?
>
> **Lösung:**
> a) Betrachte genau $V = 1\,\text{L} = 1000\,\text{mL}$ Lösung:
>    - Gesamtmasse der Lösung: $m_{\text{Lsg}} = \rho \cdot V = 1{,}19\,\text{g}\,\text{mL}^{-1} \cdot 1000\,\text{mL} = 1190\,\text{g}$.
>    - Masse reines $\text{HCl}$ darin: $m(\text{HCl}) = w \cdot m_{\text{Lsg}} = 0{,}37 \cdot 1190\,\text{g} = 440{,}3\,\text{g}$.
>    - Stoffmenge in $1\,\text{L}$: $n(\text{HCl}) = \dfrac{440{,}3\,\text{g}}{36{,}46\,\text{g}\,\text{mol}^{-1}} = 12{,}08\,\text{mol} \implies c_1 = \mathbf{12{,}1\,\text{mol}\,\text{L}^{-1}}$.
> b) **Verdünnungsformel** $c_1 V_1 = c_2 V_2$:
>    $$V_1 = \frac{c_2 \cdot V_2}{c_1} = \frac{0{,}50\,\text{mol}\,\text{L}^{-1} \cdot 500\,\text{mL}}{12{,}08\,\text{mol}\,\text{L}^{-1}} = \mathbf{20{,}7\,\text{mL}}$$
>    (Praxishinweis: Erst Wasser vorlegen, dann Säure zugeben!)

---

## Übungsaufgaben

> [!question] Aufgabe 1: Reaktionsgleichungen ausgleichen
> Gleiche folgende Reaktionsgleichungen mit kleinstmöglichen ganzzahligen Koeffizienten aus:
> a) $\text{Al} + \text{O}_2 \longrightarrow \text{Al}_2\text{O}_3$
> b) $\text{Fe}_2\text{O}_3 + \text{CO} \longrightarrow \text{Fe} + \text{CO}_2$
> c) $\text{C}_4\text{H}_{10} + \text{O}_2 \longrightarrow \text{CO}_2 + \text{H}_2\text{O}$
> d) $\text{Ca(OH)}_2 + \text{H}_3\text{PO}_4 \longrightarrow \text{Ca}_3(\text{PO}_4)_2 + \text{H}_2\text{O}$

> [!success]- Lösung anzeigen
> a) $4\,\text{Al} + 3\,\text{O}_2 \longrightarrow 2\,\text{Al}_2\text{O}_3$
> b) $\text{Fe}_2\text{O}_3 + 3\,\text{CO} \longrightarrow 2\,\text{Fe} + 3\,\text{CO}_2$
> c) $2\,\text{C}_4\text{H}_{10} + 13\,\text{O}_2 \longrightarrow 8\,\text{CO}_2 + 10\,\text{H}_2\text{O}$
> d) $3\,\text{Ca(OH)}_2 + 2\,\text{H}_3\text{PO}_4 \longrightarrow \text{Ca}_3(\text{PO}_4)_2 + 6\,\text{H}_2\text{O}$

> [!question] Aufgabe 2: Kalkstein brennen
> Beim Erhitzen von $500\,\text{g}$ reinem Calciumcarbonat ($\text{CaCO}_3$) entsteht Branntkalk ($\text{CaO}$) und Kohlenstoffdioxid ($\text{CO}_2$). Berechne die Masse an $\text{CaO}$ und das Volumen an $\text{CO}_2$ unter Normbedingungen ($0\,^\circ\text{C}$, $101{,}325\,\text{kPa}$).

> [!success]- Lösung anzeigen
> Gleichung: $\text{CaCO}_3\,(s) \longrightarrow \text{CaO}\,(s) + \text{CO}_2\,(g)$ (Verhältnis $1:1:1$).
> - $M(\text{CaCO}_3) = 40{,}08 + 12{,}01 + 3\cdot 16{,}00 = 100{,}09\,\text{g}\,\text{mol}^{-1}$.
> - $n(\text{CaCO}_3) = \dfrac{500\,\text{g}}{100{,}09\,\text{g}\,\text{mol}^{-1}} = 4{,}996\,\text{mol}$.
> - $m(\text{CaO}) = 4{,}996\,\text{mol} \cdot 56{,}08\,\text{g}\,\text{mol}^{-1} = \mathbf{280{,}2\,\text{g}}$.
> - $V(\text{CO}_2) = 4{,}996\,\text{mol} \cdot 22{,}41\,\text{L}\,\text{mol}^{-1} = \mathbf{112{,}0\,\text{L}}$.

> [!question] Aufgabe 3: Fällungsreaktion mit limitierendem Reaktand
> $100\,\text{mL}$ einer Silbernitratlösung ($\text{AgNO}_3$, $c = 0{,}20\,\text{mol}\,\text{L}^{-1}$) werden mit $50\,\text{mL}$ einer Calciumchloridlösung ($\text{CaCl}_2$, $c = 0{,}15\,\text{mol}\,\text{L}^{-1}$) gemischt. Es fällt schwerlösliches Silberchlorid ($\text{AgCl}$) aus.
> Berechne die Masse des ausgefallenen $\text{AgCl}$ ($M = 143{,}32\,\text{g}\,\text{mol}^{-1}$).

> [!success]- Lösung anzeigen
> Gleichung: $2\,\text{AgNO}_3\,(aq) + \text{CaCl}_2\,(aq) \longrightarrow 2\,\text{AgCl}\,(s) + \text{Ca(NO}_3)_2\,(aq)$
> - $n(\text{AgNO}_3) = 0{,}20\,\text{mol}\,\text{L}^{-1} \cdot 0{,}100\,\text{L} = 0{,}020\,\text{mol}$
> - $n(\text{CaCl}_2) = 0{,}15\,\text{mol}\,\text{L}^{-1} \cdot 0{,}050\,\text{L} = 0{,}0075\,\text{mol}$
> - Vergleich der Quotienten: $\dfrac{0{,}020}{2} = 0{,}010\,\text{mol}$ vs. $\dfrac{0{,}0075}{1} = 0{,}0075\,\text{mol}$.
> - **$\text{CaCl}_2$ ist limitierend!** (Liefert $2 \cdot 0{,}0075 = 0{,}015\,\text{mol}\,\text{Cl}^-$).
> - $n(\text{AgCl}) = 2 \cdot n(\text{CaCl}_2) = 0{,}015\,\text{mol}$.
> - $m(\text{AgCl}) = 0{,}015\,\text{mol} \cdot 143{,}32\,\text{g}\,\text{mol}^{-1} = \mathbf{2{,}15\,\text{g}}$.

> [!question] Aufgabe 4: Rückrechnung mit Ausbeute
> Bei der Veresterung von Essigsäure ($\text{CH}_3\text{COOH}$, $M = 60{,}05\,\text{g}\,\text{mol}^{-1}$) mit überschüssigem Ethanol entsteht Essigsäureethylester ($M = 88{,}11\,\text{g}\,\text{mol}^{-1}$, Verhältnis $1:1$) mit einer Ausbeute von $65\,\%$. Wie viel Gramm Essigsäure müssen eingesetzt werden, um real $44{,}0\,\text{g}$ Ester zu erhalten?

> [!success]- Lösung anzeigen
> - Real gewünscht: $n_{\text{real}}(\text{Ester}) = \dfrac{44{,}0\,\text{g}}{88{,}11\,\text{g}\,\text{mol}^{-1}} = 0{,}4994\,\text{mol}$.
> - Da $\eta = 0{,}65$: $n_{\text{theor}}(\text{Ester}) = \dfrac{n_{\text{real}}}{0{,}65} = \dfrac{0{,}4994}{0{,}65} = 0{,}7683\,\text{mol}$.
> - Im Verhältnis $1:1$ benötigt man $n(\text{Essigsäure}) = 0{,}7683\,\text{mol}$.
> - $m(\text{Essigsäure}) = 0{,}7683\,\text{mol} \cdot 60{,}05\,\text{g}\,\text{mol}^{-1} = \mathbf{46{,}1\,\text{g}}$.

---

## Active Recall (Selbsttest)

#flashcards

**Wie viele Sauerstoffatome sind in $0{,}5\,\text{mol}$ $\text{H}_2\text{SO}_4$ enthalten?** :: Pro Molekül 4 O-Atome $\implies n(\text{O}) = 4 \cdot 0{,}5 = 2\,\text{mol} \implies N(\text{O}) = 2 \cdot 6{,}022\cdot 10^{23} = 1{,}204\cdot 10^{24}$ O-Atome.
**Warum haben $1\,\text{mol}\,\text{H}_2$ und $1\,\text{mol}\,\text{CO}_2$ bei gleichen $p, T$-Bedingungen dasselbe Gasvolumen, obwohl $\text{CO}_2$ 22-mal schwerer ist?** :: In idealen Gasen ist der Abstand zwischen den Molekülen riesig im Vergleich zur Molekülgrösse; das Volumen wird daher nur durch die Teilchenzahl $n$, Temperatur $T$ und Druck $p$ bestimmt (Satz von Avogadro).
**Welche 7 Elemente treten elementar immer als zweiatomige Moleküle auf?** :: $\text{H}_2, \text{O}_2, \text{F}_2, \text{Br}_2, \text{I}_2, \text{N}_2, \text{Cl}_2$ (HOFBrINCl).
**Wie findet man rechnerisch den limitierenden Reaktanden heraus?** :: Man teilt die vorhandene Stoffmenge $n$ jedes Edukts durch dessen stöchiometrischen Koeffizienten in der ausgeglichenen Gleichung; der kleinste Quotient gehört zum limitierenden Reaktanden.
**Was bleibt beim Verdünnen einer Lösung mit reinem Wasser konstant?** :: Die Stoffmenge $n$ des gelösten Stoffes ($n_1 = n_2 \implies c_1 V_1 = c_2 V_2$).
**Welche Einheitenkombinationen funktionieren mit $R = 8{,}314\,\text{J}\,\text{mol}^{-1}\,\text{K}^{-1}$ in $pV = nRT$?** :: $p$ in $\text{Pa}$ und $V$ in $\text{m}^3$, ODER $p$ in $\text{kPa}$ und $V$ in $\text{L}$ (und $T$ stets in $\text{K}$).

---

## Vernetzungen

- **Vorheriges Kapitel:** [[02_Chemische_Bindungen_und_Molekuelgeometrie]] (Formeln von Salzen & Molekülen)
- **Nächstes Kapitel:** [[04_Reaktionskinetik_Energetik_und_Gleichgewicht]]
- **Chemie intern:** Grundlage für [[05_Saeuren_Basen_pH_und_Puffer]] (Titration, Konzentrationen) und [[06_Redoxreaktionen_und_Elektrochemie]] (Faraday-Berechnungen)
- **Physik:** [[03_Thermodynamik_und_Waermelehre]] (Ideale Gasgleichung $pV = nRT$, Kelvin-Skala)
- **Mathematik:** [[01_Algebra_Gleichungen_und_Grundlagen]] (Verhältnisgleichungen, Umstellen von Formeln)
- **Übersicht:** [[00_MOC_Chemie]] | [[04_Vernetzung_Interdisziplinaer]]
