---
title: "Atombau, Orbitalmodell und Periodensystem (PSE)"
subject: "Chemie"
chapter: 1
tags:
  - passerelle2027
  - chemie
  - atombau
  - orbitalmodell
  - pse
bm_gap: "mittel"
status: "offen"
estimated_hours: 10
---

[[00_MOC_Chemie|⬅️ MOC Chemie]] | [[00_HOME_Passerelle_2027|🏠 Home]] | [[02_Chemische_Bindungen_und_Molekuelgeometrie|Kapitel 2: Chemische Bindungen ➡️]]

# 1. Atombau, Orbitalmodell und Periodensystem (PSE)

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP12_Chemie_Atombau_Bindungen_und_Gleichgewicht|EP12: Atombau, VSEPR & Gleichgewicht]]
> ![[EP12_Chemie_Atombau_Bindungen_und_Gleichgewicht.mp3]]

> [!abstract] 🖼️ Bohrsches Atommodell (Energieniveaus) & Aktivierungsenergie
> ![[Grafik_Chemie_Katalysator_Bohr.png]]

> [!tip] GIBB Technische BM (TALS) Kontext
> Aus dem Physik- und Werkstoffkundeunterricht kennst du bereits den grundlegenden Aufbau von Atomen (Protonen, Neutronen, Elektronen), Isotope sowie das Bohrsche Schalenmodell. **Neu bzw. deutlich vertieft für die Passerelle** sind das **quantenmechanische Orbitalmodell** (die vier Quantenzahlen $n, l, m_l, m_s$, Formen von s-, p- und d-Orbitalen), das systematische Aufstellen von **Elektronenkonfigurationen** (inklusive Ionen und Übergangsmetallen) sowie die physikalische Begründung der **periodischen Trends** im PSE (Atomradius, Ionisierungsenergie, Elektronegativität) über die effektive Kernladung.

## Lernziele (SMK-Richtlinien)
- [ ] Reinstoffe (Elemente, Verbindungen) und Gemische (homogen, heterogen) unterscheiden sowie geeignete physikalische Trennverfahren begründet zuordnen.
- [ ] Die historische Entwicklung der Atommodelle (Dalton, Rutherford, Bohr, Orbitalmodell) erklären und deren Grenzen benennen.
- [ ] Aus der Nuklidschreibweise ($^A_Z\text{X}$) die Anzahl Protonen, Neutronen und Elektronen (auch bei Ionen) bestimmen und die relative Atommasse aus Isotopenhäufigkeiten berechnen.
- [ ] Die vier Quantenzahlen ($n, l, m_l, m_s$) definieren, Orbitale (s, p, d) räumlich beschreiben und Elektronenkonfigurationen nach Aufbauprinzip, Pauli-Prinzip und Hundscher Regel aufstellen.
- [ ] Den Aufbau des PSE (Perioden, Haupt- und Nebengruppen, Blöcke) aus der Elektronenkonfiguration herleiten.
- [ ] Periodische Trends (Atom-/Ionenradius, 1. und höhere Ionisierungsenergien, Elektronegativität nach Pauling) mithilfe von Kernladungszahl, Schalenzahl und Abschirmung erklären.

---

## 1.1 Stoffklassen und physikalische Trennverfahren

Die Chemie untersucht Aufbau, Eigenschaften und Umwandlungen von Stoffen. Jeder Stoff lässt sich eindeutig in ein hierarchisches System einordnen.

```mermaid
flowchart TD
    S["Stoffe"] --> R["Reinstoffe (feste Zusammensetzung, konstante Kennwerte)"]
    S --> G["Gemische (variable Zusammensetzung)"]
    R --> E["Elemente (eine Atomsorte, z.B. Fe, O2)"]
    R --> V["Verbindungen (mehrere Atomsorten chemisch gebunden, z.B. H2O, NaCl)"]
    G --> Ho["Homogene Gemische (1 Phase, z.B. Luft, Salzwasser, Messing)"]
    G --> He["Heterogene Gemische (mehrere Phasen, z.B. Granit, Milch, Nebel)"]
```

- **Reinstoffe** besitzen scharfe, konstante physikalische Kennwerte (Schmelzpunkt, Siedepunkt, Dichte). Verbindungen lassen sich nur durch **chemische Reaktionen** (Analyse) in Elemente zerlegen.
- **Gemische** lassen sich durch **physikalische Trennverfahren** aufgrund unterschiedlicher Stoffeigenschaften trennen:

