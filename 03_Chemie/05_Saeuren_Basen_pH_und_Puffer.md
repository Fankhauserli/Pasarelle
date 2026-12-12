---
title: "Säuren, Basen, pH-Berechnungen und Puffersysteme"
subject: "Chemie"
chapter: 5
tags:
  - passerelle2027
  - chemie
  - saeuren-basen
  - ph-wert
  - titration
  - puffer
bm_gap: "sehr hoch"
status: "offen"
estimated_hours: 16
---

[[04_Reaktionskinetik_Energetik_und_Gleichgewicht|⬅️ Kapitel 4: Kinetik & Gleichgewicht]] | [[00_MOC_Chemie|🧪 MOC Chemie]] | [[00_HOME_Passerelle_2027|🏠 Home]] | [[06_Redoxreaktionen_und_Elektrochemie|Kapitel 6: Redox & Elektrochemie ➡️]]

# 5. Säuren, Basen, pH-Berechnungen und Puffersysteme

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP13_Chemie_Saeure_Base_Redox_und_Organik|EP13: Säure-Base, Redox & Organik]]
> ![[EP13_Chemie_Saeure_Base_Redox_und_Organik.mp3]]

> [!abstract] 🖼️ Visuelle Übersicht: Exakte Säure-Base-Titrationskurve
> ![[Grafik_Chemie_Titrationskurve_Exakt.png]]

> [!tip] GIBB Technische BM (TALS) Kontext
> Dieses Kapitel hat für TALS-Absolventen ein **sehr hohes BM-Gap** und gehört gleichzeitig zu den **absoluten Schwerpunkten jeder Passerelle-Chemieprüfung**. Du bringst aus der Mathematik den sicheren Umgang mit dem Zehnerlogarithmus ($\lg$) mit. Neu und intensiv zu trainieren sind das **Brønsted-Konzept**, der Umgang mit der $pK_S$/$pK_B$-Tabelle im Formelbuch, die **vier pH-Berechnungsfälle** (starke/schwache Säure bzw. Base), **Titrationskurven** (inkl. Äquivalenz- und Halbäquivalenzpunkt) sowie **Puffersysteme** (Henderson-Hasselbalch-Gleichung, Blutpuffer).

## Lernziele (SMK-Richtlinien)
- [ ] Säuren, Basen, korrespondierende Säure-Base-Paare und Ampholyte nach Brønsted-Lowry definieren und Protolysegleichungen korrekt aufstellen.
- [ ] Die Autoprotolyse des Wassers ($K_W = 10^{-14}\,\text{mol}^2\,\text{L}^{-2}$) sowie den Zusammenhang $\text{pH} + \text{pOH} = 14$ (bei $25\,^\circ\text{C}$) anwenden.
- [ ] Mithilfe von $K_S, K_B, pK_S, pK_B$ (und $pK_S + pK_B = 14$) die Stärke von Säuren und Basen beurteilen und die Lage von Protolysegleichgewichten vorhersagen.
- [ ] pH-Werte für starke und schwache Säuren sowie starke und schwache Basen berechnen (inkl. Prüfung der Näherungsvoraussetzung).
- [ ] Säure-Base-Titrationen stöchiometrisch auswerten, Titrationskurven (stark-stark vs. schwach-stark) skizzieren und interpretieren sowie geeignete Indikatoren auswählen.
- [ ] Die Wirkungsweise von Puffersystemen (insbesondere Kohlensäure-Hydrogencarbonat-Blutpuffer) erklären und pH-Werte von Puffern mit der Henderson-Hasselbalch-Gleichung berechnen.

---

## 5.1 Säure-Base-Theorie nach Brønsted-Lowry

