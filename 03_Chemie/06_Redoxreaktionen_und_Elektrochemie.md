---
title: "Redoxreaktionen und Elektrochemie"
subject: "Chemie"
chapter: 6
tags:
  - passerelle2027
  - chemie
  - redox
  - elektrochemie
  - spannungsreihe
  - elektrolyse
bm_gap: "hoch"
status: "offen"
estimated_hours: 14
---

[[05_Saeuren_Basen_pH_und_Puffer|⬅️ Kapitel 5: Säuren, Basen & Puffer]] | [[00_MOC_Chemie|🧪 MOC Chemie]] | [[00_HOME_Passerelle_2027|🏠 Home]] | [[07_Organische_Chemie_Stoffklassen_und_Reaktionen|Kapitel 7: Organische Chemie ➡️]]

# 6. Redoxreaktionen und Elektrochemie

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP13_Chemie_Saeure_Base_Redox_und_Organik|EP13: Säure-Base, Redox & Organik]]
> ![[EP13_Chemie_Saeure_Base_Redox_und_Organik.mp3]]

> [!abstract] 🖼️ Elektrochemische Spannungsreihe (Daniell-Element ΔE⁰ = 1.10 V)
> ![[Grafik_Chemie_Redox_Organik.png]]

> [!tip] GIBB Technische BM (TALS) Kontext
> Aus der Physik (Elektrizitätslehre) und deinem technischen Beruf kennst du Spannung $U$, Stromstärke $I$, Ladung $Q = I \cdot t$, Batterien/Akkus und vielleicht Korrosion. **Neu und zentral für die Passerelle** sind das systematische Bestimmen von **Oxidationszahlen**, das Aufstellen komplexer **Redoxgleichungen im sauren und basischen Milieu**, die **elektrochemische Spannungsreihe** (Standardelektrodenpotentiale $E^0$), die **Nernst-Gleichung** (Konzentrationsabhängigkeit) sowie quantitative **Elektrolyse-Berechnungen mit dem Faraday-Gesetz**.

## Lernziele (SMK-Richtlinien)
- [ ] Oxidation, Reduktion, Oxidationsmittel und Reduktionsmittel als Elektronenübertragungsprozesse definieren.
- [ ] Oxidationszahlen (OZ) für Atome in anorganischen und organischen Verbindungen sowie Ionen regelkonform bestimmen.
- [ ] Komplexe Redoxgleichungen mithilfe von Oxidations- und Reduktions-Teilgleichungen im sauren ($\text{H}_3\text{O}^+$/$\text{H}^+$) und basischen ($\text{OH}^-$) Milieu ausgleichen.
- [ ] Aufbau und Funktion galvanischer Elemente (Daniell-Element, Standardwasserstoffelektrode, Salzbrücke) erklären und Anode/Kathode korrekt zuordnen.
- [ ] Mithilfe der elektrochemischen Spannungsreihe ($E^0$-Werte) die Freiwilligkeit von Redoxreaktionen vorhersagen und Standardzellspannungen $\Delta E^0$ berechnen.
- [ ] Die Nernst-Gleichung qualitativ und quantitativ anwenden (Konzentrationskette).
- [ ] Aufbau/Funktion von Batterien, Akkumulatoren, Brennstoffzellen, Korrosion (inkl. Opferanode) sowie Elektrolysen (inkl. Faraday-Gesetz) erklären und berechnen.

---

## 6.1 Grundbegriffe und Oxidationszahlen

> [!info] Definitionen: Redoxreaktion
> Eine **Redoxreaktion** ist eine chemische Reaktion mit **Elektronenübertragung** zwischen einem Elektronendonator und einem Elektronenakzeptor:
> - **Oxidation:** Elektronen**abgabe** $\implies$ die Oxidationszahl **steigt** (z. B. $\text{Zn} \to \text{Zn}^{2+} + 2\,e^-$).
> - **Reduktion:** Elektronen**aufnahme** $\implies$ die Oxidationszahl **sinkt** (z. B. $\text{Cu}^{2+} + 2\,e^- \to \text{Cu}$).
> - **Reduktionsmittel (RM):** Der Stoff, der Elektronen **abgibt** (und dabei selbst *oxidiert* wird!).
> - **Oxidationsmittel (OM):** Der Stoff, der Elektronen **aufnimmt** (und dabei selbst *reduziert* wird!).
> - **Disproportionierung:** Derselbe Stoff wird gleichzeitig oxidiert und reduziert (z. B. $2\,\text{H}_2\text{O}_2 \to 2\,\text{H}_2\text{O} + \text{O}_2$).