| Trennverfahren | Genutzte physikalische Eigenschaft | Typisches Beispiel |
| :--- | :--- | :--- |
| **Filtration** | Teilchengrösse (Feststoff in Flüssigkeit/Gas) | Sand aus Wasser abtrennen |
| **Sedimentation / Zentrifugation** | Dichteunterschied | Blutzellen von Blutplasma trennen |
| **Destillation / Rektifikation** | Unterschiedliche Siedetemperaturen | Ethanol ($78\,^\circ\text{C}$) aus Wasser ($100\,^\circ\text{C}$) |
| **Extraktion** | Unterschiedliche Löslichkeit in zwei Lösungsmitteln | Koffein aus Kaffeebohnen lösen |
| **Chromatografie** | Unterschiedliche Adsorption (stationäre Phase) & Löslichkeit (mobile Phase) | Blattfarbstoffe trennen |
| **Kristallisation / Eindampfen** | Flüchtigkeit / temperaturabhängige Löslichkeit | Kochsalz aus Meerwasser gewinnen |

---

## 1.2 Entwicklung der Atommodelle und Elementarteilchen

### Historische Atommodelle
1. **Dalton-Modell (1808) – Kugelmodell:** Materie besteht aus kleinsten, unteilbaren, massiven Kugeln. Atome desselben Elements sind identisch. Chemische Reaktionen sind Umgruppierungen von Atomen (erklärt Massenerhaltung, aber nicht elektrische Phänomene).
2. **Rutherford-Modell (1911) – Kern-Hülle-Modell:** Im **Streuversuch** beschoss Rutherford eine dünne Goldfolie mit positiv geladenen $\alpha$-Teilchen. Fast alle flogen ungehindert durch, aber wenige wurden stark abgelenkt oder reflektiert.
   - *Folgerung:* Das Atom besteht fast nur aus leerem Raum. Fast die gesamte Masse und die gesamte positive Ladung konzentrieren sich in einem winzigen **Atomkern** ($d_\text{Kern} \approx 10^{-15}\,\text{m}$, $d_\text{Atom} \approx 10^{-10}\,\text{m}$). Die Elektronen bilden die riesige Hülle.
   - *Grenze:* Nach klassischer Elektrodynamik müssten kreisende Elektronen Energie abstrahlen und in den Kern stürzen.
3. **Bohr-Modell (1913) – Schalenmodell:** Elektronen bewegen sich strahlungsfrei auf diskreten, gequantelten Kreisbahnen (Schalen: K, L, M, N... bzw. Hauptquantenzahl $n = 1, 2, 3, 4\dots$).
   - Energieaufnahme (Absorption) hebt ein Elektron auf eine höhere Schale; beim Zurückfallen wird ein Photon mit exakter Energiedifferenz $\Delta E = h \cdot f$ emittiert (erklärt Linienspektren, insbesondere von Wasserstoff).
   - Maximale Elektronenzahl pro Schale: $N_{\max} = 2n^2$ (K: 2, L: 8, M: 18, N: 32).
   - *Grenze:* Versagt bei Mehrelektronenatomen und kann räumliche Molekülgeometrien nicht erklären.
4. **Quantenmechanisches Orbitalmodell (ab 1926, Schrödinger, Heisenberg):** Elektronen haben Wellen-Teilchen-Dualismus. Gemäss der **Heisenbergschen Unschärferelation** sind Ort und Impuls eines Elektrons nicht gleichzeitig exakt bestimmbar. Man beschreibt Elektronen durch **Aufenthaltswahrscheinlichkeiten** (Orbitale).

### Elementarteilchen, Nuklide und Isotope

| Teilchen | Symbol | Relative Ladung | Masse in $\text{u}$ | Masse in $\text{kg}$ | Ort |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Proton** | $p^+$ | $+1$ | $1{,}0073$ | $1{,}673 \cdot 10^{-27}$ | Atomkern |
| **Neutron** | $n^0$ | $0$ | $1{,}0087$ | $1{,}675 \cdot 10^{-27}$ | Atomkern |
| **Elektron** | $e^-$ | $-1$ | $0{,}00055 \approx \frac{1}{1836}$ | $9{,}109 \cdot 10^{-31}$ | Atomhülle |

