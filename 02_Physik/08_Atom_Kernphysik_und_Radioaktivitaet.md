---
title: "08 Atom-, Kernphysik und Radioaktivität"
subject: "Physik"
chapter: 8
tags:
  - passerelle2027
  - physik
  - quantenphysik
  - atomphysik
  - kernphysik
  - radioaktivitaet
bm_gap: "hoch"
status: "offen"
estimated_hours: 5
---

# 08 Atom-, Kernphysik und Radioaktivität

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP11_Physik_Wellen_Optik_und_Kernphysik|EP11: Wellen, Optik & Kernphysik]]
> ![[EP11_Physik_Wellen_Optik_und_Kernphysik.mp3]]

> [!abstract] 🖼️ Visuelle Übersicht: Radioaktiver Zerfall & Halbwertszeit
> ![[Grafik_Physik_Optik_Doppelspalt_Zerfall.png]]

> **Navigation:** [[07_Geometrische_und_Wellenoptik|⬅️ Kapitel 07]] | [[00_MOC_Physik|📚 MOC Physik]] | [[02_Probetest_Naturwissenschaften_Bio_Chemie_Physik|🧪 Probetest NaWi]] | [[00_HOME_Passerelle_2027|🏠 Home]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Was du bereits beherrschst:** Grundaufbau des Atoms (Protonen, Neutronen, Elektronen) und grobes Wissen über Radioaktivität aus der Chemie/Allgemeinbildung.
> **Was neu oder tiefer ist (grosse TALS-Lücke!):** Die gesamte **Quanten- und Atomphysik** (**Photoelektrischer Effekt**, Einsteins Photonenhypothese $E=hf$, **Welle-Teilchen-Dualismus**, **Bohrsches Atommodell** & Linienspektren, **Röntgenstrahlung**) sowie die quantitative **Kernphysik** (**Massendefekt & Bindungsenergie** $E=mc^2$, vollständige Zerfallsgleichungen für $\alpha, \beta^-, \beta^+, \gamma$, **Zerfallsgesetz**, **C-14-Datierung**, Kernspaltung/Fusion und **Strahlendosis/Strahlenschutz**). Ein absoluter Prüfungsklassiker!

---

## Lernziele (SMK-Richtlinien)

- [ ] Den photoelektrischen Effekt experimentell und theoretisch (Einsteinsche Gleichung, Grenzfrequenz, Austrittsarbeit) erklären und berechnen.
- [ ] Den Welle-Teilchen-Dualismus von Licht und Materie (de-Broglie-Wellenlänge) erläutern.
- [ ] Das Bohrsche Atommodell anwenden, Energieniveaus und Spektrallinien (Emission/Absorption) des Wasserstoffatoms berechnen sowie die Entstehung von Brems- und charakteristischer Röntgenstrahlung erklären.
- [ ] Den Aufbau von Atomkernen (Nuklide, Isotope, Nukleonenzahl, Ordnungszahl) beschreiben sowie Massendefekt und Bindungsenergie mit $E = \Delta m \cdot c^2$ berechnen.
- [ ] Kernreaktions- und Zerfallsgleichungen ($\alpha, \beta^-, \beta^+, \gamma$) korrekt aufstellen und die Durchdringungs-/Ionisationsfähigkeit der Strahlungsarten vergleichen.
- [ ] Das radioaktive Zerfallsgesetz, Halbwertszeit, Aktivität und Altersbestimmungen (z. B. C-14-Methode) berechnen.
- [ ] Kernspaltung und Kernfusion energetisch (Bindungsenergie pro Nukleon) begründen sowie Energiedosis (Gy) und Äquivalentdosis (Sv) unterscheiden.

---

## 1. Quantenphysik: Photoeffekt, Photonen und Dualismus

### Der photoelektrische Effekt (Lichtelektrischer Effekt)
Bestrahlt man eine negativ geladene Metallplatte (z. B. Zink) mit Licht, werden Elektronen aus dem Metall herausgelöst – **aber nur, wenn die Frequenz $f$ des Lichts über einer materialabhängigen Grenzfrequenz $f_G$ liegt!** Selbst extrem intensives rotes Licht löst bei Zink *kein einziges* Elektron aus; schwaches UV-Licht hingegen sofort. Die klassische Wellentheorie konnte dies nicht erklären.

**Albert Einsteins Lösung (1905, Lichtquantenhypothese):** Licht besteht aus diskreten Energiepaketen (**Photonen**), deren Energie nur von der Frequenz $f$ abhängt:

> [!info] Photonenenergie und Einsteinsche Photoeffekt-Gleichung
> $$E_{\text{Photon}} = h \cdot f = \frac{h \cdot c}{\lambda}$$
> mit dem **Planckschen Wirkungsquantum** $h = 6.626 \cdot 10^{-34}\text{ J}\cdot\text{s} = 4.136 \cdot 10^{-15}\text{ eV}\cdot\text{s}$.
> Beim Photoeffekt überträgt *ein* Photon seine gesamte Energie auf *ein* Elektron. Ein Teil wird für die **Austrittsarbeit $W_A$** benötigt, der Rest wird maximale kinetische Energie des Elektrons (messbar über die **Gegenspannung $U_0$**):
> $$E_{\text{kin,max}} = h \cdot f - W_A = e \cdot U_0 \qquad \text{mit Grenzfrequenz } f_G = \frac{W_A}{h}$$

- **Intensität erhöhen** (bei $f > f_G$) $\implies$ *mehr* Photonen $\implies$ *mehr* Elektronen pro Sekunde (höherer Photostrom), aber $E_{\text{kin,max}}$ bleibt gleich!
- **Frequenz $f$ erhöhen** $\implies$ energiereichere Photonen $\implies$ *grössere* $E_{\text{kin,max}}$.

### Welle-Teilchen-Dualismus
Sowohl Licht als auch Materieteilchen (Elektronen, Neutronen) zeigen je nach Experiment Wellen- oder Teilcheneigenschaften:
- **Photonen:** Interferenz/Beugung (Welle) vs. Photoeffekt (Teilchen mit Impuls $p = \frac{h}{\lambda}$).
- **Materiewellen (Louis de Broglie, 1924):** Jedem Teilchen mit Impuls $p = m v$ ist die **de-Broglie-Wellenlänge** zugeordnet:
  $$\lambda = \frac{h}{p} = \frac{h}{m v}$$
  *(Nachgewiesen durch Elektronenbeugung an Kristallen; Grundlage des Elektronenmikroskops!)*

---

## 2. Atomphysik: Bohrsches Atommodell und Röntgenstrahlung

### Bohrsches Atommodell (Wasserstoffatom)
Niels Bohr (1913) erklärte die scharfen **Linienspektren** von Gasen durch zwei Postulate (vgl. [[01_Atombau_Orbitalmodell_und_PSE]]):
1. Elektronen bewegen sich strahlungsfrei nur auf bestimmten **diskreten Energieniveaus** (Schalen $n = 1, 2, 3, \dots$). Für Wasserstoff gilt:
   $$E_n = -\frac{13.6\text{ eV}}{n^2} \qquad (E_1 = -13.6\text{ eV} = \text{Grundzustand, Ionisationsenergie } = 13.6\text{ eV})$$
2. Wechselt ein Elektron von einem Niveau $E_m$ auf ein tieferes $E_n$ ($m > n$), wird ein Photon mit exakt der Energiedifferenz **emittiert** (umgekehrt **absorbiert** beim Sprung nach oben):
   $$E_{\text{Photon}} = h \cdot f = \frac{h c}{\lambda} = |E_m - E_n|$$
   - Übergänge auf $n = 1$: **Lyman-Serie** (UV).
   - Übergänge auf $n = 2$: **Balmer-Serie** (sichtbares Licht!).
   - Übergänge auf $n = 3$: **Paschen-Serie** (Infrarot).

### Röntgenstrahlung
In einer Röntgenröhre werden Elektronen durch eine Hochspannung $U_B$ (typ. $20 - 150\text{ kV}$) beschleunigt und treffen auf eine Metallanode. Dabei entstehen zwei Anteile:
1. **Bremsstrahlung (kontinuierliches Spektrum):** Elektronen werden im elektrischen Feld der Atomkerne abgebremst. Wird die gesamte kinetische Energie $e U_B$ in *ein* Photon umgewandelt, entsteht die **maximale Frequenz / minimale Grenzwellenlänge** (Duane-Hunt-Gesetz):
   $$e \cdot U_B = h \cdot f_{\max} = \frac{h \cdot c}{\lambda_{\min}} \implies \lambda_{\min} = \frac{h \cdot c}{e \cdot U_B}$$
2. **Charakteristische Röntgenstrahlung (scharfe Linien):** Schnelle Elektronen schlagen innere Schalenelektronen (z. B. K-Schale) aus den Anodenatomen; nachrückende Elektronen aus höheren Schalen senden elementspezifische Röntgenphotonen aus ($K_\alpha, K_\beta$).

---

## 3. Kernphysik: Aufbau, Bindungsenergie, Spaltung und Fusion

Ein Atomkern (Nuklid) ${}^A_Z \text{X}$ besteht aus **Nukleonen**: $Z$ **Protonen** (Ordnungszahl/Kernladungszahl) und $N = A - Z$ **Neutronen** ($A$ = Massenzahl/Nukleonenzahl).
- **Isotope:** Kerne mit gleicher Protonenzahl $Z$ (gleiches chemisches Element), aber verschiedener Neutronenzahl $N$ (z. B. $^{12}_6\text{C}$, $^{14}_6\text{C}$).
- **Starke Kernkraft:** Extrem starke, aber extrem kurzreichweitige ($\sim 10^{-15}\text{ m}$) Anziehungskraft zwischen allen Nukleonen, die die elektrostatische Abstossung der Protonen überwindet.

### Massendefekt und Bindungsenergie
Jeder gebundene Atomkern hat eine **kleinere Masse** $m_{\text{Kern}}$ als die Summe seiner einzelnen freien Protonen und Neutronen! Diese fehlende Masse heisst **Massendefekt** $\Delta m$:

> [!info] Massendefekt & Einsteinsche Masse-Energie-Äquivalenz
> $$\Delta m = \left(Z \cdot m_p + (A - Z) \cdot m_n\right) - m_{\text{Kern}}$$
> $$E_{\text{Bindung}} = \Delta m \cdot c^2$$
> *Praktische Umrechnung mit atomarer Masseneinheit* ($1\text{ u} = 1.66054 \cdot 10^{-27}\text{ kg}$):
> $$1\text{ u} \cdot c^2 \approx \mathbf{931.5\text{ MeV}}$$

### Kernspaltung und Kernfusion
Trägt man die **Bindungsenergie pro Nukleon** ($E_B / A$) gegen die Massenzahl $A$ auf, steigt die Kurve steil an, erreicht ein Maximum bei **Eisen ($^{56}\text{Fe}$, ca. $8.8\text{ MeV/Nukleon}$)** und fällt zu schweren Kernen (Uran, ca. $7.6\text{ MeV/Nukleon}$) langsam ab. Energie wird immer frei, wenn man sich in Richtung des Maximums (stärkere Bindung = grösserer Massendefekt pro Nukleon bzw. kleinere Masse pro Nukleon) bewegt:
- **Kernfusion:** Verschmelzung *leichter* Kerne (z. B. Deuterium + Tritium $\to$ $^4\text{He} + n + 17.6\text{ MeV}$; Energiequelle der Sonne!). Erfordert extrem hohe Temperaturen ($> 10^8\text{ K}$) zur Überwindung der Coulomb-Abstossung.
- **Kernspaltung:** Spaltung *schwerer* Kerne (z. B. $^{235}\text{U} + n \to \text{Spaltprodukte} + 2\text{–}3\,n + \text{ca. } 200\text{ MeV}$). Die freigesetzten Neutronen können nach Abbremsung (Moderator, z. B. Wasser) eine **Kettenreaktion** auslösen (kontrolliert im Kernkraftwerk mittels Steuerstäben).

---

## 4. Radioaktivität, Zerfallsgesetz und Strahlenschutz

Instabile Kerne wandeln sich spontan und zufällig unter Aussendung ionisierender Strahlung um. Bei jeder Kernreaktion gelten **Erhaltung der Nukleonenzahl $A$** (oben) und **Erhaltung der Ladungszahl $Z$** (unten)!

| Zerfallsart | Ausgesandtes Teilchen | Kernumwandlung | Reichweite / Abschirmung | Ionisationsvermögen |
| :--- | :--- | :--- | :--- | :--- |
| **$\alpha$-Zerfall** | Heliumkern ${}^4_2\text{He}^{2+}$ | ${}^A_Z\text{X} \to {}^{A-4}_{Z-2}\text{Y} + {}^4_2\text{He}$ | wenige cm Luft / Blatt Papier | **Sehr hoch** (gefährlich bei Inkorporation!) |
| **$\beta^-$-Zerfall** | Elektron ${}^0_{-1}e^-$ (+ $\bar{\nu}_e$) | $n \to p + e^- + \bar{\nu}_e$; ${}^A_Z\text{X} \to {}^A_{Z+1}\text{Y} + e^-$ | einige m Luft / mm Aluminium | Mittel |
| **$\beta^+$-Zerfall** | Positron ${}^0_{+1}e^+$ (+ $\nu_e$) | $p \to n + e^+ + \nu_e$; ${}^A_Z\text{X} \to {}^A_{Z-1}\text{Y} + e^+$ | kurz (Annihilation mit $e^-$ zu $2\gamma$) | Mittel |
| **$\gamma$-Zerfall** | Energiereiches Photon ($\gamma$) | ${}^A_Z\text{X}^* \to {}^A_Z\text{X} + \gamma$ ($A, Z$ unverändert!) | sehr gross / dickes Blei oder Beton | Gering (aber tief eindringend) |

```mermaid
flowchart LR
    U["Instabiler Mutterkern N(0) = N_0"] -->|"Exponentieller Zerfall N(t) = N_0 · e^(-λt)"| T1["Nach 1 · T_1/2: 50% übrig (N_0 / 2)"]
    T1 -->|"Nach 2 · T_1/2"| T2["25% übrig (N_0 / 4)"]
    T2 -->|"Nach 3 · T_1/2"| T3["12.5% übrig (N_0 / 8)"]
    T3 -->|"Nach n · T_1/2"| TN["(1/2)^n · N_0 übrig"]
```

> [!info] Radioaktives Zerfallsgesetz und Aktivität
> $$N(t) = N_0 \cdot e^{-\lambda t} = N_0 \cdot \left(\frac{1}{2}\right)^{t / T_{1/2}}$$
> - **Zerfallskonstante $\lambda$** [$\text{s}^{-1}$] und **Halbwertszeit $T_{1/2}$** [$\text{s}$]:
>   $$\lambda = \frac{\ln 2}{T_{1/2}} \approx \frac{0.6931}{T_{1/2}}$$
> - **Aktivität $A(t)$** [Becquerel, $1\text{ Bq} = 1\text{ Zerfall/s}$]:
>   $$A(t) = \left|\frac{\mathrm{d}N}{\mathrm{d}t}\right| = \lambda \cdot N(t) = A_0 \cdot e^{-\lambda t}$$

**Radiokarbonmethode (C-14-Datierung):** Lebende Organismen nehmen über die Atmosphäre konstant radioaktives $^{14}\text{C}$ ($T_{1/2} = 5730\text{ Jahre}$, $\beta^-$-Strahler) auf. Nach dem Tod zerfällt es ohne Nachschub $\implies$ aus dem verbleibenden $^{14}\text{C}/^{12}\text{C}$-Verhältnis lässt sich das Alter organischer Funde (bis ca. $50\,000\text{ Jahre}$) bestimmen!

### Dosimetrie und Strahlenschutz
- **Energiedosis $D$** [Gray, $1\text{ Gy} = 1\text{ J/kg}$]: Absorbierte Strahlungsenergie pro Kilogramm Gewebe: $D = \frac{\Delta E}{m}$.
- **Äquivalentdosis $H$** [Sievert, $1\text{ Sv} = 1\text{ J/kg}$]: Berücksichtigt die biologische Schadwirkung über den **Strahlungswichtungsfaktor $w_R$** ($\beta, \gamma$, Röntgen: $w_R = 1$; $\alpha$-Strahlung: $w_R = 20$!):
  $$H = w_R \cdot D$$
  *(Natürliche mittlere Strahlenbelastung in der Schweiz: ca. $4 - 5\text{ mSv/Jahr}$, davon grosser Teil durch Radon!)*
- **Grundregeln des Strahlenschutzes:** Abstand vergrössern ($I \propto 1/r^2$), Aufenthaltsdauer minimieren, geeignete Abschirmung nutzen, Inkorporation vermeiden.

> [!warning] Häufige Prüfungsfehler in der Atom- und Kernphysik
> 1. **Einheiten $\text{eV}$ und $\text{J}$ vermischen:** Wenn du $h = 6.626 \cdot 10^{-34}\text{ J}\cdot\text{s}$ verwendest, muss $W_A$ ebenfalls in **Joule** stehen (nicht in $\text{eV}$)! Umrechnung: $1\text{ eV} = 1.602 \cdot 10^{-19}\text{ J}$.
> 2. **Wellenlänge $\lambda$ vs. Zerfallskonstante $\lambda$:** Beide nutzen traditionell den Buchstaben $\lambda$ – achte auf den Kontext!
> 3. **Neutronen- und Protonenzahl beim $\beta^-$-Zerfall:** Beim $\beta^-$-Zerfall wandelt sich ein Neutron im Kern in ein Proton um: Die Massenzahl $A$ bleibt **gleich**, die Ordnungszahl $Z$ **steigt um 1**!

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Photoelektrischer Effekt an Cäsium
> Eine Cäsium-Kathode (Austrittsarbeit $W_A = 2.14\text{ eV}$) wird mit blauem Licht der Wellenlänge $\lambda = 420\text{ nm}$ bestrahlt.
> a) Berechne die Photonenenergie in $\text{eV}$ und prüfe, ob Elektronen ausgelöst werden.
> b) Berechne die maximale Geschwindigkeit $v_{\max}$ der ausgelösten Photoelektronen sowie die nötige Gegenspannung $U_0$.
>
> **Lösung:**
> **a)** Photonenenergie:
> $$E_{\text{Ph}} = \frac{h c}{\lambda} = \frac{6.626 \cdot 10^{-34} \cdot 2.998 \cdot 10^8}{420 \cdot 10^{-9}} = 4.729 \cdot 10^{-19}\text{ J}$$
> In $\text{eV}$: $E_{\text{Ph}} = \frac{4.729 \cdot 10^{-19}}{1.602 \cdot 10^{-19}} \approx \underline{\underline{2.95\text{ eV}}}$.
> Da $2.95\text{ eV} > 2.14\text{ eV}$, werden Elektronen ausgelöst!
>
> **b)** Maximale kinetische Energie:
> $$E_{\text{kin,max}} = E_{\text{Ph}} - W_A = 2.95 - 2.14 = 0.81\text{ eV} = 1.30 \cdot 10^{-19}\text{ J}$$
> Gegenspannung: $U_0 = \frac{E_{\text{kin,max}}}{e} = \underline{\underline{0.81\text{ V}}}$.
> Maximale Geschwindigkeit:
> $$v_{\max} = \sqrt{\frac{2 E_{\text{kin,max}}}{m_e}} = \sqrt{\frac{2 \cdot 1.30 \cdot 10^{-19}}{9.109 \cdot 10^{-31}}} \approx \underline{\underline{5.34 \cdot 10^5\text{ m/s}}}$$