### Regeln zur Bestimmung von Oxidationszahlen (OZ, römische Ziffern)
Die Oxidationszahl ist die gedachte Ladung eines Atoms, wenn alle heteronuklearen Bindungselektronen vollständig dem **elektronegativeren** Partner zugeordnet werden. In der Praxis gelten folgende Hierarchieregeln (in dieser Reihenfolge!):
1. **Elemente** (auch $\text{O}_2, \text{S}_8, \text{Fe}$) haben stets die OZ **$0$**.
2. **Einatomige Ionen:** OZ entspricht der Ionenladung (z. B. $\text{Fe}^{3+}: +\text{III}$, $\text{Cl}^-: -\text{I}$).
3. **Fluor ($\text{F}$)** in Verbindungen: immer **$-\text{I}$** (elektronegativstes Element).
4. **Alkalimetalle (Gr. 1):** immer **$+\text{I}$**; **Erdalkalimetalle (Gr. 2):** immer **$+\text{II}$**; **$\text{Al}$:** **$+\text{III}$**.
5. **Wasserstoff ($\text{H}$)** in Verbindungen: fast immer **$+\text{I}$** (Ausnahme: Metallhydride wie $\text{NaH}$, dort $-\text{I}$).
6. **Sauerstoff ($\text{O}$)** in Verbindungen: fast immer **$-\text{II}$** (Ausnahmen: Peroxide wie $\text{H}_2\text{O}_2$, dort $-\text{I}$; mit Fluor in $\text{OF}_2$, dort $+\text{II}$).
7. **Summenregel:** Die Summe aller OZ ist bei einem neutralen Molekül gleich **$0$**, bei einem mehratomigen Ion gleich der **Ionenladung** (z. B. in $\text{MnO}_4^-$: $\text{OZ}(\text{Mn}) + 4\cdot(-2) = -1 \implies \text{OZ}(\text{Mn}) = +\text{VII}$).

### 5-Schritte-Rezept zum Ausgleichen von Redoxgleichungen
1. **OZ bestimmen** und die beiden Elemente finden, deren OZ sich ändert.
2. **Teilgleichungen (Oxidation und Reduktion)** getrennt aufschreiben; zuerst die Anzahl der oxidierten/reduzierten Atome ausgleichen, dann **Elektronen ($e^-$)** gemäss der OZ-Änderung ergänzen.
3. **Ladungsausgleich** in beiden Teilgleichungen:
   - Im **sauren Milieu** mit **$\text{H}^+$** (bzw. $\text{H}_3\text{O}^+$).
   - Im **basischen Milieu** mit **$\text{OH}^-$**.
4. **Stoffausgleich (O und H)** in beiden Teilgleichungen mit **$\text{H}_2\text{O}$**.
5. **Elektronen angleichen** (kleinstes gemeinsames Vielfaches der $e^-$ in Ox und Red), Teilgleichungen addieren und kürzen ($e^-$, $\text{H}_2\text{O}$, $\text{H}^+$/$\text{OH}^-$).

---

## 6.2 Galvanische Elemente, Spannungsreihe und Nernst-Gleichung

Trennung von Oxidation und Reduktion in zwei räumlich getrennte **Halbzellen** zwingt die Elektronen durch einen äusseren Stromkreis $\implies$ es entsteht eine nutzbare elektrische Spannung (**Galvanisches Element**, Umwandlung von chemischer in elektrische Energie).

```mermaid
flowchart LR
    subgraph A["Anode (Minuspol, Oxidation)"]
        Zn["Zn(s) -> Zn2+(aq) + 2 e-"]
    end
    subgraph K["Kathode (Pluspol, Reduktion)"]
        Cu["Cu2+(aq) + 2 e- -> Cu(s)"]
    end
    A -->|"Elektronenfluss e- (aeusserer Leiter, Voltmeter)"| K
    K <-->|"Ionenfluss ueber Salzbruecke / Diaphragma (Ladungsausgleich)"| A
```