> [!info] Definition: Nuklidschreibweise und Isotope
> Ein Atomkern (Nuklid) wird geschrieben als:
> $$^A_Z\text{X}^{q}$$
> - $Z$ = **Ordnungszahl (Kernladungszahl)** = Anzahl Protonen. Sie legt das chemische Element eindeutig fest!
> - $A$ = **Massenzahl (Nukleonenzahl)** = Anzahl Protonen + Anzahl Neutronen ($A = Z + N \implies N = A - Z$).
> - $q$ = **Ionenladung** (bei neutralen Atomen $q = 0$, also Anzahl $e^- = Z$; bei Kationen $q+$ gilt $e^- = Z - q$; bei Anionen $q-$ gilt $e^- = Z + |q|$).
> - **Isotope** sind Atome desselben Elements (gleiches $Z$), die sich in der Neutronenzahl $N$ und damit in der Massenzahl $A$ unterscheiden (z. B. $^{12}_6\text{C}$, $^{13}_6\text{C}$, $^{14}_6\text{C}$). Sie verhalten sich chemisch praktisch identisch, unterscheiden sich aber in Masse und Radioaktivität.

Die **atomare Masseneinheit** $1\,\text{u}$ (Unit / Dalton) ist definiert als $\frac{1}{12}$ der Masse eines $^{12}\text{C}$-Atoms: $1\,\text{u} = 1{,}6605 \cdot 10^{-27}\,\text{kg}$.
Die im PSE angegebene **relative Atommasse** $A_r$ ist das gewichtete Mittel der Massen aller natürlich vorkommenden Isotope:
$$A_r(\text{X}) = \sum_{i} w_i \cdot m_i$$
wobei $w_i$ der prozentuale Anteil (als Dezimalzahl, $\sum w_i = 1$) und $m_i$ die Isotopenmasse (in $\text{u}$) ist.

---

## 1.3 Quantenzahlen, Orbitalmodell und Elektronenkonfiguration

> [!info] Definition: Orbital
> Ein **Atomorbital** ist eine mathematische Wellenfunktion $\psi$, deren Betragsquadrat $|\psi|^2$ den dreidimensionalen Raum beschreibt, in dem sich ein Elektron mit einer bestimmten Wahrscheinlichkeit (meist **90 %**) aufhält. Jedes Orbital kann **maximal 2 Elektronen** mit entgegengesetztem Spin aufnehmen.

Der Zustand jedes Elektrons in der Atomhülle wird durch **vier Quantenzahlen** eindeutig beschrieben:

| Quantenzahl | Symbol | Erlaubte Werte | Bedeutung |
| :--- | :---: | :--- | :--- |
| **Hauptquantenzahl** | $n$ | $1, 2, 3, 4, \dots$ | Energieniveau (Schale) und Grösse des Orbitals |
| **Nebenquantenzahl** | $l$ | $0, 1, \dots, n-1$ | Orbitalform (Unterschale): $l=0 \to s$, $l=1 \to p$, $l=2 \to d$, $l=3 \to f$ |
| **Magnetquantenzahl** | $m_l$ | $-l, \dots, 0, \dots, +l$ | Räumliche Orientierung (Anzahl Orbitale pro Unterschale $= 2l+1$) |
| **Spinquantenzahl** | $m_s$ | $+\frac{1}{2}$ oder $-\frac{1}{2}$ | Eigendrehimpuls des Elektrons ($\uparrow$ oder $\downarrow$) |

### Formen und Kapazitäten der Unterschalen
- **s-Orbitale ($l=0$):** kugelsymmetrisch; pro Schale **1 Orbital** ($m_l = 0$) $\implies$ max. **2 Elektronen**.
- **p-Orbitale ($l=1$, ab $n=2$):** hantelförmig entlang der $x$-, $y$- und $z$-Achse ($p_x, p_y, p_z$); pro Schale **3 Orbitale** ($m_l = -1, 0, +1$) $\implies$ max. **6 Elektronen**.
- **d-Orbitale ($l=2$, ab $n=3$):** überwiegend rosetten-/kleeblattförmig; pro Schale **5 Orbitale** ($m_l = -2, -1, 0, +1, +2$) $\implies$ max. **10 Elektronen**.
- **f-Orbitale ($l=3$, ab $n=4$):** komplexe Raumformen; pro Schale **7 Orbitale** $\implies$ max. **14 Elektronen**.