> [!info] Definitionen nach Brønsted-Lowry (1923)
> - **Säure:** Ein Teilchen (Molekül oder Ion), das Protonen ($\text{H}^+$) **abgeben** kann (**Protonendonator**).
> - **Base:** Ein Teilchen, das Protonen ($\text{H}^+$) **aufnehmen** kann (**Protonenakzeptor**; benötigt mindestens ein freies Elektronenpaar!).
> - **Protolyse:** Eine Säure-Base-Reaktion ist eine **Protonenübertragung**. Dabei stehen sich immer zwei **korrespondierende Säure-Base-Paare** gegenüber:
>   $$\underbrace{\text{HA}}_{\text{Säure 1}} + \underbrace{\text{B}}_{\text{Base 2}} \rightleftharpoons \underbrace{\text{A}^-}_{\text{korr. Base 1}} + \underbrace{\text{HB}^+}_{\text{korr. Säure 2}}$$
> - **Ampholyt:** Ein Teilchen, das je nach Reaktionspartner sowohl als Säure als auch als Base reagieren kann (z. B. $\text{H}_2\text{O}$, $\text{HCO}_3^-$, $\text{HSO}_4^-$, $\text{H}_2\text{PO}_4^-$, Aminosäuren).

**Beispiele:**
- Salzsäure in Wasser: $\text{HCl} + \text{H}_2\text{O} \longrightarrow \text{Cl}^- + \text{H}_3\text{O}^+$ (Oxonium-Ion)
- Ammoniak in Wasser: $\text{NH}_3 + \text{H}_2\text{O} \rightleftharpoons \text{NH}_4^+ + \text{OH}^-$ (Hydroxid-Ion)

---

## 5.2 Autoprotolyse des Wassers, pH-Skala und $pK_S$/$pK_B$

Reines Wasser protolysiert zu einem winzigen Teil mit sich selbst (**Autoprotolyse**):
$$2\,\text{H}_2\text{O} \rightleftharpoons \text{H}_3\text{O}^+ + \text{OH}^-$$
Das Ionenprodukt des Wassers beträgt bei $25\,^\circ\text{C}$:
$$K_W = c(\text{H}_3\text{O}^+) \cdot c(\text{OH}^-) = 1{,}0 \cdot 10^{-14}\,\text{mol}^2\,\text{L}^{-2}$$

Die **pH- und pOH-Definition** (negativer dekadischer Logarithmus):
$$\text{pH} = -\lg\big(c(\text{H}_3\text{O}^+)\big) \iff c(\text{H}_3\text{O}^+) = 10^{-\text{pH}}$$
$$\text{pOH} = -\lg\big(c(\text{OH}^-)\big) \iff c(\text{OH}^-) = 10^{-\text{pOH}}$$
$$\text{pH} + \text{pOH} = 14 \quad (\text{bei } 25\,^\circ\text{C})$$
- **Sauer:** $\text{pH} < 7$ ($c(\text{H}_3\text{O}^+) > c(\text{OH}^-)$)
- **Neutral:** $\text{pH} = 7$ ($c(\text{H}_3\text{O}^+) = c(\text{OH}^-) = 10^{-7}\,\text{mol}\,\text{L}^{-1}$)
- **Basisch (alkalisch):** $\text{pH} > 7$ ($c(\text{H}_3\text{O}^+) < c(\text{OH}^-)$)

### Säurekonstante $K_S$, Basenkonstante $K_B$ und $pK_S$-Wert
Für eine Säure $\text{HA}$ in Wasser ($\text{HA} + \text{H}_2\text{O} \rightleftharpoons \text{A}^- + \text{H}_3\text{O}^+$) lautet das Massenwirkungsgesetz (ohne $c(\text{H}_2\text{O})$):
$$K_S = \frac{c(\text{A}^-) \cdot c(\text{H}_3\text{O}^+)}{c(\text{HA})} \qquad \text{und} \qquad pK_S = -\lg(K_S)$$
Analog für eine Base $\text{B}$ ($\text{B} + \text{H}_2\text{O} \rightleftharpoons \text{HB}^+ + \text{OH}^-$):
$$K_B = \frac{c(\text{HB}^+) \cdot c(\text{OH}^-)}{c(\text{B})} \qquad \text{und} \qquad pK_B = -\lg(K_B)$$

