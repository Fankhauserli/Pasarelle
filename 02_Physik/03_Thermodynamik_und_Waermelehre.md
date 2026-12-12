---
title: "03 Thermodynamik und Wärmelehre"
subject: "Physik"
chapter: 3
tags:
  - passerelle2027
  - physik
  - thermodynamik
  - waermelehre
  - gasgesetze
  - entropie
bm_gap: "mittel"
status: "offen"
estimated_hours: 6
---

# 03 Thermodynamik und Wärmelehre

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP10_Physik_Mechanik_Thermo_und_Elektrizitaet|EP10: Mechanik, Thermodynamik & Induktion]]
> ![[EP10_Physik_Mechanik_Thermo_und_Elektrizitaet.mp3]]

> [!abstract] 🖼️ p-V-Diagramm (Zustandsänderungen) & Kondensator-Kurven
> ![[Grafik_Physik_Thermo_Kondensator.png]]

> **Navigation:** [[02_Arbeit_Energie_Impuls_und_Drehbewegung|⬅️ Kapitel 02]] | [[00_MOC_Physik|📚 MOC Physik]] | [[04_Elektrostatik_und_Elektrischer_Strom|Nächstes Kapitel ➡️]] | [[00_HOME_Passerelle_2027|🏠 Home]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Was du bereits beherrschst:** Temperaturskalen, Längen- und Volumenausdehnung, spezifische Wärmekapazität, Mischungsregel sowie einfache Anwendungen des idealen Gasgesetzes kennst du aus der TALS.
> **Was neu oder tiefer ist:** Die **kinetische Gastheorie** (mikroskopische Deutung von Druck und Temperatur), das systematische Rechnen mit den vier **Zustandsänderungen im $p$-$V$-Diagramm** (insbesondere **adiabatisch** und **isotherm** inkl. Volumenarbeit), der **1. und 2. Hauptsatz der Thermodynamik**, der Begriff der **Entropie** sowie **Carnot-Wirkungsgrad** und **Wärmepumpen-Leistungszahl**.

---

## Lernziele (SMK-Richtlinien)

- [ ] Celsius- und Kelvin-Skala sicher umrechnen und die thermische Längen- und Volumenausdehnung (inkl. Anomalie des Wassers) berechnen und erklären.
- [ ] Kalorimetrische Aufgaben mit Temperaturänderungen und Phasenübergängen (Schmelz- und Verdampfungswärme) lösen.
- [ ] Die drei Arten des Wärmetransports (Leitung, Konvektion, Strahlung) unterscheiden und quantitativ berechnen (Wärmeleitung, Stefan-Boltzmann-Gesetz).
- [ ] Das ideale Gasgesetz ($pV = nRT = Nk_BT$) und die Grundgleichung der kinetischen Gastheorie anwenden.
- [ ] Isobare, isochore, isotherme und adiabatische Zustandsänderungen im $p$-$V$-Diagramm zeichnen und Wärme $Q$, Arbeit $W$ sowie Änderung der inneren Energie $\Delta U$ bestimmen.
- [ ] Den 1. und 2. Hauptsatz der Thermodynamik formulieren, Entropie qualitativ deuten sowie den Carnot-Wirkungsgrad von Wärmekraftmaschinen und die Leistungszahl von Wärmepumpen berechnen.

---

## 1. Temperatur, Wärmeausdehnung und Kalorimetrie

### Temperaturskalen
Temperatur ist ein Mass für die **mittlere kinetische Energie der ungeordneten Teilchenbewegung** (Brownsche Molekularbewegung). Am **absoluten Nullpunkt** ($0\text{ K} = -273.15^\circ\text{C}$) kommt die klassische thermische Bewegung zum Stillstand.
$$T\text{ [K]} = \vartheta\text{ [}^\circ\text{C]} + 273.15 \qquad \text{und für Temperaturdifferenzen: } \Delta T = \Delta \vartheta$$

### Thermische Ausdehnung
Erwärmt man einen Körper, schwingen seine Atome stärker um ihre Gleichgewichtslage; da das Bindungspotential asymmetrisch ist, nimmt der mittlere Atomabstand zu:
- **Längenausdehnung (Festkörper):** $\Delta l = l_0 \cdot \alpha \cdot \Delta T \implies l = l_0(1 + \alpha \Delta T)$ ($\alpha$ = Längenausdehnungskoeffizient [$\text{K}^{-1}$]).
- **Volumenausdehnung (Festkörper & Flüssigkeiten):** $\Delta V = V_0 \cdot \gamma \cdot \Delta T \implies V = V_0(1 + \gamma \Delta T)$. Für isotrope Festkörper gilt näherungsweise $\gamma \approx 3\alpha$.

**Anomalie des Wassers:** Zwischen $0^\circ\text{C}$ und $4^\circ\text{C}$ zieht sich Wasser beim Erwärmen zusammen; bei **$4^\circ\text{C}$** besitzt es seine **höchste Dichte** ($\rho \approx 1000\text{ kg/m}^3$). Beim Gefrieren vergrössert sich das Volumen sprunghaft um ca. $9\%$ (offene Kristallstruktur durch Wasserstoffbrücken). *Ökologische Folge:* Seen frieren von oben nach unten zu; am Seegrund herrschen im Winter etwa $4^\circ\text{C}$, sodass Fische überleben können.

### Wärmemenge, Mischungsregel und Phasenübergänge
**Wärme $Q$** [$\text{J}$] ist die Prozessgrösse der über eine Systemgrenze transportierten thermischen Energie.

> [!info] Grundgleichungen der Kalorimetrie
> - **Temperaturänderung (ohne Phasenwechsel):**
>   $$Q = m \cdot c \cdot \Delta T$$
>   mit spezifischer Wärmekapazität $c$ [$\text{J/(kg}\cdot\text{K)}$] (Wasser: $c_W = 4186\text{ J/(kg}\cdot\text{K)}$).
> - **Schmelzen / Erstarren** (bei konstanter Schmelztemperatur $T_S$):
>   $$Q_S = m \cdot L_S \quad \text{(Wasser/Eis: } L_S = 334\text{ kJ/kg)}$$
> - **Verdampfen / Kondensieren** (bei konstanter Siedetemperatur $T_V$):
>   $$Q_V = m \cdot L_V \quad \text{(Wasser bei } 100^\circ\text{C: } L_V = 2257\text{ kJ/kg)}$$
> - **Richmannsche Mischungsregel** (abgeschlossenes Kalorimeter):
>   $$Q_{\text{abgegeben}} + Q_{\text{aufgenommen}} = 0 \quad \text{bzw.} \quad |Q_{\text{ab}}| = |Q_{\text{auf}}|$$

*Wichtig:* Während eines Phasenübergangs bleibt die Temperatur trotz weiterer Wärmezufuhr **konstant**, da die gesamte zugeführte Energie zum Aufbrechen zwischenmolekularer Bindungen (potentielle Energie der Teilchen) verbraucht wird!

---

## 2. Wärmetransport (Leitung, Konvektion, Strahlung)

| Mechanismus | Physikalisches Prinzip | Medium nötig? | Formel / Gesetz |
| :--- | :--- | :---: | :--- |
| **Wärmeleitung** | Energieübertrag durch Stösse benachbarter Teilchen / freie Elektronen (Metalle leiten gut!) | Ja (v. a. Festkörper) | Wärmestrom $\dot{Q} = \frac{\Delta Q}{\Delta t} = \lambda \cdot \frac{A}{d} \cdot \Delta T$ ($\lambda$: Wärmeleitfähigkeit [$\text{W/(m}\cdot\text{K)}$]) |
| **Konvektion** | Wärmetransport durch makroskopische Strömung erwärmter Materie (Dichteunterschiede) | Ja (Fluide: Gase, Flüssigkeiten) | Heizkörperluft, Golfstrom, Thermik in der Atmosphäre |
| **Wärmestrahlung** | Emission elektromagnetischer Wellen (v. a. Infrarot); funktioniert im Vakuum! | **Nein** | **Stefan-Boltzmann-Gesetz:** $P = \varepsilon \cdot \sigma \cdot A \cdot T^4$ ($\sigma = 5.67 \cdot 10^{-8}\text{ W/(m}^2\text{K}^4)$) |

---

## 3. Kinetische Gastheorie und ideales Gasgesetz

Ein **ideales Gas** besteht aus punktförmigen Teilchen (kein Eigenvolumen), die keine Anziehungskräfte aufeinander ausüben und vollkommen elastisch miteinander und mit den Gefässwänden stossen. Reale Gase verhalten sich bei **niedrigem Druck** und **hoher Temperatur** (weit weg vom Verflüssigungspunkt) annähernd ideal.

> [!info] Zustandsgleichung des idealen Gases
> $$p \cdot V = n \cdot R \cdot T = N \cdot k_B \cdot T$$
> - $p$: Druck [$\text{Pa}$], $V$: Volumen [$\text{m}^3$], $T$: absolute Temperatur [$\text{K}$] (niemals $^\circ\text{C}$!)
> - $n = \frac{m}{M} = \frac{N}{N_A}$: Stoffmenge [$\text{mol}$], $N$: Teilchenzahl
> - $R = 8.314\text{ J/(mol}\cdot\text{K)}$ (universelle Gaskonstante), $k_B = \frac{R}{N_A} = 1.381 \cdot 10^{-23}\text{ J/K}$ (Boltzmann-Konstante)
> - Für eine konstante Gasmenge ($n = \text{konst.}$) gilt: $\frac{p_1 V_1}{T_1} = \frac{p_2 V_2}{T_2}$

### Kinetische Gastheorie (Verbindung Mikro- $\leftrightarrow$ Makrowelt)
Der Gasdruck entsteht durch unzählige elastische Stösse der Moleküle gegen die Behälterwand:
$$p \cdot V = \frac{1}{3} N m \overline{v^2} \implies \overline{E_{\text{kin,trans}}} = \frac{1}{2} m \overline{v^2} = \frac{3}{2} k_B T$$
Die mittlere quadratische Teilchengeschwindigkeit beträgt somit $v_{\text{rms}} = \sqrt{\overline{v^2}} = \sqrt{\frac{3 k_B T}{m}} = \sqrt{\frac{3 R T}{M}}$. Leichte Gase (wie $\text{H}_2$, $\text{He}$) bewegen sich bei gleicher Temperatur deutlich schneller als schwere Gase (wie $\text{CO}_2$).

**Innere Energie $U$ eines idealen Gases:** Nach dem Gleichverteilungssatz trägt jeder **Freiheitsgrad** $f$ pro Teilchen $\frac{1}{2} k_B T$ bei:
$$U = \frac{f}{2} N k_B T = \frac{f}{2} n R T$$
- Einatomiges Gas (z. B. $\text{He}$, $\text{Ar}$): $f = 3$ (nur Translation).
- Zweiatomiges Gas bei Raumtemperatur (z. B. $\text{N}_2$, $\text{O}_2$): $f = 5$ (3 Translation + 2 Rotation).
- Mehratomiges Gas (z. B. $\text{H}_2\text{O}$, $\text{CO}_2$): $f = 6$.

---

## 4. Hauptsätze der Thermodynamik, Zustandsänderungen und Carnot

> [!info] 1. Hauptsatz der Thermodynamik (Energieerhaltung)
> Die Änderung der inneren Energie $\Delta U$ eines geschlossenen Systems ist gleich der Summe aus zugeführter Wärme $Q$ und am System verrichteter Arbeit $W$:
> $$\Delta U = Q + W$$
> **Vorzeichenkonvention (Ego-Perspektive des Systems):**
> - $Q > 0$: Wärme wird *zugeführt*; $Q < 0$: Wärme wird *abgegeben*.
> - $W > 0$: Arbeit wird *am* Gas verrichtet (Kompression, $\Delta V < 0$); $W < 0$: Gas verrichtet Arbeit (Expansion, $\Delta V > 0$).
> - **Volumenänderungsarbeit:** $W = -\int_{V_1}^{V_2} p(V)\,\mathrm{d}V$ (negative Fläche unter der Kurve im $p$-$V$-Diagramm!).

### Die vier speziellen Zustandsänderungen eines idealen Gases

| Zustandsänderung | Konstant | Gesetzesbeziehung | Innere Energie $\Delta U$ | Volumenarbeit $W$ | Wärme $Q = \Delta U - W$ |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Isochor** | $V = \text{konst.}$ | $\frac{p_1}{T_1} = \frac{p_2}{T_2}$ | $\Delta U = n C_V \Delta T$ | $W = 0$ | $Q = \Delta U = n C_V \Delta T$ |
| **Isobar** | $p = \text{konst.}$ | $\frac{V_1}{T_1} = \frac{V_2}{T_2}$ | $\Delta U = n C_V \Delta T$ | $W = -p \Delta V = -n R \Delta T$ | $Q = n C_p \Delta T$ (mit $C_p = C_V + R$) |
| **Isotherm** | $T = \text{konst.}$ | $p_1 V_1 = p_2 V_2$ (Boyle-Mariotte) | $\Delta U = 0$ | $W = -n R T \ln\left(\frac{V_2}{V_1}\right)$ | $Q = -W = n R T \ln\left(\frac{V_2}{V_1}\right)$ |
| **Adiabatisch** | $Q = 0$ | $p V^\kappa = \text{konst.}$, $T V^{\kappa - 1} = \text{konst.}$ | $\Delta U = W = n C_V \Delta T$ | $W = \Delta U$ | $Q = 0$ |

Dabei ist $\kappa = \frac{C_p}{C_V} = \frac{f+2}{f}$ der **Adiabatenexponent** (einatomig: $\kappa = \frac{5}{3} \approx 1.67$; zweiatomig/Luft: $\kappa = \frac{7}{5} = 1.40$). Im $p$-$V$-Diagramm verläuft eine Adiabate stets **steiler** als eine Isotherme!

### 2. Hauptsatz der Thermodynamik und Entropie
Der 1. Hauptsatz verbietet nicht, dass Wärme von selbst von kalt nach warm fliesst oder dass ein Schiff das Meer abkühlt, um seinen Motor anzutreiben. Dies schliesst erst der **2. Hauptsatz** aus:

> [!info] 2. Hauptsatz der Thermodynamik
> - **Clausius-Formulierung:** Wärme geht von selbst (ohne äussere Arbeitszufuhr) stets nur vom wärmeren zum kälteren Körper über.
> - **Kelvin-Planck-Formulierung:** Es gibt keine periodisch arbeitende Maschine, die Wärme aus einem einzigen Reservoir vollständig in mechanische Arbeit umwandelt (kein *Perpetuum mobile 2. Art*).
> - **Entropie-Formulierung:** In einem abgeschlossenen System nimmt die **Entropie** $S$ [$\text{J/K}$] bei jedem realen (irreversiblen) Prozess zu und bleibt nur bei idealisierten reversiblen Prozessen konstant:
>   $$\Delta S_{\text{ges}} \ge 0 \qquad \text{mit } \Delta S = \frac{Q_{\text{rev}}}{T}$$
>   Mikroskopisch (Boltzmann: $S = k_B \ln \Omega$) ist Entropie ein Mass für die Anzahl realisierbarer Mikrozustände (oft anschaulich als «Unordnung» oder Energieentwertung beschrieben).

### Wärmekraftmaschinen (WKM) und Wärmepumpen (WP)

```mermaid
flowchart LR
    subgraph WKM["Wärmekraftmaschine (z.B. Motor, Kraftwerk)"]
        TH1["Warmes Reservoir (T_H)"] -->|"Q_zu"| M1["Kreisprozess"]
        M1 -->|"Nutzarbeit |W| = Q_zu - |Q_ab|"| NUTZ1["Mechanische Arbeit"]
        M1 -->|"Abwärme |Q_ab|"| TC1["Kaltes Reservoir (T_C)"]
    end
    subgraph WP["Wärmepumpe (z.B. Gebäudeheizung)"]
        TC2["Umgebung (T_C)"] -->|"Q_auf"| M2["Kreisprozess"]
        ARB2["Elektr. Arbeit W_el"] --> M2
        M2 -->|"Heizwärme |Q_ab| = Q_auf + W_el"| TH2["Wohnraum (T_H)"]
    end
```

Der maximal theoretisch erreichbare Wirkungsgrad einer Wärmekraftmaschine zwischen $T_H$ (heiss, in Kelvin!) und $T_C$ (kalt, in Kelvin!) wird vom idealen **Carnot-Kreisprozess** (2 Isothermen + 2 Adiabaten) erreicht:
- **Wärmekraftmaschine (Wirkungsgrad $\eta$):**
  $$\eta = \frac{|W_{\text{nutz}}|}{Q_{\text{zu}}} = 1 - \frac{|Q_{\text{ab}}|}{Q_{\text{zu}}} \le \eta_{\text{Carnot}} = 1 - \frac{T_C}{T_H}$$
- **Wärmepumpe (Leistungszahl $\varepsilon_{\text{WP}}$ oder COP):**
  $$\varepsilon_{\text{WP}} = \frac{|Q_{\text{Heiz}}|}{W_{\text{el}}} \le \varepsilon_{\text{Carnot,WP}} = \frac{T_H}{T_H - T_C}$$
  *(Bemerkenswert: $\varepsilon_{\text{WP}} > 1$ ist kein Widerspruch zum 1. Hauptsatz, da die Wärmepumpe kostenlose Umweltwärme «hochpumpt»!)*

> [!warning] Häufige Prüfungsfehler in der Thermodynamik
> 1. **Celsius statt Kelvin einsetzen:** Im idealen Gasgesetz ($pV=nRT$), bei Stefan-Boltzmann ($T^4$) und beim Carnot-Wirkungsgrad ($1 - T_C/T_H$) **muss** $T$ zwingend in Kelvin stehen! Nur bei Differenzen $\Delta T$ (z. B. $Q=mc\Delta T$) sind $^\circ\text{C}$ und $\text{K}$ identisch.
> 2. **Phasenübergänge vergessen:** Wenn Eis von $-10^\circ\text{C}$ auf Wasser von $+20^\circ\text{C}$ erwärmt wird, braucht es **drei** Terme: Eis erwärmen ($c_{\text{Eis}}$) + Eis schmelzen ($L_S$) + Wasser erwärmen ($c_{\text{Wasser}}$)!
> 3. **Vorzeichen von $W$ im 1. Hauptsatz:** Achte konsequent auf die Definition: Bei $\Delta U = Q + W$ ist $W$ bei *Expansion* negativ ($W < 0$, das Gas leistet Arbeit nach aussen).

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Kalorimetrie mit Phasenübergang
> In ein isoliertes Gefäss mit $m_W = 0.50\text{ kg}$ Wasser von $\vartheta_W = 40^\circ\text{C}$ wird ein Eiswürfel der Masse $m_E = 0.15\text{ kg}$ und der Temperatur $\vartheta_E = -10^\circ\text{C}$ gegeben. Berechne die resultierende Mischtemperatur $\vartheta_M$.
> *(Stoffwerte: $c_W = 4186\text{ J/(kg}\cdot\text{K)}$, $c_E = 2100\text{ J/(kg}\cdot\text{K)}$, $L_S = 334\,000\text{ J/kg}$.)*
>
> **Lösung:**
> **1. Prüfen, ob das gesamte Eis schmilzt:**
> Maximal vom Wasser bis $0^\circ\text{C}$ abgebbare Energie:
> $Q_{W,\max} = m_W c_W (40 - 0) = 0.50 \cdot 4186 \cdot 40 = 83\,720\text{ J}$.
> Benötigte Energie, um das Eis auf $0^\circ\text{C}$ zu erwärmen und komplett zu schmelzen:
> $Q_{E,\text{ges}} = m_E c_E (0 - (-10)) + m_E L_S = 0.15 \cdot 2100 \cdot 10 + 0.15 \cdot 334\,000 = 3\,150 + 50\,100 = 53\,250\text{ J}$.
> Da $83\,720\text{ J} > 53\,250\text{ J}$, schmilzt das Eis vollständig und $\vartheta_M > 0^\circ\text{C}$.
>
> **2. Energiebilanz $|Q_{\text{ab}}| = |Q_{\text{auf}}|$:**
> $$m_W c_W (40 - \vartheta_M) = 53\,250\text{ J} + m_E c_W (\vartheta_M - 0)$$
> $$83\,720 - 2093\,\vartheta_M = 53\,250 + 627.9\,\vartheta_M$$
> $$30\,470 = 2720.9\,\vartheta_M \implies \vartheta_M \approx \underline{\underline{11.2^\circ\text{C}}}$$

> [!example] Musterbeispiel 2: Adiabatische Kompression im Dieselmotor
> Luft ($\kappa = 1.40$) wird im Zylinder eines Dieselmotors von $V_1 = 0.50\text{ L}$ bei $p_1 = 1.0\text{ bar}$ und $\vartheta_1 = 27^\circ\text{C}$ adiabatisch auf $V_2 = 0.025\text{ L}$ (Verdichtungsverhältnis $20:1$) komprimiert. Berechne Endtemperatur $\vartheta_2$ und Enddruck $p_2$.
>
> **Lösung:**
> $T_1 = 27 + 273.15 = 300.15\text{ K}$.
> **Endtemperatur** aus $T_1 V_1^{\kappa - 1} = T_2 V_2^{\kappa - 1}$:
> $$T_2 = T_1 \left(\frac{V_1}{V_2}\right)^{\kappa - 1} = 300.15 \cdot (20)^{0.40} = 300.15 \cdot 3.3145 \approx 994.8\text{ K} \implies \vartheta_2 \approx \underline{\underline{722^\circ\text{C}}}$$
> *(Genau deshalb entzündet sich der eingespritzte Diesel selbstständig ohne Zündkerze!)*
> **Enddruck** aus $p_1 V_1^\kappa = p_2 V_2^\kappa$:
> $$p_2 = p_1 \left(\frac{V_1}{V_2}\right)^\kappa = 1.0\text{ bar} \cdot (20)^{1.40} \approx \underline{\underline{66.3\text{ bar}}}$$

> [!example] Musterbeispiel 3: Carnot-Wärmepumpe für ein Einfamilienhaus
> Eine Wärmepumpe entzieht der Aussenluft ($\vartheta_C = -3^\circ\text{C}$) Wärme und heizt einen Warmwasserspeicher auf $\vartheta_H = 47^\circ\text{C}$. Sie erreicht $50\%$ der idealen Carnot-Leistungszahl. Wie viel elektrische Leistung $P_{\text{el}}$ wird benötigt, um eine Heizleistung von $\dot{Q}_{\text{Heiz}} = 10\text{ kW}$ bereitzustellen?
>
> **Lösung:**
> $T_C = 270.15\text{ K}$, $T_H = 320.15\text{ K}$, $\Delta T = 50\text{ K}$.
> Carnot-Leistungszahl: $\varepsilon_{\text{Carnot}} = \frac{T_H}{T_H - T_C} = \frac{320.15}{50} = 6.403$.
> Reale Leistungszahl: $\varepsilon_{\text{real}} = 0.50 \cdot 6.403 = 3.20$.
> Elektrische Leistung: $P_{\text{el}} = \frac{\dot{Q}_{\text{Heiz}}}{\varepsilon_{\text{real}}} = \frac{10\text{ kW}}{3.20} \approx \underline{\underline{3.12\text{ kW}}}$.

---

## Übungsaufgaben

> [!question] Aufgabe 1: Thermische Ausdehnung einer Eisenbahnschiene
> Eine Stahlschiene ($\alpha = 1.2 \cdot 10^{-5}\text{ K}^{-1}$) ist bei $10^\circ\text{C}$ genau $120\text{ m}$ lang. Um wie viele Zentimeter verlängert sie sich an einem heissen Sommertag bei $45^\circ\text{C}$?

> [!success]- Lösung anzeigen
> $\Delta T = 45 - 10 = 35\text{ K}$.
> $\Delta l = l_0 \cdot \alpha \cdot \Delta T = 120\text{ m} \cdot 1.2 \cdot 10^{-5}\text{ K}^{-1} \cdot 35\text{ K} = 0.0504\text{ m} = \underline{\underline{5.04\text{ cm}}}$.

> [!question] Aufgabe 2: Wärmeleitung durch eine Hauswand
> Eine Backsteinwand ($A = 20\text{ m}^2$, Dicke $d = 0.30\text{ m}$, $\lambda = 0.70\text{ W/(m}\cdot\text{K)}$) trennt einen Innenraum ($20^\circ\text{C}$) von der winterlichen Aussenluft ($-5^\circ\text{C}$).
> a) Wie gross ist der Wärmestrom $\dot{Q}$ durch die Wand?
> b) Wie viel Wärmeenergie (in $\text{kWh}$) geht innerhalb von 24 Stunden verloren?