**Unbedingt merken (gilt für Galvanische Elemente UND Elektrolysen!):**
- **Anode = Ort der Oxidation** (Merkwort: **AN-OX**, beides Vokale!)
- **Kathode = Ort der Reduktion** (Merkwort: **KA-RED**, beides Konsonanten!)
- *Polung ändert sich:* Im **galvanischen Element** ist die Anode der **Minuspol** ($-$), die Kathode der **Pluspol** ($+$). Bei der **Elektrolyse** (erzwungene Reaktion durch äussere Spannungsquelle) ist die Anode der **Pluspol** ($+$) und die Kathode der **Minuspol** ($-$)!

### Elektrochemische Spannungsreihe ($E^0$)
Da man ein einzelnes Halbzellenpotential nicht absolut messen kann, misst man alle Halbzellen unter **Standardbedingungen** ($T = 298\,\text{K}$, $p = 101{,}3\,\text{kPa}$, $c = 1\,\text{mol}\,\text{L}^{-1}$) gegen die **Standardwasserstoffelektrode (SHE: $2\,\text{H}^+ + 2\,e^- \rightleftharpoons \text{H}_2$)**, deren Potential per Definition $E^0 = \mathbf{0{,}00\,\text{V}}$ beträgt.

- **Stark negatives $E^0$** (z. B. $\text{Li}/\text{Li}^+: -3{,}04\,\text{V}$, $\text{Zn}/\text{Zn}^{2+}: -0{,}76\,\text{V}$): **Unedle Metalle**, sehr starke Reduktionsmittel (geben bereitwillig Elektronen ab).
- **Stark positives $E^0$** (z. B. $\text{Cu}/\text{Cu}^{2+}: +0{,}34\,\text{V}$, $\text{Ag}/\text{Ag}^+: +0{,}80\,\text{V}$, $\text{F}^-/\text{F}_2: +2{,}87\,\text{V}$): **Edle Metalle / starke Oxidationsmittel** (nehmen bereitwillig Elektronen auf).
- **Zellspannung (EMK) unter Standardbedingungen:**
  $$\Delta E^0 = E^0(\text{Kathode / Akzeptor}) - E^0(\text{Anode / Donator}) = E^0_{\text{grösser}} - E^0_{\text{kleiner}}$$
  Eine Redoxreaktion läuft freiwillig ab, wenn **$\Delta E^0 > 0$** (entspricht $\Delta G^0 = -z \cdot F \cdot \Delta E^0 < 0$).

### Nernst-Gleichung (Konzentrationsabhängigkeit)
Weichen die Ionenkonzentrationen von $1\,\text{mol}\,\text{L}^{-1}$ ab, berechnet sich das Halbzellenpotential $E$ bei $25\,^\circ\text{C}$ ($298{,}15\,\text{K}$) mit der **Nernst-Gleichung**:
$$E = E^0 + \frac{0{,}059\,\text{V}}{z} \cdot \lg\left(\frac{c(\text{Ox})}{c(\text{Red})}\right)$$
wobei $z$ die Anzahl übertragener Elektronen ist. (Feststoffe wie reines Metall $\text{Cu}\,(s)$ haben die Aktivität $1$!)
- **Beispiel für eine Metall-Halbzelle** ($\text{Me}^{z+} + z\,e^- \rightleftharpoons \text{Me}$): $E = E^0 + \dfrac{0{,}059\,\text{V}}{z} \cdot \lg\big(c(\text{Me}^{z+})\big)$.
- *Folge:* Je verdünnter die Metallionenlösung, desto negativer wird $E$ (das Metall löst sich leichter auf). So lassen sich sogar aus zwei identischen Elektroden mit unterschiedlicher Konzentration (**Konzentrationskette**) Spannungen erzeugen!

---

## 6.3 Batterien, Brennstoffzelle, Korrosion und Elektrolyse