### Die drei Besetzungsregeln für die Elektronenkonfiguration
1. **Aufbauprinzip (Energieminimum):** Die Orbitale werden in Reihenfolge steigender Energie besetzt. Wegen der Abschirmung durch innere Elektronen liegt das $4s$-Orbital energetisch **tiefer** als das $3d$-Orbital! Die Besetzungsreihenfolge folgt der $(n+l)$-Regel (Madelung-Regel):
   $$1s < 2s < 2p < 3s < 3p < 4s < 3d < 4p < 5s < 4d < 5p < 6s < 4f < 5d < 6p$$
2. **Pauli-Prinzip (Ausschliessungsprinzip):** Zwei Elektronen desselben Atoms dürfen niemals in allen vier Quantenzahlen übereinstimmen. Folglich können in einem einzelnen Orbital höchstens **2 Elektronen** sein, und sie müssen **antiparallelen Spin** ($\uparrow\downarrow$) besitzen.
3. **Hundsche Regel:** Energiegleiche (entartete) Orbitale einer Unterschale (z. B. $2p_x, 2p_y, 2p_z$) werden zuerst **einfach mit parallelem Spin** ($\uparrow \; \uparrow \; \uparrow$) besetzt, bevor ein Orbital doppelt besetzt wird (minimiert die elektrostatische Abstossung).

**Edelgaskonfiguration (Kurzschreibweise):** Innere, vollständig gefüllte Schalen werden durch das Symbol des vorhergehenden Edelgases in eckigen Klammern abgekürzt:
- Phosphor ($Z=15$): $1s^2\,2s^2\,2p^6\,3s^2\,3p^3 = [\text{Ne}]\,3s^2\,3p^3$ (5 Valenzelektronen).
- Eisen ($Z=26$): $1s^2\,2s^2\,2p^6\,3s^2\,3p^6\,4s^2\,3d^6 = [\text{Ar}]\,3d^6\,4s^2$.

> [!warning] Häufige Prüfungsfehler
> 1. **Kationen von Übergangsmetallen:** Beim Ionisieren (Elektronenabgabe) werden bei Nebengruppenelementen zuerst die **$4s$-Elektronen** entfernt, NICHT die $3d$-Elektronen! Beispiel: $\text{Fe}$ ist $[\text{Ar}]\,3d^6\,4s^2$, daher ist $\text{Fe}^{2+}$ gleich $[\text{Ar}]\,3d^6$ und $\text{Fe}^{3+}$ gleich $[\text{Ar}]\,3d^5$ (besonders stabile, halbgefüllte $3d$-Unterschale).
> 2. **Ausnahmen bei Cr und Cu:** Halb- und vollbesetzte $d$-Unterschalen sind energetisch besonders günstig: $\text{Cr}$ ($Z=24$) ist $[\text{Ar}]\,3d^5\,4s^1$ (nicht $3d^4\,4s^2$), und $\text{Cu}$ ($Z=29$) ist $[\text{Ar}]\,3d^{10}\,4s^1$ (nicht $3d^9\,4s^2$).
> 3. **Valenzelektronen:** Bei Hauptgruppenelementen entspricht die Zahl der Aussenelektronen (Valenzelektronen) der Hauptgruppennummer (I–VIII bzw. Einerziffer der IUPAC-Gruppen 1, 2, 13–18).

---

## 1.4 Aufbau des PSE und periodische Trends

Das Periodensystem der Elemente (PSE) ist ein direktes Abbild der Elektronenkonfiguration:
- **Perioden (waagerechte Zeilen, 1–7):** Die Periodennummer entspricht der **höchsten besetzten Hauptquantenzahl $n$** (Anzahl der Elektronenschalen).
- **Gruppen (senkrechte Spalten, 1–18):** Elemente derselben Hauptgruppe besitzen die **gleiche Anzahl Valenzelektronen** und daher sehr ähnliche chemische Eigenschaften.
  - **Hauptgruppen (s- und p-Block):** Gruppe 1 (Alkalimetalle), Gruppe 2 (Erdalkalimetalle), Gruppe 13 (Borgruppe), Gruppe 14 (Kohlenstoffgruppe), Gruppe 15 (Stickstoffgruppe), Gruppe 16 (Chalkogene), Gruppe 17 (Halogene), Gruppe 18 (Edelgase).
  - **Nebengruppen (d-Block):** Übergangsmetalle (Gruppen 3–12).
  - **Lanthanoide & Actinoide (f-Block).**