> [!success]- Lösung anzeigen
> **a)** $\Delta T = 20 - (-5) = 25\text{ K}$.
> $\dot{Q} = \lambda \frac{A}{d} \Delta T = 0.70 \cdot \frac{20}{0.30} \cdot 25 \approx \underline{\underline{1167\text{ W} \approx 1.17\text{ kW}}}$.
> **b)** $Q = \dot{Q} \cdot t = 1.167\text{ kW} \cdot 24\text{ h} = \underline{\underline{28.0\text{ kWh}}}$.

> [!question] Aufgabe 3: Pressluftflasche & ideales Gasgesetz
> Eine Tauchflasche ($V = 12\text{ L}$) enthält Luft bei $p_1 = 200\text{ bar}$ und $\vartheta_1 = 20^\circ\text{C}$.
> a) Wie viele Mol Gas befinden sich in der Flasche?
> b) Welcher Druck herrscht in der Flasche, wenn sie in der Sonne auf $\vartheta_2 = 50^\circ\text{C}$ erwärmt wird?

> [!success]- Lösung anzeigen
> **a)** $p_1 = 200 \cdot 10^5\text{ Pa} = 2.0 \cdot 10^7\text{ Pa}$, $V = 0.012\text{ m}^3$, $T_1 = 293.15\text{ K}$.
> $$n = \frac{p_1 V}{R T_1} = \frac{2.0 \cdot 10^7 \cdot 0.012}{8.314 \cdot 293.15} \approx \underline{\underline{98.5\text{ mol}}}$$
> **b)** Isochore Erwärmung ($V = \text{konst.}$), $T_2 = 323.15\text{ K}$:
> $$p_2 = p_1 \frac{T_2}{T_1} = 200\text{ bar} \cdot \frac{323.15}{293.15} \approx \underline{\underline{220.5\text{ bar}}}$$