| System | Typ / Prinzip | Zentrale Reaktionen / Besonderheiten |
| :--- | :--- | :--- |
| **Primärelement (Batterie)** | Nicht wiederaufladbar | z. B. Alkali-Mangan-Zelle ($\text{Zn} / \text{MnO}_2$) |
| **Sekundärelement (Akku)** | Wiederaufladbar (Entladen = galvanisch, Laden = Elektrolyse) | z. B. **Bleiakku** ($2\,\text{V}$/Zelle, $\text{Pb} + \text{PbO}_2 + 2\,\text{H}_2\text{SO}_4 \rightleftharpoons 2\,\text{PbSO}_4 + 2\,\text{H}_2\text{O}$), **Lithium-Ionen-Akku** (hohe Energiedichte, $\approx 3{,}7\,\text{V}$) |
| **$\text{H}_2/\text{O}_2$-Brennstoffzelle** | Kontinuierliche Zufuhr von Brennstoff & Oxidationsmittel | Anode: $2\,\text{H}_2 \to 4\,\text{H}^+ + 4\,e^-$; Kathode: $\text{O}_2 + 4\,\text{H}^+ + 4\,e^- \to 2\,\text{H}_2\text{O}$. Produkt: nur reines Wasser! |
| **Korrosion (Rosten von Eisen)** | Unerwünschtes Lokalelement an feuchter Luft | Eisen ($\text{Fe} \to \text{Fe}^{2+} + 2\,e^-$) bildet Anode; $\text{O}_2 + 2\,\text{H}_2\text{O} + 4\,e^- \to 4\,\text{OH}^-$ an edleren Stellen $\to$ Eisen(III)-oxidhydroxid (Rost). **Kathodischer Schutz (Opferanode):** Unedleres Metall ($\text{Zn}$ oder $\text{Mg}$) wird leitend verbunden und oxidiert *anstelle* von Eisen! |

### Elektrolyse und Faraday-Gesetz
Bei der **Elektrolyse** wird durch Anlegen einer äusseren Gleichspannung ($U > U_{\text{Zersetzung}} = \Delta E + U_{\text{Überspannung}}$) eine nicht-freiwillige Redoxreaktion erzwungen (Umwandlung elektrischer in chemische Energie, z. B. Gewinnung von Aluminium, Chlor-Alkali-Elektrolyse, Galvanisieren, Wasserspaltung zu $\text{H}_2$ und $\text{O}_2$).

> [!info] Faraday-Gesetz der Elektrolyse
> Die abgeschiedene Stoffmenge $n$ (und Masse $m$) an einer Elektrode ist direkt proportional zur geflossenen elektrischen Ladung $Q = I \cdot t$:
> $$n = \frac{Q}{z \cdot F} = \frac{I \cdot t}{z \cdot F} \qquad \Longrightarrow \qquad m = \frac{M \cdot I \cdot t}{z \cdot F}$$
> - $I$: Stromstärke in $\text{A}$ ($1\,\text{A} = 1\,\text{C}\,\text{s}^{-1}$)
> - $t$: Zeit in **Sekunden ($\text{s}$)**!
> - $z$: Anzahl der pro Formeleinheit übertragenen Elektronen (z. B. $\text{Cu}^{2+} \to \text{Cu}: z=2$; $\text{Al}^{3+} \to \text{Al}: z=3$)
> - $F$: **Faraday-Konstante** $= N_A \cdot e = \mathbf{96\,485\,\text{C}\,\text{mol}^{-1}}$ (Ladung von $1\,\text{mol}$ Elektronen).

> [!warning] Häufige Prüfungsfehler
> 1. **Zeit in Minuten/Stunden:** Im Faraday-Gesetz muss $t$ zwingend in **Sekunden ($\text{s}$)** eingesetzt werden!
> 2. **Anode/Kathode vertauschen:** Bei der Elektrolyse ist die Kathode der Minuspol (Kationen wandern dorthin und werden reduziert), beim galvanischen Element ist die Kathode der Pluspol. Merke dir IMMER: **Oxidation = Anode, Reduktion = Kathode**!
> 3. **$E^0$-Werte niemals multiplizieren!** Auch wenn man eine Halbgleichung beim Ausgleichen mit $2$ oder $3$ multipliziert (z. B. $2\,\text{Ag}^+ + 2\,e^- \to 2\,\text{Ag}$), bleibt das Standardpotential $E^0$ als intensive Grösse **exakt unverändert** ($+0{,}80\,\text{V}$, NICHT $+1{,}60\,\text{V}$)!

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Redoxgleichung im sauren Milieu aufstellen
> Permanganat-Ionen ($\text{MnO}_4^-$) oxidieren Eisen(II)-Ionen ($\text{Fe}^{2+}$) in saurer Lösung zu Eisen(III)-Ionen ($\text{Fe}^{3+}$), wobei $\text{Mn}^{2+}$ entsteht. Stelle die vollständige Redoxgleichung auf.
>
> **Lösung:**
> 1. **OZ bestimmen:** $\text{Mn}$ in $\text{MnO}_4^-$ ist $+\text{VII} \to \text{Mn}^{2+}$ ($+\text{II}$, Reduktion, $+5\,e^-$); $\text{Fe}^{2+}$ ($+\text{II}$) $\to \text{Fe}^{3+}$ ($+\text{III}$, Oxidation, $-1\,e^-$).
> 2. **Teilgleichungen (mit Ladungsausgleich durch $\text{H}^+$ und Stoffausgleich durch $\text{H}_2\text{O}$):**
>    - **Oxidation:** $\text{Fe}^{2+} \longrightarrow \text{Fe}^{3+} + e^-$ $\quad |\cdot 5$
>    - **Reduktion:** $\text{MnO}_4^- + 5\,e^- + 8\,\text{H}^+ \longrightarrow \text{Mn}^{2+} + 4\,\text{H}_2\text{O}$
>      *(Prüfung Ladung Reduktion: links $-1 - 5 + 8 = +2$; rechts $+2$. Prüfung O: links $4$, rechts $4$. Prüfung H: links $8$, rechts $8$. $\checkmark$)*
> 3. **Gesamtgleichung (Addition):**
>    $$\text{MnO}_4^- + 5\,\text{Fe}^{2+} + 8\,\text{H}^+ \longrightarrow \text{Mn}^{2+} + 5\,\text{Fe}^{3+} + 4\,\text{H}_2\text{O}$$