- **Oktettregel:** Hauptgruppenelemente streben in chemischen Reaktionen danach, durch Aufnahme, Abgabe oder Teilen von Elektronen eine vollbesetzte Valenzschale mit **8 Valenzelektronen** (Edelgaskonfiguration, bzw. 2 bei H/He/Li) zu erreichen.

### Periodische Trends physikalisch erklärt

Entscheidend für alle Trends sind zwei Grössen:
1. Die **effektive Kernladung** $Z_{\text{eff}} = Z - \sigma$ (Kernladung minus Abschirmung $\sigma$ durch innere Elektronen). Innerhalb einer **Periode von links nach rechts** steigt $Z$, während die Elektronen in dieselbe Schale eingebaut werden (Abschirmung steigt kaum) $\implies$ **$Z_{\text{eff}}$ steigt stark**.
2. Der **Abstand der Valenzelektronen vom Kern** (Hauptquantenzahl $n$). Innerhalb einer **Gruppe von oben nach unten** kommt pro Periode eine neue Schale hinzu $\implies$ der Abstand nimmt stark zu und die inneren Schalen schirmen stärker ab.

| Eigenschaft | Definition | In der Periode (links $\to$ rechts) | In der Gruppe (oben $\to$ unten) | Begründung |
| :--- | :--- | :--- | :--- | :--- |
| **Atomradius** | Halber Kernabstand zweier gleicher Atome | **nimmt ab** ($\downarrow$) | **nimmt zu** ($\uparrow$) | Periode: höhere $Z_{\text{eff}}$ zieht Hülle enger an. Gruppe: zusätzliche Schale ($n$ steigt). |
| **Ionisierungsenergie ($IE_1$)** | Energie, um 1 $e^-$ aus einem gasförmigen Atom zu entfernen ($\text{X}_{(g)} \to \text{X}^+_{(g)} + e^-$) | **nimmt zu** ($\uparrow$) | **nimmt ab** ($\downarrow$) | Periode: kleinerer Radius & höhere $Z_{\text{eff}}$ halten $e^-$ fester. Gruppe: grösserer Abstand, leichtere Ablösung. |
| **Elektronegativität (EN nach Pauling)** | Mass für das Bestreben eines Atoms, Bindungselektronen anzuziehen | **nimmt zu** ($\uparrow$) (Maximum: $\text{F} = 4{,}0$) | **nimmt ab** ($\downarrow$) (Minimum: $\text{Cs}/\text{Fr} \approx 0{,}7$) | Kleine Atome mit hoher $Z_{\text{eff}}$ ziehen Bindungselektronen stark an. Edelgase haben i. d. R. keinen EN-Wert. |
| **Metallcharakter** | Neigung zur Elektronenabgabe (Kationenbildung) | **nimmt ab** ($\downarrow$) (Metall $\to$ Nichtmetall) | **nimmt zu** ($\uparrow$) | Niedrige $IE_1$ und niedrige EN begünstigen Elektronenabgabe. |

**Ionenradien im Vergleich zum Atomradius:**
- **Kationen** sind stets **deutlich kleiner** als ihre neutralen Atome (z. B. $r(\text{Na}^+) < r(\text{Na})$), da oft die gesamte äusserste Schale wegfällt und die verbleibenden Elektronen stärker vom Kern angezogen werden.
- **Anionen** sind stets **deutlich grösser** als ihre neutralen Atome (z. B. $r(\text{Cl}^-) > r(\text{Cl})$), da zusätzliche Elektronen in der Valenzschale die gegenseitige elektrostatische Abstossung erhöhen.

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Relative Atommasse aus Isotopenhäufigkeiten
> Natürliches Chlor besteht aus zwei stabilen Isotopen: $^{35}\text{Cl}$ (Masse $34{,}969\,\text{u}$, Anteil $75{,}77\,\%$) und $^{37}\text{Cl}$ (Masse $36{,}966\,\text{u}$, Anteil $24{,}23\,\%$). Berechne die relative Atommasse $A_r(\text{Cl})$ und bestimme für ein $^{37}\text{Cl}^-$-Ion die Anzahl Protonen, Neutronen und Elektronen.
>
> **Lösung:**
> 1. **Relative Atommasse:**
>    $$A_r(\text{Cl}) = 0{,}7577 \cdot 34{,}969\,\text{u} + 0{,}2423 \cdot 36{,}966\,\text{u} = 26{,}496\,\text{u} + 8{,}957\,\text{u} = 35{,}453\,\text{u} \approx 35{,}45\,\text{u}$$
>    (Stimmt exakt mit dem Tabellenwert im PSE überein.)
> 2. **Elementarteilchen in $^{37}_{17}\text{Cl}^-$:**
>    - Ordnungszahl von Chlor im PSE: $Z = 17 \implies \mathbf{17\text{ Protonen}}$.
>    - Neutronen: $N = A - Z = 37 - 17 = \mathbf{20\text{ Neutronen}}$.
>    - Elektronen: Einfach negativ geladenes Anion ($1-$), also 1 Elektron mehr als Protonen: $17 + 1 = \mathbf{18\text{ Elektronen}}$.