**Goldene Regeln der $pK_S$/$pK_B$-Tabelle:**
1. **Je kleiner der $pK_S$-Wert, desto stärker die Säure!** (Sehr starke Säuren wie $\text{HCl}$, $\text{H}_2\text{SO}_4$, $\text{HNO}_3$ haben $pK_S < 0$ und protolysieren zu 100 %.)
2. Für jedes **korrespondierende Säure-Base-Paar** gilt:
   $$K_S \cdot K_B = K_W = 10^{-14} \qquad \Longleftrightarrow \qquad pK_S + pK_B = 14$$
   $\implies$ **Je stärker eine Säure, desto schwächer ihre korrespondierende Base** (und umgekehrt)!
3. **Reaktionsrichtung:** Bei einer Säure-Base-Reaktion verläuft das Gleichgewicht immer bevorzugt von der **stärkeren Säure + stärkeren Base** zur **schwächeren Säure + schwächeren Base**.

---

## 5.3 Systematische pH-Wert-Berechnungen

```mermaid
flowchart TD
    Start["pH-Wert einer Loesung berechnen"] --> Typ{"Was liegt vor?"}
    Typ -->|"Starke Saeure (pKS < 0)"| SS["c(H3O+) = c0(HA) -> pH = -lg(c0)"]
    Typ -->|"Schwache Saeure (pKS > 4)"| WS["Naeherung: pH = 0.5 * (pKS - lg(c0))"]
    Typ -->|"Starke Base (z.B. NaOH, pKB < 0)"| SB["c(OH-) = c0(B) -> pOH = -lg(c0), pH = 14 - pOH"]
    Typ -->|"Schwache Base (pKB > 4)"| WB["Naeherung: pOH = 0.5 * (pKB - lg(c0)), pH = 14 - pOH"]
    Typ -->|"Puffer (HA + A- gemischt)"| Puf["Henderson-Hasselbalch: pH = pKS + lg(c(A-)/c(HA))"]
```

### Herleitung der Näherungsformel für schwache Säuren
Für eine schwache Säure $\text{HA}$ mit Ausgangskonzentration $c_0(\text{HA})$ entsteht im Gleichgewicht $c(\text{H}_3\text{O}^+) = c(\text{A}^-) = x$ und es verbleibt $c(\text{HA}) = c_0 - x$:
$$K_S = \frac{x^2}{c_0 - x}$$
- **Exakte Lösung (quadratische Gleichung):** $x^2 + K_S \cdot x - K_S \cdot c_0 = 0 \implies x = -\frac{K_S}{2} + \sqrt{\left(\frac{K_S}{2}\right)^2 + K_S \cdot c_0}$. (Immer nötig bei mittelstarken Säuren mit $0 < pK_S < 4{,}5$ oder starker Verdünnung!)
- **Vereinfachung für schwache Säuren** (gültig, wenn Protolysegrad $\alpha = \frac{x}{c_0} < 5\,\%$, also $c_0 \gg x \implies c_0 - x \approx c_0$):
  $$K_S \approx \frac{x^2}{c_0} \implies x = c(\text{H}_3\text{O}^+) = \sqrt{K_S \cdot c_0}$$
  Logarithmiert ergibt dies die berühmte **pH-Formel für schwache Säuren**:
  $$\text{pH} = \frac{1}{2}\big(pK_S - \lg(c_0)\big)$$
  Analog für schwache Basen:
  $$\text{pOH} = \frac{1}{2}\big(pK_B - \lg(c_0)\big) \qquad \text{und} \qquad \text{pH} = 14 - \text{pOH}$$