> [!example] Musterbeispiel 2: C-14-Altersbestimmung (Ötzi)
> In einer Holzprobe eines prähistorischen Fundes misst man noch $52.5\%$ der ursprünglichen $^{14}\text{C}$-Aktivität ($T_{1/2} = 5730\text{ Jahre}$). Wie alt ist die Probe?
>
> **Lösung:**
> Aus $\frac{A(t)}{A_0} = \left(\frac{1}{2}\right)^{t/T_{1/2}}$ folgt durch Logarithmieren:
> $$\ln(0.525) = \frac{t}{5730} \cdot \ln(0.5) \implies t = 5730 \cdot \frac{\ln(0.525)}{\ln(0.5)} = 5730 \cdot \frac{-0.6444}{-0.6931} \approx \underline{\underline{5327\text{ Jahre}}}$$

---

## Übungsaufgaben

> [!question] Aufgabe 1: Wasserstoff-Spektrallinie ($H_\alpha$)
> Berechne die Wellenlänge $\lambda$ des Photons, das beim Übergang eines Elektrons im Wasserstoffatom von $n = 3$ auf $n = 2$ emittiert wird ($E_n = -13.6\text{ eV}/n^2$). Welche Farbe hat diese Linie?

> [!success]- Lösung anzeigen
> $E_3 = -\frac{13.6}{9} = -1.511\text{ eV}$, $E_2 = -\frac{13.6}{4} = -3.400\text{ eV}$.
> $\Delta E = E_3 - E_2 = 1.889\text{ eV} = 1.889 \cdot 1.602 \cdot 10^{-19} = 3.026 \cdot 10^{-19}\text{ J}$.
> $$\lambda = \frac{h c}{\Delta E} = \frac{6.626 \cdot 10^{-34} \cdot 2.998 \cdot 10^8}{3.026 \cdot 10^{-19}} \approx \underline{\underline{656\text{ nm}}} \quad (\text{rotes Licht, berühmte } H_\alpha\text{-Linie!})$$