> [!example] Musterbeispiel 2: Elektronenkonfiguration und Kästchendiagramm
> Gib die vollständige Elektronenkonfiguration, die Edelgaskurzschreibweise sowie die Besetzung der Valenzorbitale (Hundsche Regel) für Schwefel ($Z=16$) und das Sulfid-Ion ($\text{S}^{2-}$) an.
>
> **Lösung:**
> - **Schwefel ($\text{S}$, $Z=16$, 16 $e^-$):**
>   - Vollständig: $1s^2\,2s^2\,2p^6\,3s^2\,3p^4$
>   - Kurzschreibweise: $[\text{Ne}]\,3s^2\,3p^4$
>   - Valenzorbitale: $3s$: $[\uparrow\downarrow]$, $3p$: $[\uparrow\downarrow]\;[\uparrow]\;[\uparrow]$ (gemäss Hundscher Regel 2 ungepaarte Elektronen $\implies$ Schwefel bildet typischerweise 2 kovalente Bindungen oder nimmt 2 $e^-$ auf).
> - **Sulfid-Ion ($\text{S}^{2-}$, 18 $e^-$):**
>   - Nimmt 2 Elektronen in die $3p$-Orbitale auf: $1s^2\,2s^2\,2p^6\,3s^2\,3p^6 = [\text{Ar}]$.
>   - $\text{S}^{2-}$ ist **isoelektronisch** zu Argon (gleiche Elektronenkonfiguration, Oktett erreicht).

> [!example] Musterbeispiel 3: Interpretation von Ionisierungsenergien
> Ein Element der 3. Periode hat folgende aufeinanderfolgende Ionisierungsenergien (in $\text{kJ}\,\text{mol}^{-1}$):
> $IE_1 = 738$, $IE_2 = 1451$, $IE_3 = 7733$, $IE_4 = 10543$.
> Um welches Element handelt es sich? Begründe ausführlich.
>
> **Lösung:**
> - Von $IE_1$ zu $IE_2$ verdoppelt sich die Energie ungefähr (normaler Anstieg, da ein Elektron aus einem bereits positiv geladenen Ion entfernt wird).
> - Von **$IE_2$ zu $IE_3$** erfolgt ein **massiver Sprung** (mehr als verfünffacht!).
> - *Begründung:* Die ersten beiden Elektronen stammen aus der äussersten Valenzschale ($n=3$). Das dritte Elektron muss aus der darunterliegenden, vollbesetzten Edelgasschale ($n=2$, Neon-Konfiguration) herausgelöst werden, die viel näher am Kern liegt und extrem stabil ist.
> - Das Element besitzt also **2 Valenzelektronen** (2. Hauptgruppe) in der 3. Periode $\implies$ **Magnesium ($\text{Mg}$)**.

---

## Übungsaufgaben

> [!question] Aufgabe 1: Nuklide und Ionen
> Bestimme die Anzahl Protonen, Neutronen und Elektronen für folgende Teilchen:
> a) $^{56}_{26}\text{Fe}^{3+}$
> b) $^{31}_{15}\text{P}^{3-}$
> c) $^{235}_{92}\text{U}$