> [!warning] Häufige Prüfungsfehler bei pH-Berechnungen
> 1. **Mehrprotonige starke Basen/Säuren:** Bei $\text{Ba(OH)}_2$ mit $c_0 = 0{,}05\,\text{mol}\,\text{L}^{-1}$ liefert jedes Molekül **zwei** $\text{OH}^-$-Ionen $\implies c(\text{OH}^-) = 2 \cdot 0{,}05 = 0{,}10\,\text{mol}\,\text{L}^{-1} \implies \text{pOH} = 1 \implies \text{pH} = 13$!
> 2. **Salzlösungen sind nicht immer neutral!** Löst man Natriumacetat ($\text{CH}_3\text{COONa}$) in Wasser, entsteht die schwache Base Acetat ($\text{CH}_3\text{COO}^-$, $pK_B = 9{,}25$) $\implies$ die Lösung reagiert **basisch** ($\text{pH} > 7$)! Löst man $\text{NH}_4\text{Cl}$, reagiert die Lösung wegen $\text{NH}_4^+$ ($pK_S = 9{,}25$) **sauer** ($\text{pH} < 7$)!
> 3. **Verdünnung durch Mischen:** Werden zwei Lösungen gemischt (z. B. $50\,\text{mL}$ Säure + $50\,\text{mL}$ Base), verdoppelt sich das Gesamtvolumen! Rechne immer zuerst in **Stoffmengen $n$** und teile am Ende durch $V_{\text{gesamt}}$.

---

## 5.4 Säure-Base-Titration und Titrationskurven

Bei einer **Titration (Massanalyse)** wird die unbekannte Konzentration einer Säure (Probelösung) durch schrittweise Zugabe einer Base bekannter Konzentration (Masslösung) bestimmt (oder umgekehrt).
- **Äquivalenzpunkt (ÄP):** Der Punkt, an dem exakt äquivalente Stoffmengen von Säure und Base reagiert haben ($n(\text{H}^+) = n(\text{OH}^-)$). Bei einprotoniger Säure + einwertiger Base gilt:
  $$c(\text{Säure}) \cdot V(\text{Säure}) = c(\text{Base}) \cdot V(\text{Base})$$
- **Indikatoren** sind selbst schwache organische Säuren ($\text{HInd} \rightleftharpoons \text{Ind}^- + \text{H}^+$), deren protonierte und deprotonierte Form unterschiedliche Farben haben. Ihr Umschlagbereich liegt bei $\text{pH} \approx pK_S(\text{Ind}) \pm 1$. Der Indikator muss so gewählt werden, dass sein Umschlagbereich im steilen pH-Sprung rund um den ÄP liegt!

### Vergleich: Starke Säure vs. Schwache Säure (titriert mit $\text{NaOH}$)

| Merkmal der Titrationskurve | Starke Säure ($\text{HCl}$) + $\text{NaOH}$ | Schwache Säure ($\text{CH}_3\text{COOH}$) + $\text{NaOH}$ |
| :--- | :--- | :--- |
| **Start-pH ($V=0$)** | Sehr tief (z. B. $\text{pH} = 1$ bei $0{,}1\,\text{M}$) | Höher (z. B. $\text{pH} = 2{,}88$ bei $0{,}1\,\text{M}$) |
| **Verlauf bis ÄP** | Flacher Anstieg, dann extrem steiler Sprung | Erst steiler, dann **flacher Pufferbereich**! |
| **Halbäquivalenzpunkt (HÄP, $V = \frac{1}{2} V_{\text{ÄP}}$)** | Keine besondere Bedeutung | **$c(\text{HA}) = c(\text{A}^-) \implies \text{pH}_{\text{HÄP}} = pK_S$!** (Direkte Bestimmung von $pK_S$ aus dem Graphen!) |
| **pH am Äquivalenzpunkt (ÄP)** | **Exakt $\text{pH} = 7{,}0$** (es liegt nur neutrales $\text{NaCl}$ vor) | **Basisch ($\text{pH} > 7$, z. B. $8{,}7$)**, da am ÄP die korrespondierende schwache Base ($\text{CH}_3\text{COO}^-$) vorliegt! |
| **Geeigneter Indikator** | Bromthymolblau, Methylrot oder Phenolphthalein | **Phenolphthalein** (Umschlag pH $8{,}2\text{–}10{,}0$) |