> [!question] Aufgabe 2: Grenzwellenlänge einer Röntgenröhre
> Eine medizinische Röntgenröhre wird mit $U_B = 60\text{ kV}$ betrieben. Berechne die kürzeste auftretende Wellenlänge $\lambda_{\min}$ der Röntgenbremsstrahlung.

> [!success]- Lösung anzeigen
> $$\lambda_{\min} = \frac{h c}{e U_B} = \frac{6.626 \cdot 10^{-34} \cdot 2.998 \cdot 10^8}{1.602 \cdot 10^{-19} \cdot 60\,000} \approx \underline{\underline{2.07 \cdot 10^{-11}\text{ m} = 20.7\text{ pm}}}$$

> [!question] Aufgabe 3: Zerfallsgleichungen ergänzen
> Vervollständige die folgenden Kernumwandlungen:
> a) $\alpha$-Zerfall von Radium: ${}^{226}_{88}\text{Ra} \to \dots + {}^4_2\text{He}$
> b) $\beta^-$-Zerfall von Cäsium: ${}^{137}_{55}\text{Cs} \to \dots + {}^0_{-1}e^- + \bar{\nu}_e$
> c) $\beta^+$-Zerfall von Fluor (PET-Diagnostik): ${}^{18}_{9}\text{F} \to \dots + {}^0_{+1}e^+ + \nu_e$