> [!example] Musterbeispiel 2: Galvanisches Element mit Nernst-Gleichung
> Ein Daniell-Element besteht aus einer Zink-Halbzelle ($E^0(\text{Zn}/\text{Zn}^{2+}) = -0{,}76\,\text{V}$, $c(\text{Zn}^{2+}) = 0{,}010\,\text{mol}\,\text{L}^{-1}$) und einer Kupfer-Halbzelle ($E^0(\text{Cu}/\text{Cu}^{2+}) = +0{,}34\,\text{V}$, $c(\text{Cu}^{2+}) = 1{,}0\,\text{mol}\,\text{L}^{-1}$). Berechne die Spannung $\Delta E$ bei $25\,^\circ\text{C}$.
>
> **Lösung:**
> - **Kathode (Cu, $c=1{,}0\,\text{M}$):** $E(\text{Cu}) = E^0 = +0{,}34\,\text{V}$.
> - **Anode (Zn, $z=2$, $c=0{,}010\,\text{M} = 10^{-2}\,\text{M}$):**
>   $$E(\text{Zn}) = -0{,}76\,\text{V} + \frac{0{,}059\,\text{V}}{2} \cdot \lg(10^{-2}) = -0{,}76\,\text{V} + 0{,}0295\,\text{V} \cdot (-2) = -0{,}819\,\text{V}$$
> - **Zellspannung:**
>   $$\Delta E = E(\text{Kathode}) - E(\text{Anode}) = +0{,}34\,\text{V} - (-0{,}819\,\text{V}) = \mathbf{1{,}16\,\text{V}}$$
>   *(Im Vergleich zu Standardbedingungen $\Delta E^0 = 1{,}10\,\text{V}$ ist die Spannung um $0{,}06\,\text{V}$ höher!)*

> [!example] Musterbeispiel 3: Faraday-Gesetz (Kupferraffination)
> Durch eine Kupfersulfatlösung ($\text{CuSO}_4$) fliesst $2{,}0$ Stunden lang ein konstanter Strom von $I = 5{,}0\,\text{A}$. Wie viel Gramm Kupfer ($M = 63{,}55\,\text{g}\,\text{mol}^{-1}$) werden an der Kathode abgeschieden?
>
> **Lösung:**
> - Kathodenreaktion: $\text{Cu}^{2+} + 2\,e^- \to \text{Cu} \implies z = 2$.
> - Zeit in Sekunden: $t = 2{,}0 \cdot 3600\,\text{s} = 7200\,\text{s}$.
> - Masse:
>   $$m(\text{Cu}) = \frac{M \cdot I \cdot t}{z \cdot F} = \frac{63{,}55\,\text{g}\,\text{mol}^{-1} \cdot 5{,}0\,\text{A} \cdot 7200\,\text{s}}{2 \cdot 96\,485\,\text{C}\,\text{mol}^{-1}} = \mathbf{11{,}86\,\text{g}}$$