---

## 5.5 Puffersysteme und Henderson-Hasselbalch-Gleichung

> [!info] Definition: Puffer und Henderson-Hasselbalch-Gleichung
> Ein **Puffer** ist eine wässrige Lösung, die eine **schwache Säure $\text{HA}$ und ihre korrespondierende schwache Base $\text{A}^-$** in vergleichbaren Konzentrationen enthält (optimales Verhältnis $1:1$).
> - **Wirkungsweise:**
>   - Bei Zugabe von $\text{H}_3\text{O}^+$ (Säure) fängt die Pufferbase $\text{A}^-$ die Protonen ab: $\text{A}^- + \text{H}_3\text{O}^+ \to \text{HA} + \text{H}_2\text{O}$.
>   - Bei Zugabe von $\text{OH}^-$ (Base) neutralisiert die Puffersäure $\text{HA}$ die Hydroxid-Ionen: $\text{HA} + \text{OH}^- \to \text{A}^- + \text{H}_2\text{O}$.
>   - Dadurch bleibt der pH-Wert bei mässiger Säure-/Basezugabe nahezu konstant!
>
> **Henderson-Hasselbalch-Gleichung (Puffergleichung):**
> $$\text{pH} = pK_S + \lg\left(\frac{c(\text{A}^-)}{c(\text{HA})}\right) = pK_S + \lg\left(\frac{n(\text{A}^-)}{n(\text{HA})}\right)$$
> *(Da sich $V_{\text{gesamt}}$ im Bruch herauskürzt, darf man direkt Stoffmengen einsetzen!)*
> **Optimaler Pufferbereich:** $\text{pH} = pK_S \pm 1$ (Verhältnis $\text{Base}:\text{Säure}$ zwischen $1:10$ und $10:1$).

### Biologisches Paradebeispiel: Der Kohlensäure-Hydrogencarbonat-Blutpuffer
Der menschliche Blut-pH-Wert muss streng im Bereich **$\text{pH} = 7{,}35\text{–}7{,}45$** (Mittel $7{,}40$) gehalten werden. Das wichtigste Puffersystem im Blutplasma ist das offene System:
$$\text{CO}_2\,(g) + \text{H}_2\text{O}\,(l) \rightleftharpoons \text{H}_2\text{CO}_3\,(aq) \rightleftharpoons \text{HCO}_3^-\,(aq) + \text{H}^+\,(aq) \qquad (pK_{S, \text{eff}} \approx 6{,}1 \text{ bei } 37\,^\circ\text{C})$$
- Obwohl $7{,}4$ ausserhalb von $6{,}1 \pm 1$ liegt (Verhältnis $\text{HCO}_3^- : \text{CO}_2 \approx 20 : 1$), funktioniert der Blutpuffer hervorragend, weil er ein **offenes System** ist: Überschüssiges $\text{CO}_2$ wird sofort über die **Lunge** abgeatmet (verstärkte Atmung bei Übersäuerung/Azidose), während die **Niere** $\text{HCO}_3^-$ reguliert!

---

## Musterbeispiele

> [!example] Musterbeispiel 1: pH-Wert einer schwachen Säure (mit Prüfung der Näherung)
> Berechne den pH-Wert einer $0{,}10\,\text{mol}\,\text{L}^{-1}$ Essigsäurelösung ($\text{CH}_3\text{COOH}$, $pK_S = 4{,}75$).
>
> **Lösung:**
> 1. Da $pK_S = 4{,}75 > 4$, wenden wir die Näherungsformel an:
>    $$\text{pH} = \frac{1}{2}\big(pK_S - \lg(c_0)\big) = \frac{1}{2}\big(4{,}75 - \lg(0{,}10)\big) = \frac{1}{2}\big(4{,}75 - (-1)\big) = \frac{5{,}75}{2} = \mathbf{2{,}88}$$
> 2. **Kontrolle der Näherung ($\alpha < 5\,\%$):**
>    $$c(\text{H}_3\text{O}^+) = 10^{-2{,}875} = 1{,}33 \cdot 10^{-3}\,\text{mol}\,\text{L}^{-1} \implies \alpha = \frac{1{,}33\cdot 10^{-3}}{0{,}10} = 1{,}33\,\% < 5\,\% \quad \checkmark$$