> [!success]- Lösung anzeigen
> a) ${}^{226}_{88}\text{Ra} \to \underline{\underline{{}^{222}_{86}\text{Rn}}} + {}^4_2\text{He}$ (Radon)
> b) ${}^{137}_{55}\text{Cs} \to \underline{\underline{{}^{137}_{56}\text{Ba}}} + {}^0_{-1}e^- + \bar{\nu}_e$ (Barium)
> c) ${}^{18}_{9}\text{F} \to \underline{\underline{{}^{18}_{8}\text{O}}} + {}^0_{+1}e^+ + \nu_e$ (Sauerstoff)

> [!question] Aufgabe 4: Massendefekt & Kernfusion
> Bei der Fusion von Deuterium ($m_D = 2.01355\text{ u}$) und Tritium ($m_T = 3.01550\text{ u}$) entsteht ein Heliumkern ($m_{\text{He}} = 4.00151\text{ u}$) und ein Neutron ($m_n = 1.00866\text{ u}$). Berechne die freiwerdende Energie pro Fusion in $\text{MeV}$.

> [!success]- Lösung anzeigen
> Massendefekt der Reaktion:
> $\Delta m = (m_D + m_T) - (m_{\text{He}} + m_n) = (2.01355 + 3.01550) - (4.00151 + 1.00866) = 5.02905 - 5.01017 = 0.01888\text{ u}$.
> Energie: $E = 0.01888 \cdot 931.5\text{ MeV} \approx \underline{\underline{17.6\text{ MeV}}}$.