---

## Übungsaufgaben

> [!question] Aufgabe 1: Oxidationszahlen bestimmen
> Bestimme die Oxidationszahlen aller Atome in:
> a) $\text{H}_2\text{SO}_4$  b) $\text{Cr}_2\text{O}_7^{2-}$  c) $\text{NH}_4^+$  d) $\text{CH}_3\text{OH}$ (Methanol, C-Atom)

> [!success]- Lösung anzeigen
> a) $\text{H}: +\text{I}$, $\text{O}: -\text{II}$, $\text{S}: +\text{VI}$ ($2(+1) + x + 4(-2) = 0 \implies x = +6$).
> b) $\text{O}: -\text{II}$, $\text{Cr}: +\text{VI}$ ($2x + 7(-2) = -2 \implies 2x = +12 \implies x = +6$).
> c) $\text{H}: +\text{I}$, $\text{N}: -\text{III}$ ($x + 4(+1) = +1 \implies x = -3$).
> d) $\text{H}: +\text{I}$, $\text{O}: -\text{II}$, $\text{C}: -\text{II}$ ($x + 4(+1) + (-2) = 0 \implies x = -2$).

> [!question] Aufgabe 2: Redoxgleichung im basischen Milieu
> Gleiche die Reaktion von Aluminium mit Nitrat-Ionen in **basischer** Lösung zu Aluminat ($\text{Al(OH)}_4^-$) und Ammoniak ($\text{NH}_3$) aus:
> $\text{Al} + \text{NO}_3^- \longrightarrow \text{Al(OH)}_4^- + \text{NH}_3$ (basisch).

> [!success]- Lösung anzeigen
> - **Oxidation:** $\text{Al}\,(0) \to \text{Al(OH)}_4^-\,(+\text{III})$:
>   $\text{Al} + 4\,\text{OH}^- \longrightarrow \text{Al(OH)}_4^- + 3\,e^-$ $\quad |\cdot 8$
> - **Reduktion:** $\text{NO}_3^-\,(+\text{V}) \to \text{NH}_3\,(-\text{III})$ ($8\,e^-$):
>   $\text{NO}_3^- + 8\,e^- + 6\,\text{H}_2\text{O} \longrightarrow \text{NH}_3 + 9\,\text{OH}^-$ $\quad |\cdot 3$
> - **Addition & Kürzen** ($32\,\text{OH}^-$ links vs. $27\,\text{OH}^-$ rechts $\to 5\,\text{OH}^-$ links):
>   $$8\,\text{Al} + 3\,\text{NO}_3^- + 5\,\text{OH}^- + 18\,\text{H}_2\text{O} \longrightarrow 8\,\text{Al(OH)}_4^- + 3\,\text{NH}_3$$

> [!question] Aufgabe 3: Spannungsreihe anwenden
> Gegeben: $E^0(\text{Ag}/\text{Ag}^+) = +0{,}80\,\text{V}$, $E^0(\text{Cu}/\text{Cu}^{2+}) = +0{,}34\,\text{V}$, $E^0(\text{H}_2/2\text{H}^+) = 0{,}00\,\text{V}$, $E^0(\text{Zn}/\text{Zn}^{2+}) = -0{,}76\,\text{V}$.
> a) Löst sich ein Kupferblech in verdünnter Salzsäure ($\text{H}^+$)? Begründe.
> b) Was geschieht, wenn man ein Kupferblech in eine Silbernitratlösung ($\text{AgNO}_3$) taucht? Formuliere die Gleichung und berechne $\Delta E^0$.

> [!success]- Lösung anzeigen
> a) **Nein.** Da $E^0(\text{Cu}/\text{Cu}^{2+}) = +0{,}34\,\text{V} > E^0(\text{H}_2/2\text{H}^+) = 0{,}00\,\text{V}$, ist Kupfer edler als Wasserstoff ($\Delta E^0 = 0{,}00 - 0{,}34 = -0{,}34\,\text{V} < 0$, nicht freiwillig).
> b) **Ja, freiwillige Reaktion:** Kupfer löst sich auf (Lösung wird blau durch $\text{Cu}^{2+}$), und elementares Silber scheidet sich ab:
>    $\text{Cu} + 2\,\text{Ag}^+ \longrightarrow \text{Cu}^{2+} + 2\,\text{Ag}$.
>    $\Delta E^0 = +0{,}80\,\text{V} - (+0{,}34\,\text{V}) = \mathbf{+0{,}46\,\text{V}}$.