> [!question] Aufgabe 4: Isotherme Expansion
> $n = 2.0\text{ mol}$ eines idealen Gases expandieren isotherm bei $T = 300\text{ K}$ von $V_1 = 10\text{ L}$ auf $V_2 = 30\text{ L}$. Berechne $\Delta U$, die Volumenarbeit $W$ und die zugeführte Wärme $Q$.

> [!success]- Lösung anzeigen
> Da $T = \text{konst.}$, gilt für ein ideales Gas $\underline{\underline{\Delta U = 0\text{ J}}}$.
> Volumenarbeit:
> $$W = -n R T \ln\left(\frac{V_2}{V_1}\right) = -2.0 \cdot 8.314 \cdot 300 \cdot \ln(3) \approx \underline{\underline{-5.48\text{ kJ}}}$$
> (Das Gas leistet $5.48\text{ kJ}$ Arbeit nach aussen.)
> Aus dem 1. Hauptsatz ($\Delta U = Q + W = 0$):
> $$Q = -W = \underline{\underline{+5.48\text{ kJ}}}$$
> (Es muss exakt so viel Wärme zugeführt werden, wie das Gas an Arbeit leistet.)

> [!question] Aufgabe 5: Wirkungsgrad eines Dampfkraftwerks
> Ein Kernkraftwerk arbeitet mit einer Frischdampftemperatur von $\vartheta_H = 300^\circ\text{C}$ und gibt die Abwärme an einen Fluss bei $\vartheta_C = 20^\circ\text{C}$ ab.
> a) Berechne den maximal möglichen Carnot-Wirkungsgrad.
> b) Das Kraftwerk liefert $P_{\text{el}} = 1000\text{ MW}$ bei einem realen Wirkungsgrad von $\eta = 33\%$. Welche Wärmeleistung muss in den Fluss bzw. Kühlturm abgeführt werden?