> [!question] Aufgabe 5: Aktivität und Strahlendosis
> Ein $70\text{ kg}$ schwerer Mensch absorbiert durch ein Versehen $0.035\text{ J}$ an $\gamma$-Strahlung ($w_R = 1$).
> a) Berechne Energiedosis $D$ und Äquivalentdosis $H$.
> b) Wie hoch wäre die Äquivalentdosis $H$, wenn dieselbe Energie durch inkorporierte $\alpha$-Strahlung ($w_R = 20$) abgegeben worden wäre?

> [!success]- Lösung anzeigen
> **a)** $D = \frac{0.035\text{ J}}{70\text{ kg}} = 5.0 \cdot 10^{-4}\text{ Gy} = \underline{\underline{0.50\text{ mGy}}}$; $H = 1 \cdot 0.50\text{ mGy} = \underline{\underline{0.50\text{ mSv}}}$.
> **b)** $H = 20 \cdot 0.50\text{ mGy} = \underline{\underline{10.0\text{ mSv}}}$ (20-fach stärkere biologische Schädigung!).

---

## Active Recall (Selbsttest)

#flashcards

**Warum widerlegt der photoelektrische Effekt die klassische Wellentheorie des Lichts?** :: Klassisch müsste intensives rotes Licht irgendwann genug Energie akkumulieren, um Elektronen zu lösen. Experimentell bestimmt jedoch allein die *Frequenz* ($f > f_G$), ob Elektronen gelöst werden, und die Auslösung erfolgt verzögerungsfrei – was nur durch Photonen ($E = hf$) erklärbar ist.
**Wie berechnet sich die de-Broglie-Wellenlänge eines Teilchens?** :: $\lambda = \frac{h}{p} = \frac{h}{mv}$.
**Wie entstehen das kontinuierliche Spektrum und die scharfen Linien einer Röntgenröhre?** :: Kontinuum = Bremsstrahlung (Abbremsung von Elektronen an Atomkernen); scharfe Linien = charakteristische Strahlung (Elektronenübergänge zwischen inneren Schalen der Anodenatome).
**Was ist der Massendefekt eines Atomkerns?** :: Die Differenz zwischen der Summe der Massen der freien Nukleonen und der tatsächlichen (kleineren) Masse des gebundenen Kerns. Sie entspricht über $E = \Delta m c^2$ der Bindungsenergie.
**Warum setzen sowohl Kernspaltung schwerer Kerne als auch Kernfusion leichter Kerne Energie frei?** :: Weil die Bindungsenergie pro Nukleon bei mittelgrossen Kernen (um Eisen $^{56}\text{Fe}$) maximal ist. Beide Prozesse bewegen sich in Richtung höherer Bindungsenergie pro Nukleon.
**Wie hängen Zerfallskonstante $\lambda$ und Halbwertszeit $T_{1/2}$ zusammen?** :: $\lambda = \frac{\ln 2}{T_{1/2}}$.
**Warum ist $\alpha$-Strahlung ausserhalb des Körpers leicht abschirmbar, im Körperinneren (Inkorporation) aber extrem gefährlich?** :: Weil $\alpha$-Teilchen sehr schwer und doppelt geladen sind, geben sie ihre gesamte Energie auf kürzester Distanz ab (sehr hohes Ionisationsvermögen, $w_R = 20$). Aussen stoppt sie die oberste Hautschicht; innen zerstören sie direkt lebendes Zellgewebe/DNA.

---

## Vernetzungen

- **Physik intern:** [[04_Elektrostatik_und_Elektrischer_Strom]] (Energieeinheit $\text{eV}$, Beschleunigungsspannung), [[07_Geometrische_und_Wellenoptik]] (elektromagnetisches Spektrum, Welle-Teilchen-Dualismus).
- **Chemie:** [[01_Atombau_Orbitalmodell_und_PSE]] (Bohrsches Modell, Orbitalmodell, Isotope, Linienspektren).
- **Mathematik:** [[08_Folgen_Reihen_und_Wachstum]] (exponentielles Zerfallsgesetz, Halbwertszeit).
- **Geografie:** [[06_Wirtschaftsgeografie_Globalisierung_und_Ressourcen]] (Kernenergie, Endlagerung).
- **Prüfungstraining:** [[02_Probetest_Naturwissenschaften_Bio_Chemie_Physik]] | [[00_MOC_Physik]] | [[04_Vernetzung_Interdisziplinaer]]