> [!example] Musterbeispiel 2: Pufferberechnung vor und nach Säurezugabe
> Ein $1{,}0\,\text{L}$-Acetatpuffer enthält $0{,}20\,\text{mol}$ Essigsäure ($pK_S = 4{,}75$) und $0{,}20\,\text{mol}$ Natriumacetat ($\text{CH}_3\text{COONa}$).
> a) Wie gross ist der pH-Wert des Puffers?
> b) Wie ändert sich der pH-Wert, wenn man $0{,}020\,\text{mol}$ festes $\text{NaOH}$ (ohne Volumenänderung) zugibt?
>
> **Lösung:**
> a) **Anfangs-pH:**
>    $$\text{pH} = pK_S + \lg\left(\frac{0{,}20}{0{,}20}\right) = 4{,}75 + \lg(1) = \mathbf{4{,}75}$$
> b) **Nach Zugabe von $0{,}020\,\text{mol}\,\text{NaOH}$:**
>    Die $\text{OH}^-$-Ionen reagieren vollständig mit der Puffersäure: $\text{HA} + \text{OH}^- \to \text{A}^- + \text{H}_2\text{O}$.
>    - Neue Stoffmenge Säure: $n(\text{HA}) = 0{,}20 - 0{,}020 = 0{,}18\,\text{mol}$
>    - Neue Stoffmenge Base: $n(\text{A}^-) = 0{,}20 + 0{,}020 = 0{,}22\,\text{mol}$
>    - Neuer pH:
>      $$\text{pH} = 4{,}75 + \lg\left(\frac{0{,}22}{0{,}18}\right) = 4{,}75 + 0{,}087 = \mathbf{4{,}84}$$
>    *(Vergleich: In $1\,\text{L}$ reinem Wasser hätte $0{,}020\,\text{mol}\,\text{NaOH}$ den pH von $7{,}0$ auf $12{,}3$ springen lassen! Im Puffer steigt er nur um $0{,}09$ Einheiten.)*

---

## Übungsaufgaben

> [!question] Aufgabe 1: Korrespondierende Säure-Base-Paare und Ampholyte
> Formuliere je eine Reaktionsgleichung, in der das Hydrogencarbonat-Ion ($\text{HCO}_3^-$)
> a) mit Wasser als Säure reagiert,
> b) mit Wasser als Base reagiert.
> Markiere jeweils die korrespondierenden Säure-Base-Paare.

> [!success]- Lösung anzeigen
> a) Als Säure: $\text{HCO}_3^- \text{ (S}_1) + \text{H}_2\text{O (B}_2) \rightleftharpoons \text{CO}_3^{2-} \text{ (B}_1) + \text{H}_3\text{O}^+ \text{ (S}_2)$
> b) Als Base: $\text{HCO}_3^- \text{ (B}_1) + \text{H}_2\text{O (S}_2) \rightleftharpoons \text{H}_2\text{CO}_3 \text{ (S}_1) + \text{OH}^- \text{ (B}_2)$

> [!question] Aufgabe 2: pH-Werte starker und schwacher Basen
> Berechne den pH-Wert folgender wässriger Lösungen bei $25\,^\circ\text{C}$:
> a) $c_0(\text{KOH}) = 0{,}0025\,\text{mol}\,\text{L}^{-1}$
> b) $c_0(\text{NH}_3) = 0{,}20\,\text{mol}\,\text{L}^{-1}$ ($pK_B(\text{NH}_3) = 4{,}75$)
> c) $c_0(\text{NaF}) = 0{,}10\,\text{mol}\,\text{L}^{-1}$ ($pK_S(\text{HF}) = 3{,}17$)