> [!success]- Lösung anzeigen
> a) $^{56}_{26}\text{Fe}^{3+}$: $p^+ = 26$, $n^0 = 56 - 26 = 30$, $e^- = 26 - 3 = 23$.
> b) $^{31}_{15}\text{P}^{3-}$: $p^+ = 15$, $n^0 = 31 - 15 = 16$, $e^- = 15 + 3 = 18$.
> c) $^{235}_{92}\text{U}$: $p^+ = 92$, $n^0 = 235 - 92 = 143$, $e^- = 92$ (neutral).

> [!question] Aufgabe 2: Quantenzahlen prüfen
> Welche der folgenden Sätze von Quantenzahlen $(n, l, m_l, m_s)$ sind erlaubt, welche sind verboten? Begründe jeden verbotenen Fall.
> a) $(3, 2, -2, +\frac{1}{2})$
> b) $(2, 2, 0, -\frac{1}{2})$
> c) $(4, 1, +2, +\frac{1}{2})$
> d) $(1, 0, 0, -\frac{1}{2})$

> [!success]- Lösung anzeigen
> a) **Erlaubt:** $n=3$, $l=2 \le n-1$ ($3d$-Orbital), $m_l = -2 \in \{-2,-1,0,1,2\}$, $m_s = +\frac{1}{2}$.
> b) **Verboten:** Für $n=2$ darf $l$ maximal $n-1 = 1$ sein (es gibt kein $2d$-Orbital).
> c) **Verboten:** Für $l=1$ ($p$-Orbital) darf $m_l$ nur Werte zwischen $-1$ und $+1$ annehmen ($+2$ ist unmöglich).
> d) **Erlaubt:** Beschreibt ein Elektron im $1s$-Orbital.

> [!question] Aufgabe 3: Elektronenkonfiguration von Übergangsmetallen
> Gib die Elektronenkonfiguration (Edelgaskurzschreibweise) an für: $\text{Ca}^{2+}$, $\text{Ti}$ ($Z=22$), $\text{Cu}$ ($Z=29$), $\text{Zn}^{2+}$ ($Z=30$).

> [!success]- Lösung anzeigen
> - $\text{Ca}^{2+}$ ($Z=20$, 18 $e^-$): $[\text{Ar}]$
> - $\text{Ti}$ ($Z=22$): $[\text{Ar}]\,3d^2\,4s^2$
> - $\text{Cu}$ ($Z=29$, Ausnahme!): $[\text{Ar}]\,3d^{10}\,4s^1$
> - $\text{Zn}^{2+}$ ($Z=30$, 28 $e^-$, Abgabe der beiden $4s$-Elektronen): $[\text{Ar}]\,3d^{10}$

> [!question] Aufgabe 4: Periodische Trends und isoelektronische Ionen
> Ordne die isoelektronischen Teilchen $\text{O}^{2-}$, $\text{F}^-$, $\text{Na}^+$ und $\text{Mg}^{2+}$ nach **zunehmendem Ionenradius** und begründe deine Reihenfolge.

> [!success]- Lösung anzeigen
> Alle vier Teilchen besitzen exakt **10 Elektronen** ($1s^2\,2s^2\,2p^6$, Neon-Konfiguration), unterscheiden sich aber in der Kernladungszahl $Z$:
> - $\text{Mg}^{2+}$ ($Z=12$), $\text{Na}^+$ ($Z=11$), $\text{F}^-$ ($Z=9$), $\text{O}^{2-}$ ($Z=8$).
> - Je grösser $Z$ bei gleicher Elektronenzahl, desto stärker werden die 10 Elektronen vom Kern angezogen $\implies$ kleinerer Radius.
> - **Reihenfolge (kleinster $\to$ grösster):** $\text{Mg}^{2+} < \text{Na}^+ < \text{F}^- < \text{O}^{2-}$.

> [!question] Aufgabe 5: Relative Atommasse von Kupfer
> Kupfer besitzt eine relative Atommasse von $63{,}546\,\text{u}$ und besteht aus den beiden Isotopen $^{63}\text{Cu}$ ($62{,}930\,\text{u}$) und $^{65}\text{Cu}$ ($64{,}928\,\text{u}$). Berechne die prozentualen Häufigkeiten beider Isotope.