> [!question] Aufgabe 4: Elektrolyse von Wasser
> Bei der Elektrolyse von angesäuertem Wasser wird $30\,\text{min}$ lang ein Strom von $I = 2{,}5\,\text{A}$ angelegt. Welches Volumen Wasserstoffgas ($\text{H}_2$) entsteht unter Normbedingungen ($V_m = 22{,}41\,\text{L}\,\text{mol}^{-1}$)?

> [!success]- Lösung anzeigen
> - Kathode: $2\,\text{H}^+ + 2\,e^- \to \text{H}_2 \implies z = 2$ pro $\text{mol}\,\text{H}_2$.
> - $t = 30 \cdot 60\,\text{s} = 1800\,\text{s}$.
> - $n(\text{H}_2) = \dfrac{I \cdot t}{z \cdot F} = \dfrac{2{,}5\,\text{A} \cdot 1800\,\text{s}}{2 \cdot 96\,485\,\text{C}\,\text{mol}^{-1}} = 0{,}02332\,\text{mol}$.
> - $V(\text{H}_2) = 0{,}02332\,\text{mol} \cdot 22{,}41\,\text{L}\,\text{mol}^{-1} = \mathbf{0{,}523\,\text{L}}$.

---

## Active Recall (Selbsttest)

#flashcards

**Woran erkennt man sofort, ob ein Stoff als Oxidationsmittel gewirkt hat?** :: Er hat Elektronen aufgenommen, seine Oxidationszahl ist gesunken (er wurde selbst reduziert).
**Welche Aufgabe hat die Salzbrücke (oder das Diaphragma) im Daniell-Element?** :: Sie schliesst den inneren Stromkreis durch Ionenwanderung (Ladungsausgleich in beiden Halbzellen), verhindert aber gleichzeitig die direkte Vermischung der beiden Lösungen.
**Wie funktioniert eine Zink-Opferanode an einem Schiffsrumpf aus Stahl?** :: Zink ist unedler als Eisen ($E^0(\text{Zn}) = -0{,}76\,\text{V} < E^0(\text{Fe}) = -0{,}44\,\text{V}$). Bei elektrisch leitender Verbindung im Salzwasser wird bevorzugt das Zink oxidiert (Anode), während der Eisenrumpf zur Kathode wird und vor Oxidation geschützt bleibt.
**Warum darf man Standardpotentiale $E^0$ beim Ausgleichen von Redoxgleichungen nicht mit den stöchiometrischen Koeffizienten multiplizieren?** :: Weil das elektrische Potential (Spannung in Volt = Energie pro Ladung) eine intensive Grösse ist, die unabhängig von der Stoffmenge ist.
**Welcher Unterschied besteht zwischen der Anode im galvanischen Element und der Anode bei einer Elektrolyse?** :: An der Anode findet **immer** die Oxidation statt. Im galvanischen Element ist sie der Minuspol, bei der Elektrolyse der Pluspol.
**Was passiert mit der Spannung einer Konzentrationskette, wenn sich die beiden Ionenkonzentrationen angleichen?** :: Die Spannung sinkt und erreicht exakt $0\,\text{V}$, sobald beide Konzentrationen gleich gross sind (chemisches Gleichgewicht, $\lg(1) = 0$).

---

## Vernetzungen

- **Vorheriges Kapitel:** [[05_Saeuren_Basen_pH_und_Puffer]]
- **Nächstes Kapitel:** [[07_Organische_Chemie_Stoffklassen_und_Reaktionen]] (Oxidation von Alkoholen/Aldehyden!)
- **Physik:** [[04_Elektrostatik_und_Elektrischer_Strom]] (Spannung, Stromstärke, Ladung $Q = I\cdot t$, elektrische Energie)
- **Biologie:** [[02_Enzyme_und_Stoffwechsel_Atmung_Photosynthese]] (Zellatmung, Atmungskette & Photosynthese als biologische Redoxketten mit $\text{NADH}/\text{O}_2$)
- **Mathematik:** [[02_Funktionen_und_Funktionsklassen]] (Logarithmus in der Nernst-Gleichung)
- **Übersicht:** [[00_MOC_Chemie]] | [[04_Vernetzung_Interdisziplinaer]]