> [!success]- Lösung anzeigen
> a) Starke Base: $c(\text{OH}^-) = 0{,}0025\,\text{mol}\,\text{L}^{-1} \implies \text{pOH} = -\lg(0{,}0025) = 2{,}60 \implies \text{pH} = 14 - 2{,}60 = \mathbf{11{,}40}$.
> b) Schwache Base: $\text{pOH} = \frac{1}{2}(4{,}75 - \lg(0{,}20)) = \frac{1}{2}(4{,}75 + 0{,}70) = 2{,}72 \implies \text{pH} = 14 - 2{,}72 = \mathbf{11{,}28}$.
> c) $\text{Na}^+$ ist neutral, $\text{F}^-$ ist die korrespondierende Base von $\text{HF}$:
>    $pK_B(\text{F}^-) = 14 - 3{,}17 = 10{,}83$.
>    $\text{pOH} = \frac{1}{2}(10{,}83 - \lg(0{,}10)) = \frac{1}{2}(11{,}83) = 5{,}92 \implies \text{pH} = 14 - 5{,}92 = \mathbf{8{,}08}$ (schwach basisch!).

> [!question] Aufgabe 3: Titration einer Schwefelsäure-Probe
> $25{,}0\,\text{mL}$ einer Schwefelsäurelösung ($\text{H}_2\text{SO}_4$) werden bis zum Äquivalenzpunkt mit $32{,}5\,\text{mL}$ einer $\text{NaOH}$-Lösung ($c = 0{,}200\,\text{mol}\,\text{L}^{-1}$) titriert. Berechne die Konzentration $c(\text{H}_2\text{SO}_4)$.

> [!success]- Lösung anzeigen
> Gleichung (Achtung, zweiprotonige Säure!): $\text{H}_2\text{SO}_4 + 2\,\text{NaOH} \longrightarrow \text{Na}_2\text{SO}_4 + 2\,\text{H}_2\text{O}$.
> - $n(\text{NaOH}) = 0{,}200\,\text{mol}\,\text{L}^{-1} \cdot 0{,}0325\,\text{L} = 0{,}00650\,\text{mol}$.
> - $n(\text{H}_2\text{SO}_4) = \frac{1}{2} \cdot n(\text{NaOH}) = 0{,}00325\,\text{mol}$.
> - $c(\text{H}_2\text{SO}_4) = \dfrac{0{,}00325\,\text{mol}}{0{,}0250\,\text{L}} = \mathbf{0{,}130\,\text{mol}\,\text{L}^{-1}}$.

> [!question] Aufgabe 4: Herstellung eines Puffers durch Teilneutralisation
> Man mischt $100\,\text{mL}$ Ameisensäure ($\text{HCOOH}$, $c = 0{,}50\,\text{mol}\,\text{L}^{-1}$, $pK_S = 3{,}75$) mit $50\,\text{mL}$ Natronlauge ($\text{NaOH}$, $c = 0{,}40\,\text{mol}\,\text{L}^{-1}$). Berechne den resultierenden pH-Wert.

> [!success]- Lösung anzeigen
> - Anfangsstoffmengen: $n_0(\text{HCOOH}) = 0{,}50 \cdot 0{,}100 = 0{,}050\,\text{mol}$; $n_0(\text{OH}^-) = 0{,}40 \cdot 0{,}050 = 0{,}020\,\text{mol}$.
> - Neutralisation: $0{,}020\,\text{mol}$ $\text{HCOOH}$ werden zu Formiat ($\text{HCOO}^-$) umgesetzt.
> - Nach Reaktion: $n(\text{HCOOH}) = 0{,}050 - 0{,}020 = 0{,}030\,\text{mol}$; $n(\text{HCOO}^-) = 0{,}020\,\text{mol}$.
> - Puffer liegt vor! Henderson-Hasselbalch:
>   $$\text{pH} = 3{,}75 + \lg\left(\frac{0{,}020}{0{,}030}\right) = 3{,}75 - 0{,}18 = \mathbf{3{,}57}$$