> [!success]- Lösung anzeigen
> Sei $x$ der Anteil von $^{63}\text{Cu}$, dann ist $(1-x)$ der Anteil von $^{65}\text{Cu}$:
> $$x \cdot 62{,}930 + (1-x) \cdot 64{,}928 = 63{,}546$$
> $$62{,}930x + 64{,}928 - 64{,}928x = 63{,}546$$
> $$-1{,}998x = -1{,}382 \implies x = \frac{1{,}382}{1{,}998} \approx 0{,}6917 = 69{,}17\,\%$$
> - Anteil $^{63}\text{Cu}$: **$69{,}2\,\%$**
> - Anteil $^{65}\text{Cu}$: $100\,\% - 69{,}2\,\% =$ **$30{,}8\,\%$**

---

## Active Recall (Selbsttest)

#flashcards

**Worin unterscheiden sich ein homogenes Gemisch (z. B. Salzwasser) und eine chemische Verbindung (z. B. Wasser)?** :: Ein homogenes Gemisch hat eine variable Zusammensetzung, keine scharfen Schmelz-/Siedepunkte und lässt sich physikalisch trennen; eine Verbindung hat eine feste stöchiometrische Zusammensetzung, konstante Kennwerte und lässt sich nur chemisch zerlegen.
**Welches Ergebnis des Rutherford-Streuversuchs bewies die Existenz eines winzigen, positiv geladenen Atomkerns?** :: Fast alle $\alpha$-Teilchen durchdrangen die Goldfolie ungehindert (leerer Raum), aber sehr wenige wurden stark abgelenkt oder zurückgeworfen (Konzentration von Masse und positiver Ladung auf winzigstem Raum).
**Wie viele Orbitale und wie viele Elektronen passen maximal in die 3. Schale ($n=3$)?** :: $s$ (1 Orbital), $p$ (3 Orbitale), $d$ (5 Orbitale) = 9 Orbitale $\implies$ maximal $2 \cdot 3^2 = 18$ Elektronen.
**Was besagt die Hundsche Regel?** :: Energiegleiche (entartete) Orbitale werden zuerst einfach mit parallelem Spin besetzt, bevor ein Orbital doppelt besetzt wird.
**Warum hat Kalium ($Z=19$) sein letztes Elektron im $4s$- und nicht im $3d$-Orbital?** :: Durch stärkere Durchdringung der inneren Schalen (geringere Abschirmung) ist das $4s$-Orbital energetisch tiefer als das $3d$-Orbital.
**Warum nimmt der Atomradius innerhalb einer Periode von links nach rechts ab, obwohl mehr Elektronen hinzukommen?** :: Die Elektronen kommen in dieselbe Schale, während die Kernladungszahl $Z$ steigt; die höhere effektive Kernladung zieht die Elektronenhülle stärker an.
**Warum ist die 1. Ionisierungsenergie von Stickstoff ($[\text{He}]\,2s^2\,2p^3$) leicht höher als die von Sauerstoff ($[\text{He}]\,2s^2\,2p^4$)?** :: Stickstoff besitzt eine energetisch besonders stabile, exakt halbgefüllte $2p$-Unterschale; bei Sauerstoff bewirkt die Elektronenpaarung in einem $2p$-Orbital zusätzliche Abstossung, sodass das 4. $p$-Elektron leichter entfernt wird.
**Was ist die Definition der Elektronegativität nach Pauling, und welches Element hat den höchsten Wert?** :: Mass für das Bestreben eines Atoms, in einer chemischen Bindung die Bindungselektronen an sich zu ziehen. Höchster Wert: Fluor ($\text{EN} = 4{,}0$).

---

## Vernetzungen

- **Nächstes Kapitel:** [[02_Chemische_Bindungen_und_Molekuelgeometrie]] (aus Valenzelektronen und EN entstehen die drei Bindungsarten)
- **Chemie intern:** [[06_Redoxreaktionen_und_Elektrochemie]] (Elektronenabgabe/-aufnahme, EN bestimmt Oxidationszahlen), [[07_Organische_Chemie_Stoffklassen_und_Reaktionen]] (Hybridisierung von s- und p-Orbitalen)
- **Physik:** [[08_Atom_Kernphysik_und_Radioaktivitaet]] (Bohr-Modell, Linienspektren, Isotope, Kernzerfall)
- **Mathematik:** [[01_Algebra_Gleichungen_und_Grundlagen]] (Lineare Gleichungen für Isotopenanteile)
- **Übersicht:** [[00_MOC_Chemie]] | [[04_Vernetzung_Interdisziplinaer]]