> [!success]- Lösung anzeigen
> **a)** $T_H = 573.15\text{ K}$, $T_C = 293.15\text{ K}$.
> $\eta_{\text{Carnot}} = 1 - \frac{293.15}{573.15} = 1 - 0.5115 = \underline{\underline{48.9\%}}$.
> **b)** Zugeführte thermische Leistung: $\dot{Q}_{\text{zu}} = \frac{P_{\text{el}}}{\eta} = \frac{1000\text{ MW}}{0.33} \approx 3030\text{ MW}$.
> Abwärmeleistung: $\dot{Q}_{\text{ab}} = \dot{Q}_{\text{zu}} - P_{\text{el}} = 3030 - 1000 = \underline{\underline{2030\text{ MW}}}$.

---

## Active Recall (Selbsttest)

#flashcards

**Warum bleibt die Temperatur beim Kochen von Wasser konstant bei $100^\circ\text{C}$, obwohl der Herd ständig Energie zuführt?** :: Die zugeführte Wärmeenergie (Verdampfungswärme $L_V$) wird vollständig benötigt, um die Wasserstoffbrücken zwischen den Wassermolekülen aufzubrechen, nicht zur Erhöhung der mittleren kinetischen Energie.
**Wie hängen Längenausdehnungskoeffizient $\alpha$ und Volumenausdehnungskoeffizient $\gamma$ bei isotropen Festkörpern zusammen?** :: $\gamma \approx 3\alpha$.
**Warum verläuft eine Adiabate im $p$-$V$-Diagramm steiler als eine Isotherme?** :: Bei adiabatischer Expansion verrichtet das Gas Arbeit auf Kosten seiner inneren Energie ($Q=0 \implies \Delta U = W < 0$). Daher sinkt die Temperatur $T$, sodass der Druck $p$ stärker abfällt als bei konstanter Temperatur.
**Welches Gesetz beschreibt die abgestrahlte Leistung eines Körpers in Abhängigkeit von seiner absoluten Temperatur?** :: Das Stefan-Boltzmann-Gesetz: $P = \varepsilon \sigma A T^4$. Verdoppelt man die absolute Temperatur $T$, versechzehnfacht ($2^4$) sich die Strahlungsleistung.
**Warum ist die molare Wärmekapazität $C_p$ bei konstantem Druck grösser als $C_V$ bei konstantem Volumen?** :: Bei isobarer Erwärmung dehnt sich das Gas aus und leistet zusätzlich Volumenarbeit gegen den Aussendruck; diese Energie muss zusätzlich als Wärme zugeführt werden ($C_p = C_V + R$).
**Was besagt der 2. Hauptsatz der Thermodynamik für den Wirkungsgrad jeder Wärmekraftmaschine?** :: Kein realer Kreisprozess kann Wärme vollständig in Arbeit umwandeln ($\eta < 1$). Der maximale Wirkungsgrad ist durch den Carnot-Wirkungsgrad $\eta_C = 1 - T_C/T_H$ begrenzt.
**Warum kann eine Wärmepumpe aus $1\text{ kWh}$ Strom $3.5\text{ kWh}$ Heizwärme erzeugen, ohne den Energieerhaltungssatz zu verletzen?** :: Weil sie die fehlenden $2.5\text{ kWh}$ als Umweltwärme aus Luft, Boden oder Grundwasser aufnimmt und auf ein höheres Temperaturniveau «pumpt».

---

## Vernetzungen

- **Physik intern:** [[02_Arbeit_Energie_Impuls_und_Drehbewegung]] (Energieerhaltung, Druck), [[08_Atom_Kernphysik_und_Radioaktivitaet]] (Wärmekraftwerke / Kernkraftwerke).
- **Chemie:** [[04_Reaktionskinetik_Energetik_und_Gleichgewicht]] (Reaktionsenthalpie, Entropie, Gibbs-Energie).
- **Geografie & Geschichte:** [[02_Atmosphaere_Wetter_und_Klimazonen]] (adiabatische Abkühlung/Föhn, Strahlungshaushalt der Erde), [[03_Industrialisierung_und_Soziale_Frage]] (Dampfmaschine als historische Geburtsstunde der Thermodynamik).
- **Überblick:** [[00_MOC_Physik]] | [[04_Vernetzung_Interdisziplinaer]]