---

## Active Recall (Selbsttest)

#flashcards

**Was ist der Unterschied zwischen einer Säure nach Brønsted und einer Base nach Brønsted?** :: Eine Säure ist ein Protonendonator ($\text{H}^+$-Abgeber), eine Base ein Protonenakzeptor ($\text{H}^+$-Aufnehmer).
**Warum hat eine Säure mit $pK_S = 2{,}0$ eine 100-mal grössere Säurekonstante $K_S$ als eine Säure mit $pK_S = 4{,}0$?** :: Weil die $pK_S$-Skala negativ dekadisch logarithmisch ist: $K_S = 10^{-2}$ vs. $10^{-4}$ (Faktor $10^2 = 100$).
**Welcher pH-Wert herrscht exakt am Halbäquivalenzpunkt einer Titration einer schwachen Säure mit $\text{NaOH}$?** :: $\text{pH} = pK_S$, weil exakt die Hälfte der Säure in ihre korrespondierende Base umgewandelt wurde ($c(\text{HA}) = c(\text{A}^-) \implies \lg(1) = 0$).
**Warum liegt der Äquivalenzpunkt bei der Titration von Essigsäure mit $\text{NaOH}$ im basischen Bereich ($\text{pH} \approx 8{,}7$)?** :: Am Äquivalenzpunkt wurde die gesamte Essigsäure in Natriumacetat umgewandelt; das Acetat-Ion ($\text{CH}_3\text{COO}^-$) ist eine schwache Base, die mit Wasser zu $\text{OH}^-$ protolysiert.
**Was passiert mit dem pH-Wert eines Puffers, wenn man ihn mit dem doppelten Volumen reinem Wasser verdünnt?** :: Er bleibt (in guter Näherung) konstant, da beide Konzentrationen $c(\text{A}^-)$ und $c(\text{HA})$ um denselben Faktor sinken und das Verhältnis $\frac{c(\text{A}^-)}{c(\text{HA})}$ unverändert bleibt (nur die Pufferkapazität sinkt).
**Warum kann man bei einer pH-Abnahme des Blutes (Azidose) durch schnelleres Atmen (Hyperventilation) gegensteuern?** :: Durch verstärktes Abatmen sinkt $c(\text{CO}_2)$ im Blut; nach Le Chatelier verschiebt sich $\text{H}^+ + \text{HCO}_3^- \rightleftharpoons \text{H}_2\text{CO}_3 \rightleftharpoons \text{H}_2\text{O} + \text{CO}_2$ nach rechts, wodurch $\text{H}^+$-Ionen verbraucht werden und der pH wieder steigt.

---

## Vernetzungen

- **Vorheriges Kapitel:** [[04_Reaktionskinetik_Energetik_und_Gleichgewicht]] (MWG & Le Chatelier als Basis für $K_S, K_W$, Puffer)
- **Nächstes Kapitel:** [[06_Redoxreaktionen_und_Elektrochemie]]
- **Chemie intern:** [[08_Biomolekuele_und_Kunststoffe]] (Aminosäuren als Ampholyte/Zwitterionen, pH-abhängige Proteindenaturierung)
- **Biologie:** [[05_Humanbiologie_Kreislauf_Atmung_Verdauung]] (Blutpuffer, Atmungsregulation, Magensäure)
- **Mathematik:** [[02_Funktionen_und_Funktionsklassen]] (Zehnerlogarithmus $\lg$ und Exponentialfunktion $10^x$)
- **Geografie:** [[03_Hydrologie_Gletscher_und_Naturgefahren]] (Kalk-Kohlensäure-Gleichgewicht, Karst, Ozeanversauerung)
- **Übersicht:** [[00_MOC_Chemie]] | [[04_Vernetzung_Interdisziplinaer]]
