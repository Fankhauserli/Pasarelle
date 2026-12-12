# Chemie (Passerelle 2027) – Komplettes NotebookLM-Quellenpaket

> Lade diese einzelne Datei auf `notebooklm.google.com` hoch und klicke auf **Audio Overview (Deutsch)** mit dem Prompt: *«Erkläre den Stoff spannend und locker im Stil von OverSimplified / The Science of Everything mit Fun Facts und Prüfungsfallen für einen Schweizer Passerelle-Kandidaten (Technische BM).»*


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

---

[[01_Atombau_Orbitalmodell_und_PSE|⬅️ Kapitel 1: Atombau & PSE]] | [[00_MOC_Chemie|🧪 MOC Chemie]] | [[00_HOME_Passerelle_2027|🏠 Home]] | [[03_Stoechiometrie_und_Chemische_Reaktionen|Kapitel 3: Stöchiometrie ➡️]]

# 2. Chemische Bindungen und Molekülgeometrie

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP12_Chemie_Atombau_Bindungen_und_Gleichgewicht|EP12: Atombau, VSEPR & Gleichgewicht]]
> ![[EP12_Chemie_Atombau_Bindungen_und_Gleichgewicht.mp3]]

> [!abstract] 🖼️ Visuelle Übersicht: VSEPR-Molekülgeometrie
> ![[Grafik_Chemie_VSEPR_Titrationskurve.jpg]]

> [!tip] GIBB Technische BM (TALS) Kontext
> Die Begriffe Ionen-, Atom- und Metallbindung sind dir aus der Grundbildung oder Werkstoffkunde möglicherweise qualitativ bekannt. Für die Passerelle musst du jedoch **sicher Lewis-Formeln zeichnen (inkl. Formalladungen und Mesomerie)**, aus der Elektronenpaarabstossung (**VSEPR-Modell**) die exakte dreidimensionale Molekülgeometrie und die **Dipoleigenschaft** vorhersagen sowie **Siedepunkte und Löslichkeiten** systematisch aus zwischenmolekularen Kräften begründen können. Dies ist das Fundament für fast die gesamte organische Chemie und Biochemie!

## Lernziele (SMK-Richtlinien)
- [ ] Die drei Hauptbindungsarten (Ionenbindung, kovalente Bindung, Metallbindung) anhand der Elektronegativitätsdifferenz $\Delta\text{EN}$ unterscheiden und ihre makroskopischen Stoffeigenschaften (Schmelzpunkt, Leitfähigkeit, Verformbarkeit) mikroskopisch erklären.
- [ ] Verhältnisformeln von Salzen aufstellen und die Abhängigkeit der Gitterenergie von Ionenladung und Ionenradius (Coulomb-Gesetz) begründen.
- [ ] Korrekte Lewis-Formeln (Valenzstrichformeln) für Moleküle und mehratomige Ionen erstellen, Formalladungen berechnen und mesomere Grenzstrukturen zeichnen.
- [ ] Mithilfe des VSEPR-Modells die räumliche Geometrie (linear, gewinkelt, trigonal-planar, trigonal-pyramidal, tetraedrisch) und Bindungswinkel vorhersagen sowie entscheiden, ob ein Molekül ein permanenter Dipol ist.
- [ ] Die drei zwischenmolekularen Wechselwirkungen (Van-der-Waals-/London-Kräfte, Dipol-Dipol-Kräfte, Wasserstoffbrückenbindungen) vergleichen und damit Siedepunkte, Löslichkeit («Gleiches löst Gleiches») und die Dichteanomalie des Wassers erklären.

---

## 2.1 Übersicht der drei Hauptbindungsarten

Atome gehen chemische Bindungen ein, um durch Erreichen der **Edelgaskonfiguration (Oktettregel)** einen energetisch günstigeren (tieferen) Zustand zu erreichen. Als Faustregel zur Einordnung dient die **Elektronegativitätsdifferenz** $\Delta\text{EN} = |\text{EN}_A - \text{EN}_B|$:

```mermaid
flowchart LR
    B["Chemische Bindung"] --> I["Ionenbindung (Metall + Nichtmetall, Delta EN > 1.7)"]
    B --> K["Kovalente Bindung (Nichtmetall + Nichtmetall)"]
    B --> M["Metallbindung (Metall + Metall, niedrige EN)"]
    K --> Ku["Unpolar (Delta EN < 0.4)"]
    K --> Kp["Polar (0.4 <= Delta EN <= 1.7)"]
```

| Eigenschaft | Ionenbindung (Salze) | Kovalente Bindung (Moleküle) | Metallbindung (Metalle) |
| :--- | :--- | :--- | :--- |
| **Bindungspartner** | Metall + Nichtmetall | Nichtmetall + Nichtmetall | Metall + Metall |
| **Bindungsprinzip** | Vollständige $e^-$-Übertragung $\to$ elektrostatische Anziehung im Ionengitter | Gemeinsame Elektronenpaare (Überlappung von Orbitalen) | Positiv geladene Atomrümpfe im frei beweglichen **Elektronengas** |
| **Schmelz-/Siedepunkt** | Sehr hoch (starke Gitterenergie) | Meist tief bis mittel (nur schwache zw.-mol. Kräfte werden gebrochen; Ausnahme: Atomgitter wie Diamant, $\text{SiO}_2$) | Meist hoch (Ausnahme: $\text{Hg}$, Alkalimetalle) |
| **Elektrische Leitfähigkeit** | Fest: **nein** (Ionen fixiert); Schmelze & Lösung: **ja** (bewegliche Ionen) | **Nein** (keine freien Ladungsträger; Ausnahme: Graphit) | **Sehr gut** (fest & flüssig, dank freiem Elektronengas) |
| **Mechanisches Verhalten** | **Spröde** (Verschiebung bringt gleichnamige Ladungen gegenüber $\to$ Abstossung, Bruch) | Weich/flüchtig (Molekülkristalle) bzw. extrem hart (Diamant) | **Verformbar / duktil** (Elektronengas wirkt als flexibler «Kitt») |

---

## 2.2 Ionenbindung und Gitterenergie

Bei der Ionenbindung gibt ein Metallatom Elektronen ab (Kation), und ein Nichtmetallatom nimmt sie auf (Anion). Es bilden sich **keine einzelnen Moleküle**, sondern ein regelmässiges dreidimensionales **Ionengitter** (z. B. $\text{NaCl}$-Gitter). Die Formel ($\text{NaCl}$, $\text{CaCl}_2$, $\text{Al}_2\text{O}_3$) ist daher stets eine **Verhältnisformel**, die durch Ladungsausgleich entsteht.

> [!info] Gitterenergie und Coulomb-Gesetz
> Die **Gitterenergie** ist die Energie, die frei wird, wenn sich gasförmige Ionen zu einem festen Ionengitter zusammenlagern (bzw. die aufgewendet werden muss, um das Gitter in gasförmige Ionen zu zerlegen). Nach dem **Coulomb-Gesetz** hängt die elektrostatische Anziehungskraft $F$ zwischen zwei Ionen ab von:
> $$F \propto \frac{|q_+ \cdot q_-|}{r^2}$$
> - **Ionenladung ($q_+, q_-$):** Höhere Ladungen bewirken eine drastisch höhere Gitterenergie (z. B. $\text{MgO}$ mit $\text{Mg}^{2+}/\text{O}^{2-}$ hat $T_S = 2852\,^\circ\text{C}$, $\text{NaCl}$ mit $\text{Na}^+/\text{Cl}^-$ nur $801\,^\circ\text{C}$).
> - **Ionenradius ($r = r_+ + r_-$):** Kleinere Ionen kommen sich näher $\implies$ stärkere Anziehung, höhere Gitterenergie (z. B. $T_S(\text{NaF}) > T_S(\text{NaCl}) > T_S(\text{NaBr})$).

---

## 2.3 Kovalente Bindung, Lewis-Formeln, Formalladung und Mesomerie

Nichtmetallatome erreichen das Oktett, indem sie Valenzelektronen **gemeinsam nutzen**. Ein gemeinsames Elektronenpaar bildet eine **Einfachbindung** ($\sigma$-Bindung); zwei oder drei gemeinsame Paare bilden eine **Doppel-** bzw. **Dreifachbindung** ($\sigma$- plus ein oder zwei $\pi$-Bindungen). Mehrfachbindungen sind kürzer und energiereicher als Einfachbindungen.

### Systematisches Aufstellen von Lewis-Formeln (5-Schritte-Rezept)
1. **Gesamtanzahl Valenzelektronen ($N_{\text{VE}}$) berechnen:** Alle Valenzelektronen addieren. Bei Anionen Ladung **addieren**, bei Kationen **subtrahieren**.
2. **Grundgerüst zeichnen:** Das Atom mit der geringsten Elektronegativität (ausser $\text{H}$, das immer aussen sitzt) steht im Zentrum. Alle Nachbaratome durch Einfachbindungen (je $2\,e^-$) verbinden.
3. **Oktette der Aussenatome auffüllen:** Restliche Elektronen als freie Elektronenpaare an die Aussenatome verteilen ($\text{H}$ bekommt nur $2\,e^-$!).
4. **Restliche Elektronen ans Zentralatom:** Falls noch Elektronen übrig sind, kommen sie als freie Paare ans Zentralatom.
5. **Oktett des Zentralatoms prüfen:** Hat das Zentralatom weniger als $8\,e^-$, werden freie Elektronenpaare von Aussenatomen zu **Doppel- oder Dreifachbindungen** umgeklappt. (Achtung: Elemente ab der 3. Periode wie $\text{P}$ oder $\text{S}$ können das Oktett überschreiten, z. B. $\text{H}_2\text{SO}_4$, $\text{H}_3\text{PO}_4$.)

> [!info] Formalladung und Mesomerie
> Die **Formalladung ($FL$)** eines Atoms in einer Lewis-Formel prüft die Plausibilität der Struktur:
> $$FL = \text{Valenzelektronen (PSE)} - \text{freie Elektronen} - \text{Anzahl Bindungsstriche}$$
> Die Summe aller Formalladungen muss exakt gleich der Gesamtladung des Moleküls/Ions sein. Bevorzugt sind Strukturen mit möglichst kleinen Formalladungen und negativen Formalladungen an den elektronegativeren Atomen.
>
> **Mesomerie (Resonanz):** Lässt sich ein Molekül oder Ion durch mehrere gleichwertige Lewis-Formeln darstellen, die sich **nur in der Verteilung von $\pi$- und freien Elektronen** unterscheiden (die Atomkerne bleiben am selben Ort!), so sind diese **mesomere Grenzstrukturen** (verbunden durch den Mesomeriepfeil $\longleftrightarrow$). Der reale Zustand ist ein energetisch besonders stabiler **Zwischenzustand** mit delokalisierten Elektronen (z. B. Carbonat-Ion $\text{CO}_3^{2-}$, Nitrat-Ion $\text{NO}_3^-$, Ozon $\text{O}_3$, Benzol $\text{C}_6\text{H}_6$).

---

## 2.4 VSEPR-Modell (Molekülgeometrie) und Dipole

Das **VSEPR-Modell** (*Valence Shell Electron Pair Repulsion* / Elektronenpaarabstossungsmodell) sagt die 3D-Struktur eines Moleküls voraus:
- Alle Elektronenpaare (bindende und freie) rund um ein Zentralatom stossen sich ab und nehmen den **grösstmöglichen Abstand** zueinander ein.
- **Wichtige Regel:** Doppel- und Dreifachbindungen zählen im VSEPR-Modell wie **eine einzige Elektronenwolke (1 Ligand)**!
- **Freie Elektronenpaare** brauchen **mehr Raum** als bindende Elektronenpaare und drücken die Bindungswinkel etwas zusammen (z. B. $\text{CH}_4: 109{,}5^\circ \to \text{NH}_3: 107^\circ \to \text{H}_2\text{O}: 104{,}5^\circ$).

| Elektronengruppen am Zentralatom | Bindungspartner | Freie $e^-$-Paare | Molekülgeometrie | Idealer Winkel | Beispiele |
| :-: | :-: | :-: | :--- | :---: | :--- |
| **2** | 2 | 0 | **Linear** | $180^\circ$ | $\text{CO}_2$, $\text{HCN}$, $\text{BeCl}_2$ |
| **3** | 3 | 0 | **Trigonal-planar** | $120^\circ$ | $\text{BF}_3$, $\text{H}_2\text{CO}$, $\text{CO}_3^{2-}$ |
| **3** | 2 | 1 | **Gewinkelt** | $< 120^\circ$ | $\text{SO}_2$, $\text{O}_3$ |
| **4** | 4 | 0 | **Tetraedrisch** | $109{,}5^\circ$ | $\text{CH}_4$, $\text{CCl}_4$, $\text{NH}_4^+$ |
| **4** | 3 | 1 | **Trigonal-pyramidal** | $\approx 107^\circ$ | $\text{NH}_3$, $\text{H}_3\text{O}^+$, $\text{PCl}_3$ |
| **4** | 2 | 2 | **Gewinkelt** | $\approx 104{,}5^\circ$ | $\text{H}_2\text{O}$, $\text{H}_2\text{S}$ |

### Polare Bindung vs. Dipol-Molekül
- Eine **polare Bindung** liegt vor, wenn $0{,}4 \le \Delta\text{EN} \le 1{,}7$. Es entstehen Teilladungen ($\delta^+$ am elektropositiveren, $\delta^-$ am elektronegativeren Atom).
- Ein **Dipol-Molekül** entsteht aber **nur**, wenn die Schwerpunkte der positiven und negativen Teilladungen **nicht zusammenfallen** (asymmetrische Geometrie!).
  - **$\text{H}_2\text{O}$:** Polare $\text{O}-\text{H}$-Bindungen + **gewinkelte** Struktur $\implies$ **starker Dipol**.
  - **$\text{CO}_2$:** Polare $\text{C}=\text{O}$-Bindungen ($\Delta\text{EN} = 1{,}0$), aber **lineare** Struktur ($180^\circ$) $\implies$ die beiden Bindungsdipole heben sich vektoriell auf $\implies$ **kein Dipol**!
  - **$\text{CCl}_4$:** Polare $\text{C}-\text{Cl}$-Bindungen, aber symmetrisch **tetraedrisch** $\implies$ **kein Dipol**!

> [!warning] Häufige Prüfungsfehler
> 1. **«Polare Bindung = Dipol»:** Falsch! Immer zuerst die 3D-Geometrie nach VSEPR bestimmen ($\text{CO}_2$, $\text{BF}_3$, $\text{CCl}_4$ sind unpolare Moleküle trotz polarer Bindungen!).
> 2. **Bindungsstärke vs. Siedepunkt:** Beim Sieden von Wasser ($100\,^\circ\text{C}$) werden **NICHT** die kovalenten $\text{O}-\text{H}$-Bindungen gebrochen, sondern ausschliesslich die **zwischenmolekularen Wasserstoffbrückenbindungen**!

---

## 2.5 Zwischenmolekulare Kräfte, Löslichkeit und Dichteanomalie

Zwischenmolekulare Kräfte wirken *zwischen* neutralen Molekülen und bestimmen Aggregatzustand, Schmelz-/Siedepunkt und Löslichkeit. Sie sind deutlich schwächer als innermolekulare kovalente Bindungen.

| Wechselwirkung | Voraussetzung | Wirkungsweise | Stärke (Richtwert) | Beispiele |
| :--- | :--- | :--- | :---: | :--- |
| **Van-der-Waals-Kräfte (London-Dispersionskräfte)** | **Alle** Moleküle (einzige Kraft bei unpolaren Molekülen) | Kurzzeitige Schwankungen der Elektronendichte erzeugen temporäre Dipole, die Nachbardipole induzieren. **Steigt stark mit Molekülgrösse (Elektronenzahl) und Kontaktoberfläche!** | sehr schwach ($0{,}5\text{–}5\,\text{kJ/mol}$, bei grossen Molekülen beträchtlich) | $\text{CH}_4, \text{I}_2$, Alkane, Edelgase |
| **Dipol-Dipol-Kräfte** | **Permanente Dipole** (ohne H-Brücken) | Elektrostatische Anziehung zwischen $\delta^+$ des einen und $\delta^-$ des anderen Moleküls. | mittel ($5\text{–}20\,\text{kJ/mol}$) | $\text{HCl}$, Aceton, $\text{CHCl}_3$ |
| **Wasserstoffbrückenbindungen (H-Brücken)** | Ein **$\text{H}$-Atom direkt gebunden an $\text{F}, \text{O}$ oder $\text{N}$** + ein freies $e^-$-Paar an $\text{F}, \text{O}$ oder $\text{N}$ | Extrem starke, gerichtete Dipol-Dipol-Anziehung zwischen dem stark positivierten $\text{H}^{\delta+}$ und dem freien Elektronenpaar von $\text{F}, \text{O}$ oder $\text{N}$. | stark ($15\text{–}40\,\text{kJ/mol}$) | $\text{H}_2\text{O}, \text{NH}_3, \text{HF}$, Alkohole, DNA-Basenpaare |

### Löslichkeit: «Gleiches löst Gleiches» (*Similia similibus solvuntur*)
- **Polare Stoffe & Salze** lösen sich gut in **polaren Lösungsmitteln** (z. B. Wasser $\to$ **hydrophil**). Beim Lösen von Salzen (z. B. $\text{NaCl}$ in $\text{H}_2\text{O}$) lagern sich Wasserdipole mit dem richtigen Pol an die Ionen an (**Hydratation**). Die freigesetzte Hydratationsenergie überwindet die Gitterenergie.
- **Unpolare Stoffe** (z. B. Fette, Benzin, $\text{I}_2$) lösen sich gut in **unpolaren Lösungsmitteln** (z. B. Hexan $\to$ **lipophil / hydrophob**). In Wasser würden sie das starke H-Brücken-Netzwerk der Wassermoleküle zerstören, ohne gleichwertige neue Wechselwirkungen einzugehen.

### Dichteanomalie des Wassers
Wasser hat seinen extrem hohen Siedepunkt ($100\,^\circ\text{C}$, im Vergleich zu $\text{H}_2\text{S}$: $-60\,^\circ\text{C}$) aufgrund der bis zu **4 Wasserstoffbrücken pro $\text{H}_2\text{O}$-Molekül**.
Beim Gefrieren ($0\,^\circ\text{C}$) bilden diese gerichteten H-Brücken ein starres, hexagonales Kristallgitter mit **grossen Hohlräumen**. Dadurch nimmt das Volumen beim Gefrieren um ca. $9\,\%$ zu: **Eis hat eine geringere Dichte als flüssiges Wasser** ($\rho_{\text{Eis}} = 0{,}917\,\text{g/cm}^3 < \rho_{\text{Wasser}, 4\,^\circ\text{C}} = 1{,}000\,\text{g/cm}^3$) und schwimmt oben! Das Dichtemaximum liegt bei **$4\,^\circ\text{C}$** (beim Erwärmen von $0\,^\circ\text{C}$ auf $4\,^\circ\text{C}$ brechen H-Brücken auf und Moleküle rücken in die Hohlräume; erst ab $4\,^\circ\text{C}$ überwiegt die normale thermische Ausdehnung). Dies ermöglicht das Überleben von Wasserorganismen im Winter.

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Lewis-Formel, Formalladung und Mesomerie von Nitrat ($\text{NO}_3^-$)
> Erstelle die Lewis-Formel des Nitrat-Ions $\text{NO}_3^-$, bestimme alle Formalladungen, zeichne die mesomeren Grenzstrukturen und gib die Molekülgeometrie an.
>
> **Lösung:**
> 1. **Valenzelektronen:** $\text{N}$ (5) $+ 3 \cdot \text{O}$ ($3 \cdot 6 = 18$) $+ 1$ (für Ladung $1-$) $= 24\,e^-$ (= 12 Elektronenpaare).
> 2. **Gerüst & Oktette:** $\text{N}$ im Zentrum mit 3 Einfachbindungen zu den 3 $\text{O}$-Atomen ($6\,e^-$ verbraucht). Die restlichen $18\,e^-$ als je 3 freie Paare an die 3 $\text{O}$-Atome.
> 3. **Oktett am $\text{N}$:** $\text{N}$ hat erst $6\,e^-$ $\implies$ ein freies Paar eines $\text{O}$-Atoms bildet eine $\text{N}=\text{O}$-Doppelbindung.
> 4. **Formalladungen:**
>    - $\text{N}$ (4 Bindungen, 0 freie $e^-$): $FL = 5 - 0 - 4 = \mathbf{+1}$.
>    - Doppelt gebundenes $\text{O}$ (2 Bindungen, 4 freie $e^-$): $FL = 6 - 4 - 2 = \mathbf{0}$.
>    - Die beiden einfach gebundenen $\text{O}$ (1 Bindung, 6 freie $e^-$): $FL = 6 - 6 - 1 = \mathbf{-1}$.
>    - Summe: $+1 + 0 + (-1) + (-1) = -1$ (stimmt!).
> 5. **Mesomerie:** Da die Doppelbindung an jedem der drei $\text{O}$-Atome sitzen kann, existieren **3 gleichwertige mesomere Grenzstrukturen**. Real sind alle drei $\text{N}-\text{O}$-Bindungen exakt gleich lang (Bindungsordnung $1\frac{1}{3}$).
> 6. **VSEPR-Geometrie:** 3 Bindungspartner (die Doppelbindung zählt als 1 Gruppe), 0 freie Paare am $\text{N}$ $\implies$ **trigonal-planar**, Bindungswinkel exakt **$120^\circ$**.

> [!example] Musterbeispiel 2: Siedepunktvergleich zweier Isomere
> Pentan ($\text{C}_5\text{H}_{12}$, unverzweigt) siedet bei $36\,^\circ\text{C}$, Neopentan (2,2-Dimethylpropan, stark verzweigt, kugelförmig, ebenfalls $\text{C}_5\text{H}_{12}$) siedet bei $9{,}5\,^\circ\text{C}$. Begründe den Unterschied.
>
> **Lösung:**
> - Beide Moleküle sind reine Kohlenwasserstoffe ($\Delta\text{EN}(\text{C}-\text{H}) = 0{,}4$, symmetrisch) und damit **unpolar**. Zwischen den Molekülen wirken ausschliesslich **Van-der-Waals-Kräfte**.
> - Beide haben dieselbe molare Masse und Elektronenzahl.
> - Das langgestreckte, unverzweigte Pentan besitzt jedoch eine **grössere Moleküloberfläche** und kann sich eng an Nachbarmoleküle anlagern $\implies$ grössere Kontaktfläche $\implies$ **stärkere Van-der-Waals-Kräfte** $\implies$ mehr thermische Energie zum Sieden nötig ($36\,^\circ\text{C}$ vs. $9{,}5\,^\circ\text{C}$).

> [!example] Musterbeispiel 3: Dipolprüfung bei $\text{NH}_3$ vs. $\text{BF}_3$
> Vergleiche $\text{NH}_3$ und $\text{BF}_3$ bezüglich Geometrie und Dipoleigenschaft.
>
> **Lösung:**
> - **$\text{BF}_3$:** Bor hat nur 3 Valenzelektronen $\implies$ 3 Bindungspartner, **0 freie Paare** $\implies$ **trigonal-planar** ($120^\circ$). Obwohl die $\text{B}-\text{F}$-Bindungen extrem polar sind ($\Delta\text{EN} = 2{,}0$), heben sich die drei Dipolvektoren symmetrisch auf $\implies$ **kein Dipol**.
> - **$\text{NH}_3$:** Stickstoff hat 5 Valenzelektronen $\implies$ 3 Bindungspartner + **1 freies Elektronenpaar** $\implies$ **trigonal-pyramidal** ($107^\circ$). Die $\text{N}-\text{H}$-Bindungen sind polar ($\Delta\text{EN} = 0{,}9$), und wegen der Pyramidenform fallen die Ladungsschwerpunkte nicht zusammen $\implies$ **permanenter Dipol** (und fähig zu H-Brücken!).

---

## Übungsaufgaben

> [!question] Aufgabe 1: Gitterenergie und Schmelzpunkte
> Ordne die Salze $\text{NaCl}$, $\text{KBr}$ und $\text{CaO}$ nach steigendem Schmelzpunkt und begründe deine Reihenfolge mithilfe des Coulomb-Gesetzes.

> [!success]- Lösung anzeigen
> **Reihenfolge:** $\text{KBr} < \text{NaCl} < \text{CaO}$.
> - $\text{KBr}$ und $\text{NaCl}$ bestehen aus einfach geladenen Ionen ($+1/-1$). Da $\text{K}^+$ und $\text{Br}^-$ deutlich grössere Ionenradien haben als $\text{Na}^+$ und $\text{Cl}^-$, ist der Kernabstand $r$ bei $\text{KBr}$ grösser $\implies$ schwächere Anziehung $\implies$ tieferer Schmelzpunkt ($734\,^\circ\text{C}$ vs. $801\,^\circ\text{C}$).
> - $\text{CaO}$ besteht aus zweifach geladenen Ionen ($\text{Ca}^{2+}/\text{O}^{2-}$). Das Produkt $|q_+ \cdot q_-|$ ist viermal grösser $\implies$ enorm hohe Gitterenergie ($T_S \approx 2572\,^\circ\text{C}$).

> [!question] Aufgabe 2: VSEPR und Dipolcharakter
> Bestimme für folgende Moleküle die Lewis-Formel, die 3D-Geometrie nach VSEPR und ob es sich um einen permanenten Dipol handelt:
> a) $\text{H}_2\text{S}$  b) $\text{HCN}$  c) $\text{CH}_2\text{Cl}_2$  d) $\text{SO}_2$

> [!success]- Lösung anzeigen
> a) **$\text{H}_2\text{S}$:** 2 Bindungspartner + 2 freie Paare am S $\implies$ **gewinkelt**. Da $\Delta\text{EN}(\text{S}-\text{H}) = 0{,}4$, ist es ein sehr schwacher **Dipol** (aber keine H-Brücken!).
> b) **$\text{HCN}$:** $\text{H}-\text{C}\equiv\text{N}|$, 2 Gruppen am C, 0 freie Paare $\implies$ **linear** ($180^\circ$). Asymmetrische Enden ($\text{H}$ vs. stark elektronegatives $\text{N}$) $\implies$ **starker Dipol**.
> c) **$\text{CH}_2\text{Cl}_2$:** 4 Bindungspartner am C $\implies$ **tetraedrisch** ($109{,}5^\circ$). Da zwei H und zwei Cl nicht symmetrisch gegenüberliegen (Tetraeder!), heben sich die Dipole nicht auf $\implies$ **Dipol**!
> d) **$\text{SO}_2$:** 2 O-Partner + 1 freies Paar am S (2 mesomere Grenzstrukturen) $\implies$ **gewinkelt** ($<120^\circ$) $\implies$ **Dipol**.

> [!question] Aufgabe 3: Siedepunkte vergleichen
> Ordne folgende Stoffe nach steigendem Siedepunkt und begründe exakt:
> Methan ($\text{CH}_4$, $16\,\text{g/mol}$), Wasser ($\text{H}_2\text{O}$, $18\,\text{g/mol}$), Ammoniak ($\text{NH}_3$, $17\,\text{g/mol}$), Fluorwasserstoff ($\text{HF}$, $20\,\text{g/mol}$).

> [!success]- Lösung anzeigen
> **Reihenfolge:** $\text{CH}_4$ ($-161\,^\circ\text{C}$) $< \text{NH}_3$ ($-33\,^\circ\text{C}$) $< \text{HF}$ ($+19{,}5\,^\circ\text{C}$) $< \text{H}_2\text{O}$ ($+100\,^\circ\text{C}$).
> - $\text{CH}_4$ ist unpolar $\implies$ nur schwache Van-der-Waals-Kräfte $\implies$ tiefster Siedepunkt.
> - $\text{NH}_3$, $\text{HF}$ und $\text{H}_2\text{O}$ bilden alle H-Brücken. Bei $\text{HF}$ ist die einzelne H-Brücke wegen $\text{EN}(\text{F})=4{,}0$ stärker als bei $\text{NH}_3$ ($\text{EN}(\text{N})=3{,}0$).
> - $\text{H}_2\text{O}$ hat den höchsten Siedepunkt, obwohl $\text{F}$ elektronegativer ist als $\text{O}$: Jedes $\text{H}_2\text{O}$-Molekül hat **2 H-Atome und 2 freie $e^-$-Paare** und kann daher ein dreidimensionales Netzwerk aus **4 H-Brücken** bilden ($\text{HF}$ bildet nur Ketten mit max. 2 H-Brücken pro Molekül).

> [!question] Aufgabe 4: Löslichkeit von Alkoholen in Wasser
> Ethanol ($\text{CH}_3\text{CH}_2\text{OH}$) ist mit Wasser in jedem Verhältnis mischbar, Hexan-1-ol ($\text{CH}_3(\text{CH}_2)_5\text{OH}$) hingegen kaum löslich. Erkläre diesen Befund auf molekularer Ebene.

> [!success]- Lösung anzeigen
> Beide Moleküle besitzen eine polare, hydrophile $\text{-OH}$-Gruppe (kann H-Brücken mit Wasser bilden) und eine unpolare, hydrophobe Kohlenwasserstoffkette.
> - Bei **Ethanol** ist die unpolare Kette kurz (2 C-Atome), sodass die hydrophile $\text{-OH}$-Gruppe überwiegt $\implies$ sehr gut wasserlöslich.
> - Bei **Hexan-1-ol** dominiert die lange unpolare Kette (6 C-Atome); sie stört das H-Brücken-Netzwerk des Wassers zu stark $\implies$ kaum wasserlöslich (aber gut löslich in unpolaren Lösungsmitteln).

---

## Active Recall (Selbsttest)

#flashcards

**Warum leitet festes Kochsalz keinen elektrischen Strom, geschmolzenes oder in Wasser gelöstes Kochsalz aber sehr gut?** :: Im festen Ionengitter sind die Ionen ortsfest fixiert; erst in der Schmelze oder Lösung sind die geladenen Ionen frei beweglich und können Ladung transportieren.
**Warum sind Metalle verformbar, Salzkristalle aber spröde?** :: Im Metall gleiten die Atomrümpfe im flexiblen Elektronengas aneinander vorbei; im Salz führt eine Verschiebung der Ionenschichten dazu, dass gleichnamige Ladungen direkt nebeneinander liegen und sich abstossen (Kristall zerbricht).
**Welche zwei Bedingungen müssen erfüllt sein, damit ein Molekül ein permanenter Dipol ist?** :: 1) Es muss polare Bindungen besitzen ($\Delta\text{EN} \ge 0{,}4$) UND 2) seine 3D-Geometrie muss asymmetrisch sein, sodass die Ladungsschwerpunkte nicht zusammenfallen.
**Warum ist der Bindungswinkel in $\text{H}_2\text{O}$ ($104{,}5^\circ$) kleiner als im idealen Tetraeder ($109{,}5^\circ$)?** :: Die zwei freien Elektronenpaare am Sauerstoff beanspruchen mehr Raum als die zwei bindenden Paare und drücken die $\text{O}-\text{H}$-Bindungen enger zusammen.
**Wann treten Wasserstoffbrückenbindungen auf?** :: Wenn ein H-Atom kovalent an ein stark elektronegatives, kleines Atom ($\text{F}$, $\text{O}$ oder $\text{N}$) gebunden ist und mit einem freien Elektronenpaar eines anderen $\text{F}$-, $\text{O}$- oder $\text{N}$-Atoms wechselwirkt.
**Wie hängen Van-der-Waals-Kräfte von der Molekülstruktur ab?** :: Sie nehmen mit steigender Elektronenzahl (Masse) und grösserer Moleküloberfläche (weniger Verzweigung) zu.
**Warum schwimmt Eis auf flüssigem Wasser?** :: Im Eiskristall bilden die gerichteten Wasserstoffbrücken ein weitmaschiges hexagonales Gitter mit Hohlräumen, wodurch das Volumen grösser und die Dichte geringer ist als in flüssigem Wasser.

---

## Vernetzungen

- **Vorheriges Kapitel:** [[01_Atombau_Orbitalmodell_und_PSE]] (Elektronegativität, Valenzelektronen)
- **Nächstes Kapitel:** [[03_Stoechiometrie_und_Chemische_Reaktionen]]
- **Chemie intern:** [[07_Organische_Chemie_Stoffklassen_und_Reaktionen]] (Hybridisierung, Polarität funktioneller Gruppen), [[08_Biomolekuele_und_Kunststoffe]] (H-Brücken in Proteinen & DNA, hydrophobe Wechselwirkungen in Lipiden/Seifen)
- **Physik:** [[04_Elektrostatik_und_Elektrischer_Strom]] (Coulomb-Gesetz, elektrische Leitfähigkeit)
- **Biologie:** [[01_Zellbiologie_und_Biomembranen]] (amphiphile Phospholipide), [[03_Molekulargenetik_und_Proteinbiosynthese]] (Wasserstoffbrücken in der DNA-Doppelhelix)
- **Geografie:** [[03_Hydrologie_Gletscher_und_Naturgefahren]] (Dichteanomalie des Wassers und Gewässerökologie)
- **Übersicht:** [[00_MOC_Chemie]] | [[04_Vernetzung_Interdisziplinaer]]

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

---

[[03_Stoechiometrie_und_Chemische_Reaktionen|⬅️ Kapitel 3: Stöchiometrie]] | [[00_MOC_Chemie|🧪 MOC Chemie]] | [[00_HOME_Passerelle_2027|🏠 Home]] | [[05_Saeuren_Basen_pH_und_Puffer|Kapitel 5: Säuren, Basen & Puffer ➡️]]

# 4. Reaktionskinetik, Energetik und Chemisches Gleichgewicht

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP12_Chemie_Atombau_Bindungen_und_Gleichgewicht|EP12: Atombau, VSEPR & Gleichgewicht]]
> ![[EP12_Chemie_Atombau_Bindungen_und_Gleichgewicht.mp3]]

> [!abstract] 🖼️ Aktivierungsenergie mit/ohne Katalysator & Reaktionsenthalpie ΔH
> ![[Grafik_Chemie_Katalysator_Bohr.png]]

> [!tip] GIBB Technische BM (TALS) Kontext
> Aus der Physik kennst du Energieerhaltung, Wärmeenergie und Temperatur. In der Chemie kommen drei zentrale Fragen hinzu, die streng voneinander getrennt werden müssen:
> 1. **Energetik / Thermodynamik:** *Läuft eine Reaktion freiwillig ab und setzt sie Energie frei?* ($\Delta H, \Delta S, \Delta G$)
> 2. **Kinetik:** *Wie schnell läuft sie ab?* (Aktivierungsenergie $E_A$, Katalysator)
> 3. **Chemisches Gleichgewicht:** *Wie weit läuft eine umkehrbare Reaktion ab?* (Massenwirkungsgesetz $K_c$, Prinzip von Le Chatelier).
> Diese drei Konzepte sind **hochgradig prüfungsrelevant** (inklusive Haber-Bosch-Verfahren) und bilden das direkte Fundament für die Kapitel Säure-Base und Elektrochemie.

## Lernziele (SMK-Richtlinien)
- [ ] Exotherme ($\Delta H < 0$) und endotherme ($\Delta H > 0$) Reaktionen definieren, in Energiediagrammen darstellen und Reaktionsenthalpien $\Delta_R H^0$ mithilfe des Satzes von Hess aus Standardbildungsenthalpien $\Delta_f H^0$ berechnen.
- [ ] Die Entropie $S$ (Mass für Unordnung/Wahrscheinlichkeit) qualitativ beurteilen und mittels der Gibbs-Helmholtz-Gleichung ($\Delta G = \Delta H - T\Delta S$) entscheiden, ob eine Reaktion exergonisch (freiwillig) oder endergonisch ist.
- [ ] Die Stosstheorie, den Begriff der Aktivierungsenergie $E_A$ und die Wirkungsweise von Katalysatoren (Senkung von $E_A$ ohne Änderung von $\Delta H$ und Gleichgewichtslage) erklären.
- [ ] Die Einflussfaktoren auf die Reaktionsgeschwindigkeit (Konzentration, Temperatur / RGT-Regel, Zerteilungsgrad, Katalysator) begründen.
- [ ] Das dynamische chemische Gleichgewicht erklären, das Massenwirkungsgesetz (MWG, $K_c$) aufstellen und Gleichgewichtskonzentrationen berechnen.
- [ ] Mithilfe des Prinzips von Le Chatelier vorhersagen, wie sich Konzentrations-, Druck- und Temperaturänderungen auf ein Gleichgewicht (z. B. Haber-Bosch-Verfahren) auswirken.

---

## 4.1 Chemische Energetik (Thermodynamik)

### Reaktionsenthalpie $\Delta_R H$ und Satz von Hess
Die **Enthalpie $H$** ist der Wärmeinhalt eines Systems bei konstantem Druck. Die **Reaktionsenthalpie** $\Delta_R H = H_{\text{Produkte}} - H_{\text{Edukte}}$ (in $\text{kJ}\,\text{mol}^{-1}$) gibt an, wie viel Wärme bei der Reaktion umgesetzt wird:
- **Exotherm ($\Delta_R H < 0$):** System gibt Wärme an die Umgebung ab (Umgebung wird wärmer); Produkte sind energieärmer als Edukte.
- **Endotherm ($\Delta_R H > 0$):** System nimmt Wärme aus der Umgebung auf (Umgebung kühlt ab); Produkte sind energiereicher als Edukte.

> [!info] Satz von Hess (Wegunabhängigkeit der Reaktionsenthalpie)
> Die Reaktionsenthalpie $\Delta_R H$ hängt **nur vom Anfangszustand (Edukte) und Endzustand (Produkte)** ab, nicht vom Reaktionsweg oder von Zwischenstufen.
> Berechnung aus tabellierten **Standardbildungsenthalpien** $\Delta_f H^0$ (Bildung von $1\,\text{mol}$ Verbindung aus den Elementen im stabilsten Zustand bei $25\,^\circ\text{C}$, $101{,}3\,\text{kPa}$; für reine Elemente in ihrer stabilsten Form gilt $\Delta_f H^0 = 0$!):
> $$\Delta_R H^0 = \sum \nu_i \cdot \Delta_f H^0(\text{Produkte}) - \sum \nu_j \cdot \Delta_f H^0(\text{Edukte})$$
> *(Merksatz: «Produkte minus Edukte» – und die stöchiometrischen Koeffizienten $\nu$ nicht vergessen!)*

### Entropie $\Delta S$ und Freie Enthalpie (Gibbs-Energie) $\Delta G$
Warum laufen manche endotherme Prozesse (z. B. Schmelzen von Eis bei $20\,^\circ\text{C}$ oder Lösen von Ammoniumnitrat in Wasser) trotzdem freiwillig ab? Weil es neben dem Streben nach Energieminimum ($\Delta H < 0$) eine zweite Triebkraft gibt: das Streben nach maximaler **Entropie $S$** (Unordnung / Anzahl möglicher Verteilungszustände, Einheit $\text{J}\,\text{mol}^{-1}\,\text{K}^{-1}$).
- **$\Delta_R S > 0$ (Entropie nimmt zu):** Übergang fest $\to$ flüssig $\to$ gasförmig; Zunahme der Anzahl Gasmoleküle bei einer Reaktion; Lösen eines Salzes.
- **$\Delta_R S < 0$ (Entropie nimmt ab):** Kondensation/Gefrieren; Abnahme der Anzahl Gasmoleküle (z. B. $\text{N}_2 + 3\,\text{H}_2 \to 2\,\text{NH}_3$: $4\,\text{mol Gas} \to 2\,\text{mol Gas}$).

Beide Triebkräfte vereint die **Gibbs-Helmholtz-Gleichung**:
$$\Delta_R G = \Delta_R H - T \cdot \Delta_R S$$
- **$\Delta_R G < 0$ (exergonisch):** Reaktion läuft bei dieser Temperatur **freiwillig (spontan)** ab.
- **$\Delta_R G > 0$ (endergonisch):** Reaktion läuft **nicht** freiwillig ab (Rückreaktion ist freiwillig).
- **$\Delta_R G = 0$:** System befindet sich im **chemischen Gleichgewicht**.

| $\Delta H$ | $\Delta S$ | $\Delta G = \Delta H - T\Delta S$ | Freiwilligkeit der Reaktion |
| :---: | :---: | :---: | :--- |
| $-$ (exotherm) | $+$ (Unordnung steigt) | immer $-$ | **Bei jeder Temperatur freiwillig** (z. B. Verbrennung von Benzin) |
| $+$ (endotherm) | $-$ (Unordnung sinkt) | immer $+$ | **Bei keiner Temperatur freiwillig** (z. B. Photosynthese braucht Lichtenergie) |
| $-$ (exotherm) | $-$ (Unordnung sinkt) | $-$ bei tiefem $T$ | **Freiwillig bei tiefen Temperaturen** (z. B. Gefrieren von Wasser, Haber-Bosch) |
| $+$ (endotherm) | $+$ (Unordnung steigt) | $-$ bei hohem $T$ | **Freiwillig bei hohen Temperaturen** (z. B. Kalkbrennen $\text{CaCO}_3 \to \text{CaO} + \text{CO}_2$) |

> [!warning] Häufige Prüfungsfehler bei $\Delta G = \Delta H - T\Delta S$
> **Einheitenfalle!** $\Delta H$ ist in Tabellen fast immer in **$\text{kJ}\,\text{mol}^{-1}$** angegeben, $\Delta S$ jedoch in **$\text{J}\,\text{mol}^{-1}\,\text{K}^{-1}$**! Du musst $\Delta S$ zwingend durch $1000$ teilen (in $\text{kJ}\,\text{mol}^{-1}\,\text{K}^{-1}$), bevor du $\Delta G$ berechnest – sonst liegt dein Ergebnis um Faktor 1000 daneben!

---

## 4.2 Reaktionskinetik (Geschwindigkeit und Katalyse)

Die **Reaktionsgeschwindigkeit $v$** beschreibt die Konzentrationsänderung eines Stoffes pro Zeiteinheit:
$$v = -\frac{\Delta c(\text{Edukt})}{\Delta t} = +\frac{\Delta c(\text{Produkt})}{\Delta t} \quad \left[\text{mol}\,\text{L}^{-1}\,\text{s}^{-1}\right]$$

### Stosstheorie und Aktivierungsenergie $E_A$
Nach der **Stosstheorie** reagieren zwei Teilchen nur dann miteinander, wenn sie:
1. zusammenstossen,
2. die richtige räumliche Orientierung haben und
3. eine Mindestenergie besitzen, um bestehende Bindungen zu schwächen: die **Aktivierungsenergie $E_A$**.

Eine stark exotherme Reaktion (z. B. Knallgas $2\,\text{H}_2 + \text{O}_2 \to 2\,\text{H}_2\text{O}$) läuft bei Raumtemperatur nicht ab, weil sie **kinetisch gehemmt** ist ($E_A$ ist zu hoch; erst ein Funke liefert $E_A$).

### Vier Einflussfaktoren auf die Reaktionsgeschwindigkeit
1. **Konzentration (bei Gasen: Druck):** Höhere Konzentration $\implies$ mehr Teilchen pro Volumen $\implies$ höhere Stossfrequenz $\implies$ höhere Geschwindigkeit.
2. **Zerteilungsgrad (bei Feststoffen):** Grössere Oberfläche (Pulver statt Block) $\implies$ mehr Kontaktfläche $\implies$ schnellere Reaktion (Staubexplosion!).
3. **Temperatur:** Höhere Temperatur $\implies$ Teilchen bewegen sich schneller UND der Anteil an Teilchen mit Energie $\ge E_A$ steigt exponentiell (Maxwell-Boltzmann-Verteilung). **RGT-Regel** (*Reaktionsgeschwindigkeit-Temperatur-Regel*): Eine Temperaturerhöhung um $10\,\text{K}$ erhöht die Reaktionsgeschwindigkeit um den Faktor $2$ bis $4$.
4. **Katalysator:** Ein Stoff, der die Reaktionsgeschwindigkeit erhöht, indem er einen **alternativen Reaktionsweg mit tieferer Aktivierungsenergie $E_A$** ermöglicht, und am Ende unverbraucht aus der Reaktion hervorgeht.
   - **Wichtig:** Ein Katalysator verändert **weder $\Delta_R H$ noch $\Delta_R G$ noch die Lage des chemischen Gleichgewichts**! Er sorgt nur dafür, dass das Gleichgewicht *schneller* erreicht wird (er beschleunigt Hin- und Rückreaktion im selben Verhältnis).

```mermaid
flowchart LR
    E["Edukte"] -->|"Ohne Kat: hohe EA"| U1["Uebergangszustand (hohe Energie)"]
    U1 --> P["Produkte (Delta H bleibt identisch!)"]
    E -->|"Mit Katalysator: tiefe EA"| U2["Alternativer Uebergangszustand (tiefe Energie)"]
    U2 --> P
```

---

## 4.3 Chemisches Gleichgewicht, MWG und Prinzip von Le Chatelier

Viele chemische Reaktionen sind **umkehrbar (reversibel)**: $\text{A} + \text{B} \rightleftharpoons \text{C} + \text{D}$.
Zu Beginn läuft nur die Hinreaktion schnell ab ($v_{\text{hin}}$ gross, $v_{\text{rück}} = 0$). Mit zunehmender Produktkonzentration wird die Rückreaktion schneller und die Hinreaktion langsamer.

> [!info] Dynamisches chemisches Gleichgewicht und Massenwirkungsgesetz (MWG)
> Im **chemischen Gleichgewicht** gilt:
> $$v_{\text{hin}} = v_{\text{rück}} > 0$$
> Die makroskopischen Konzentrationen bleiben **konstant** (aber nicht unbedingt gleich gross!), während auf Teilchenebene Hin- und Rückreaktion mit gleicher Geschwindigkeit weiterlaufen (dynamisch).
>
> Für die allgemeine homogene Reaktion $a\,\text{A} + b\,\text{B} \rightleftharpoons c\,\text{C} + d\,\text{D}$ gilt das **Massenwirkungsgesetz (MWG)**:
> $$K_c = \frac{c(\text{C})^c \cdot c(\text{D})^d}{c(\text{A})^a \cdot c(\text{B})^b}$$
> - **Produkte im Zähler, Edukte im Nenner**, jeweils potenziert mit dem stöchiometrischen Koeffizienten!
> - **Feststoffe $(s)$ und reine Flüssigkeiten $(l)$** (wie $\text{H}_2\text{O}$ als Lösungsmittel) haben eine konstante Konzentration und werden **NICHT** ins MWG aufgenommen!
> - $K_c$ hängt **ausschliesslich von der Temperatur** ab!
> - **Interpretation von $K_c$:**
>   - $K_c \gg 1$: Gleichgewicht liegt weit auf der **Produktseite**.
>   - $K_c \ll 1$: Gleichgewicht liegt weit auf der **Eduktseite**.
>   - $K_c \approx 1$: Edukte und Produkte liegen in vergleichbaren Mengen vor.

### Prinzip von Le Chatelier (Prinzip des kleinsten Zwangs)
> *«Übt man auf ein im Gleichgewicht befindliches System einen äusseren Zwang aus (Änderung von Konzentration, Druck oder Temperatur), so verschiebt sich das Gleichgewicht so, dass es dem Zwang ausweicht.»*

| Äusserer Zwang | Ausweichreaktion des Systems | Auswirkung auf $K_c$ |
| :--- | :--- | :---: |
| **Konzentration eines Edukts erhöhen** (oder Produkt entfernen) | Verschiebung nach **rechts** (mehr Produkte werden gebildet) | $K_c$ bleibt **konstant** |
| **Druck erhöhen** (Volumen verkleinern, nur bei Gasen!) | Verschiebung auf die Seite mit der **kleineren Anzahl Gasmoleküle** ($\sum \nu_{\text{Gas}}$ kleiner) | $K_c$ bleibt **konstant** |
| **Temperatur erhöhen** (Wärme zuführen) | Verschiebung in Richtung der **endothermen** Reaktion (Wärme wird verbraucht) | **$K_c$ ändert sich!** |
| **Temperatur senken** (Wärme entziehen) | Verschiebung in Richtung der **exothermen** Reaktion (Wärme wird nachgeliefert) | **$K_c$ ändert sich!** |
| **Katalysator zugeben** | **Keine Verschiebung!** Gleichgewicht wird lediglich schneller erreicht. | $K_c$ bleibt **konstant** |

### Paradebeispiel: Das Haber-Bosch-Verfahren (Ammoniaksynthese)
$$\text{N}_2\,(g) + 3\,\text{H}_2\,(g) \rightleftharpoons 2\,\text{NH}_3\,(g) \qquad \Delta_R H^0 = -92\,\text{kJ}\,\text{mol}^{-1} \text{ (exotherm)}$$
- **Druck:** Links $4\,\text{mol Gas}$, rechts $2\,\text{mol Gas}$ $\implies$ **Hoher Druck** ($200\text{–}300\,\text{bar}$) verschiebt das Gleichgewicht nach rechts (höhere Ausbeute) UND erhöht die Reaktionsgeschwindigkeit.
- **Temperatur (Kompromiss!):** Weil die Hinreaktion **exotherm** ist, wäre nach Le Chatelier eine *tiefe* Temperatur optimal für hohe Ausbeute. Bei tiefer Temperatur ist die Reaktion aber wegen der starken $\text{N}\equiv\text{N}$-Dreifachbindung viel zu **langsam** (Kinetik!). Daher wählt man einen Kompromiss von **$450\text{–}500\,^\circ\text{C}$** in Kombination mit einem **Eisen-Katalysator** ($\alpha\text{-Fe}$).
- **Konzentration:** Gebildetes $\text{NH}_3$ wird durch Abkühlen laufend verflüssigt und **entfernt**, sodass das Gleichgewicht permanent nach rechts nachgezogen wird.

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Satz von Hess und Gibbs-Energie (Kalkbrennen)
> Für das Kalkbrennen $\text{CaCO}_3\,(s) \longrightarrow \text{CaO}\,(s) + \text{CO}_2\,(g)$ sind gegeben:
> $\Delta_f H^0(\text{CaCO}_3) = -1207\,\text{kJ}\,\text{mol}^{-1}$, $\Delta_f H^0(\text{CaO}) = -635\,\text{kJ}\,\text{mol}^{-1}$, $\Delta_f H^0(\text{CO}_2) = -394\,\text{kJ}\,\text{mol}^{-1}$ sowie $\Delta_R S^0 = +160\,\text{J}\,\text{mol}^{-1}\,\text{K}^{-1}$.
> a) Berechne $\Delta_R H^0$.
> b) Ab welcher Temperatur (in $^\circ\text{C}$) läuft die Reaktion freiwillig ab?
>
> **Lösung:**
> a) **Satz von Hess (Produkte minus Edukte):**
>    $$\Delta_R H^0 = \left[(-635) + (-394)\right] - (-1207) = -1029 + 1207 = \mathbf{+178\,\text{kJ}\,\text{mol}^{-1}} \text{ (endotherm)}$$
> b) **Kipptemperatur** ($\Delta_R G = 0$, Achtung Einheit von $\Delta_R S^0 = +0{,}160\,\text{kJ}\,\text{mol}^{-1}\,\text{K}^{-1}$!):
>    $$0 = \Delta_R H^0 - T \cdot \Delta_R S^0 \implies T = \frac{\Delta_R H^0}{\Delta_R S^0} = \frac{178\,\text{kJ}\,\text{mol}^{-1}}{0{,}160\,\text{kJ}\,\text{mol}^{-1}\,\text{K}^{-1}} = 1112{,}5\,\text{K}$$
>    In Grad Celsius: $\vartheta = 1112{,}5 - 273{,}15 = \mathbf{839\,^\circ\text{C}}$.
>    Da $\Delta_R H > 0$ und $\Delta_R S > 0$, läuft das Kalkbrennen **oberhalb von $839\,^\circ\text{C}$** freiwillig ab.

> [!example] Musterbeispiel 2: Gleichgewichtskonzentrationen mit dem MWG (ICE-Tabelle)
> Für die Esterbildung $\text{Essigsäure (S)} + \text{Ethanol (A)} \rightleftharpoons \text{Ester (E)} + \text{Wasser (W)}$ beträgt $K_c = 4{,}0$.
> In einem $1\,\text{L}$-Gefäss werden je $1{,}00\,\text{mol}$ Essigsäure und $1{,}00\,\text{mol}$ Ethanol gemischt. Berechne alle Konzentrationen im Gleichgewicht.
>
> **Lösung:**
> *(Hinweis: Hier ist Wasser ein Reaktionsprodukt im homogenen organischen Gemisch, nicht das überschüssige Lösungsmittel – daher steht $c(\text{W})$ im MWG!)*
>
> | Stoff | Anfang ($c_0$) | Änderung ($\Delta c$) | Gleichgewicht ($c_{\text{GG}}$) |
> | :--- | :---: | :---: | :---: |
> | $\text{S}$ | $1{,}00$ | $-x$ | $1{,}00 - x$ |
> | $\text{A}$ | $1{,}00$ | $-x$ | $1{,}00 - x$ |
> | $\text{E}$ | $0$ | $+x$ | $x$ |
> | $\text{W}$ | $0$ | $+x$ | $x$ |
>
> Einsetzen ins MWG:
> $$K_c = \frac{c(\text{E}) \cdot c(\text{W})}{c(\text{S}) \cdot c(\text{A})} \implies 4{,}0 = \frac{x \cdot x}{(1{,}00 - x)^2} = \left(\frac{x}{1{,}00 - x}\right)^2$$
> Wurzel ziehen (positive Lösung, da $0 < x < 1$):
> $$2{,}0 = \frac{x}{1{,}00 - x} \implies 2{,}0 - 2{,}0x = x \implies 3{,}0x = 2{,}0 \implies x = \mathbf{0{,}667\,\text{mol}\,\text{L}^{-1}}$$
> Im Gleichgewicht gilt: $c(\text{E}) = c(\text{W}) = \mathbf{0{,}67\,\text{mol}\,\text{L}^{-1}}$ und $c(\text{S}) = c(\text{A}) = \mathbf{0{,}33\,\text{mol}\,\text{L}^{-1}}$ (67 % Ausbeute).

---

## Übungsaufgaben

> [!question] Aufgabe 1: Verbrennungsenthalpie von Methan
> Berechne die Standardreaktionsenthalpie $\Delta_R H^0$ für die vollständige Verbrennung von $1\,\text{mol}$ Methan ($\text{CH}_4\,(g) + 2\,\text{O}_2\,(g) \to \text{CO}_2\,(g) + 2\,\text{H}_2\text{O}\,(l)$).
> Gegeben: $\Delta_f H^0(\text{CH}_4) = -75\,\text{kJ}\,\text{mol}^{-1}$, $\Delta_f H^0(\text{CO}_2) = -394\,\text{kJ}\,\text{mol}^{-1}$, $\Delta_f H^0(\text{H}_2\text{O}\,(l)) = -286\,\text{kJ}\,\text{mol}^{-1}$.

> [!success]- Lösung anzeigen
> $\Delta_f H^0(\text{O}_2) = 0$ (Element im Standardzustand).
> $$\Delta_R H^0 = \left[1\cdot(-394) + 2\cdot(-286)\right] - \left[1\cdot(-75) + 2\cdot 0\right] = (-394 - 572) + 75 = \mathbf{-891\,\text{kJ}\,\text{mol}^{-1}}$$
> Die Verbrennung ist stark exotherm.

> [!question] Aufgabe 2: Le Chatelier beim Boudouard-Gleichgewicht
> Gegeben ist das endotherme Gleichgewicht: $\text{C}\,(s) + \text{CO}_2\,(g) \rightleftharpoons 2\,\text{CO}\,(g)$ ($\Delta_R H^0 = +172\,\text{kJ}\,\text{mol}^{-1}$).
> a) Formuliere das Massenwirkungsgesetz $K_c$.
> b) Wie verschiebt sich das Gleichgewicht bei: (1) Temperaturerhöhung, (2) Druckerhöhung, (3) Zugabe von weiterem festem Kohlenstoff $\text{C}\,(s)$?

> [!success]- Lösung anzeigen
> a) Fester Kohlenstoff $\text{C}\,(s)$ steht **nicht** im MWG: $K_c = \dfrac{c(\text{CO})^2}{c(\text{CO}_2)}$.
> b)
>    - (1) **Temperaturerhöhung:** Verschiebung nach **rechts** (endotherme Richtung wird bevorzugt $\implies$ mehr $\text{CO}$).
>    - (2) **Druckerhöhung:** Links $1\,\text{mol Gas}$, rechts $2\,\text{mol Gas}$ $\implies$ Verschiebung nach **links** (weniger Gasmoleküle $\implies$ mehr $\text{CO}_2$).
>    - (3) **Zugabe von $\text{C}\,(s)$:** **Keine Verschiebung**, da Feststoffe keinen Einfluss auf die Gleichgewichtslage haben (solange überhaupt noch etwas $\text{C}$ vorhanden ist).

> [!question] Aufgabe 3: Berechnung von $K_c$
> Für die Reaktion $\text{H}_2\,(g) + \text{I}_2\,(g) \rightleftharpoons 2\,\text{HI}\,(g)$ wurden in einem $2{,}0\,\text{L}$-Gefäss zu Beginn $1{,}0\,\text{mol}$ $\text{H}_2$ und $1{,}0\,\text{mol}$ $\text{I}_2$ vorgelegt. Im Gleichgewicht misst man $1{,}6\,\text{mol}$ $\text{HI}$. Berechne $K_c$.

> [!success]- Lösung anzeigen
> - Anfangskonzentrationen (durch $2{,}0\,\text{L}$ teilen!): $c_0(\text{H}_2) = 0{,}50\,\text{mol}\,\text{L}^{-1}$, $c_0(\text{I}_2) = 0{,}50\,\text{mol}\,\text{L}^{-1}$.
> - Gleichgewichtskonzentration $\text{HI}$: $c(\text{HI}) = \dfrac{1{,}6\,\text{mol}}{2{,}0\,\text{L}} = 0{,}80\,\text{mol}\,\text{L}^{-1}$.
> - Laut Stöchiometrie ($1:1:2$) wurden je $\dfrac{0{,}80}{2} = 0{,}40\,\text{mol}\,\text{L}^{-1}$ von $\text{H}_2$ und $\text{I}_2$ verbraucht.
> - Verbleibend im GG: $c(\text{H}_2) = c(\text{I}_2) = 0{,}50 - 0{,}40 = 0{,}10\,\text{mol}\,\text{L}^{-1}$.
> - $K_c = \dfrac{c(\text{HI})^2}{c(\text{H}_2)\cdot c(\text{I}_2)} = \dfrac{0{,}80^2}{0{,}10 \cdot 0{,}10} = \dfrac{0{,}64}{0{,}01} = \mathbf{64}$.

> [!question] Aufgabe 4: Kinetik vs. Thermodynamik
> Ein Schüler behauptet: «Wenn ich beim Haber-Bosch-Verfahren einen besseren Katalysator verwende, erhöht sich die maximale Ammoniakausbeute im Gleichgewicht.» Nimm fachlich Stellung.

> [!success]- Lösung anzeigen
> **Falsch.** Ein Katalysator senkt die Aktivierungsenergie $E_A$ für Hin- und Rückreaktion um exakt denselben Betrag. Er erhöht daher beide Geschwindigkeiten im gleichen Verhältnis und **verändert die Gleichgewichtskonstante $K_c$ und die maximale Ausbeute nicht**. Er ermöglicht jedoch, bei etwas tieferer Temperatur (die thermodynamisch günstiger ist) noch wirtschaftlich schnell genug zu produzieren.

---

## Active Recall (Selbsttest)

#flashcards

**Welches Vorzeichen hat $\Delta_R H$ bei einer exothermen Reaktion, und wie liegen Edukte und Produkte im Energiediagramm?** :: $\Delta_R H < 0$; die Produkte liegen energetisch tiefer als die Edukte.
**Welchen Wert hat $\Delta_f H^0$ für $\text{O}_2\,(g)$, $\text{Fe}\,(s)$ und $\text{C}\text{ (Graphit)}$?** :: Exakt $0\,\text{kJ}\,\text{mol}^{-1}$ (Definition für Elemente in ihrem stabilsten Standardzustand).
**Wann ist eine Reaktion bei jeder Temperatur freiwillig?** :: Wenn sie exotherm ist ($\Delta H < 0$) und die Entropie zunimmt ($\Delta S > 0$), denn dann ist $\Delta G = \Delta H - T\Delta S$ immer negativ.
**Warum ändert eine Konzentrations- oder Druckänderung die Gleichgewichtskonstante $K_c$ nicht?** :: $K_c$ ist eine rein temperaturabhängige Konstante; das System verschiebt lediglich die Einzelkonzentrationen so, dass der Quotient $K_c$ wieder exakt denselben Wert annimmt.
**Warum werden Feststoffe im Massenwirkungsgesetz weggelassen?** :: Weil ein reiner Feststoff eine konstante Dichte und damit eine konstante Stoffmengenkonzentration besitzt, die bereits in die Konstante $K_c$ einbezogen ist.
**Was besagt die RGT-Regel?** :: Eine Temperaturerhöhung um $10\,\text{K}$ erhöht die Reaktionsgeschwindigkeit (bei vielen Reaktionen nahe Raumtemperatur) um etwa das 2- bis 4-Fache.

---

## Vernetzungen

- **Vorheriges Kapitel:** [[03_Stoechiometrie_und_Chemische_Reaktionen]]
- **Nächstes Kapitel:** [[05_Saeuren_Basen_pH_und_Puffer]] (direkte Anwendung des MWG auf $K_W$, $K_S$, $K_B$!)
- **Physik:** [[03_Thermodynamik_und_Waermelehre]] (Hauptsätze der Thermodynamik, Entropie, Maxwell-Boltzmann-Verteilung)
- **Biologie:** [[02_Enzyme_und_Stoffwechsel_Atmung_Photosynthese]] (Enzyme als Biokatalysatoren, Senkung von $E_A$, exergonische/endergonische Reaktionen, ATP-Kopplung)
- **Mathematik:** [[01_Algebra_Gleichungen_und_Grundlagen]] (Quadratische Gleichungen im MWG)
- **Übersicht:** [[00_MOC_Chemie]] | [[04_Vernetzung_Interdisziplinaer]]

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

---

[[06_Redoxreaktionen_und_Elektrochemie|⬅️ Kapitel 6: Redox & Elektrochemie]] | [[00_MOC_Chemie|🧪 MOC Chemie]] | [[00_HOME_Passerelle_2027|🏠 Home]] | [[08_Biomolekuele_und_Kunststoffe|Kapitel 8: Biomoleküle & Kunststoffe ➡️]]

# 7. Organische Chemie: Stoffklassen, Isomerie und Reaktionen

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP13_Chemie_Saeure_Base_Redox_und_Organik|EP13: Säure-Base, Redox & Organik]]
> ![[EP13_Chemie_Saeure_Base_Redox_und_Organik.mp3]]

> [!abstract] 🖼️ Die 6 wichtigsten funktionellen Gruppen der Organischen Chemie
> ![[Grafik_Chemie_Redox_Organik.png]]

> [!tip] GIBB Technische BM (TALS) Kontext
> Die Organische Chemie ist für TALS-Absolventen fast vollständig **Neuland (BM-Gap: sehr hoch)**, aber extrem logisch und systematisch aufgebaut! Wenn du einmal die **Hybridisierung des Kohlenstoffs**, die **IUPAC-Nomenklatur**, die **10 wichtigsten funktionellen Gruppen** und die **5 zentralen Reaktionstypen** ($S_R$, $A_E$, Eliminierung, Veresterung/Verseifung, Alkoholoxidation) verinnerlicht hast, kannst du sehr zuverlässig Punkte sammeln – und verstehst gleichzeitig Kapitel 8 (Biomoleküle & Kunststoffe) mühelos.

## Lernziele (SMK-Richtlinien)
- [ ] Die Sonderstellung des Kohlenstoffs (Vierbindigkeit, Ketten-/Ringbildung, Mehrfachbindungen) und die Hybridisierung ($sp^3, sp^2, sp$) mit zugehörigen Geometrien und Bindungswinkeln erklären.
- [ ] Organische Moleküle nach der IUPAC-Nomenklatur benennen und aus IUPAC-Namen korrekte Skelett- und Strukturformeln zeichnen.
- [ ] Konstitutionsisomerie und Stereoisomerie (Cis-Trans-Isomerie sowie Enantiomere/Chiralität an asymmetrischen C-Atomen) unterscheiden und erkennen.
- [ ] Die wichtigsten Kohlenwasserstoffe (Alkane, Alkene, Alkine, Aromaten/Benzol) und funktionellen Gruppen (Halogenalkane, prim./sek./tert. Alkohole, Ether, Aldehyde, Ketone, Carbonsäuren, Ester, Amine, Amide) erkennen und ihre physikalischen Eigenschaften (Siedepunkt, Löslichkeit) begründen.
- [ ] Die zentralen organischen Reaktionstypen formulieren und mechanistisch erklären: Radikalische Substitution ($S_R$), Elektrophile Addition ($A_E$, inkl. Bromwasser-Nachweis und Markovnikov-Regel), Eliminierung, Veresterung/Verseifung sowie stufenweise Oxidation primärer/sekundärer/tertiärer Alkohole.

---

## 7.1 Sonderstellung des Kohlenstoffs und Hybridisierung

Kohlenstoff ($\text{C}$, 4. Hauptgruppe, 4 Valenzelektronen) bildet bis zu **4 kovalente Bindungen**, kann lange, stabile $\text{C}-\text{C}$-Ketten, Verzweigungen, Ringe sowie Doppel- und Dreifachbindungen eingehen.

Um die symmetrische räumliche Anordnung der Bindungen zu erklären, mischt (hybridisiert) das C-Atom sein $2s$-Orbital mit einem, zwei oder allen drei $2p$-Orbitalen:

| Hybridisierung | Bindungstyp am C | Anzahl $\sigma$- / $\pi$-Bindungen | Geometrie & Winkel | Drehbarkeit | Beispiel |
| :---: | :--- | :---: | :--- | :---: | :--- |
| **$sp^3$** | 4 Einfachbindungen | $4\,\sigma$, $0\,\pi$ | Tetraedrisch ($109{,}5^\circ$) | **Frei drehbar** | Methan ($\text{CH}_4$), Ethan |
| **$sp^2$** | 1 Doppel-, 2 Einfachbindungen | $3\,\sigma$, $1\,\pi$ | Trigonal-planar ($120^\circ$) | **Nicht drehbar!** ($\pi$-Bindung starr) | Ethen ($\text{C}_2\text{H}_4$), Benzol, Carbonyl-C |
| **$sp$** | 1 Dreifach-, 1 Einfachbindung (oder 2 Doppelb.) | $2\,\sigma$, $2\,\pi$ | Linear ($180^\circ$) | Starr | Ethin ($\text{C}_2\text{H}_2$), $\text{CO}_2$ |

---

## 7.2 IUPAC-Nomenklatur und Isomerie

### Stammnamen der unverzweigten Alkane ($\text{C}_n\text{H}_{2n+2}$)
1: **Meth-**, 2: **Eth-**, 3: **Prop-**, 4: **But-**, 5: **Pent-**, 6: **Hex-**, 7: **Hept-**, 8: **Oct-**, 9: **Non-**, 10: **Dec-**.

**IUPAC-Regeln Schritt für Schritt:**
1. **Längste C-Kette** suchen, die die ranghöchste funktionelle Gruppe (bzw. Mehrfachbindung) enthält $\to$ **Stammname**.
2. **Nummerieren**, sodass die ranghöchste funktionelle Gruppe (sonst Doppel-/Dreifachbindung, sonst Seitenketten) die **kleinstmögliche Nummer (Lokant)** erhält.
3. **Seitenketten (Alkylreste:** Methyl-, Ethyl-, Propyl-) mit Positionsnummer und ggf. Vorsilbe (di-, tri-, tetra-) in **alphabetischer Reihenfolge** (ohne Vorsilben!) voranstellen.
4. **Endung (Suffix)** für die ranghöchste funktionelle Gruppe anhängen (z. B. *-ol*, *-al*, *-on*, *-säure*).

### Systematik der Isomerie
**Isomere** sind Verbindungen mit **identischer Summenformel**, aber unterschiedlichem Aufbau und daher unterschiedlichen Eigenschaften.

```mermaid
flowchart TD
    Iso["Isomerie (gleiche Summenformel)"] --> Konst["Konstitutionsisomerie (unterschiedliche Verknuepfung der Atome)"]
    Iso --> Stereo["Stereoisomerie (gleiche Verknuepfung, andere 3D-Anordnung)"]
    Stereo --> Cis["Cis-Trans-Isomerie (Diastereomere an starrer C=C-Doppelbindung oder Ring)"]
    Stereo --> Enant["Enantiomerie / Chiralitaet (Bild und Spiegelbild nicht deckungsgleich)"]
```

- **Konstitutionsisomerie:** z. B. Butan vs. 2-Methylpropan (beide $\text{C}_4\text{H}_{10}$); oder Ethanol ($\text{CH}_3\text{CH}_2\text{OH}$) vs. Dimethylether ($\text{CH}_3\text{OCH}_3$, beide $\text{C}_2\text{H}_6\text{O}$).
- **Cis-Trans-Isomerie (E/Z):** Tritt an $\text{C}=\text{C}$-Doppelbindungen auf, weil die $\pi$-Bindung nicht frei drehbar ist, **sofern an beiden C-Atomen der Doppelbindung je zwei unterschiedliche Substituenten sitzen** (z. B. *cis*-But-2-en vs. *trans*-But-2-en).
- **Chiralität / Enantiomere:** Besitzt ein $sp^3$-C-Atom **vier verschiedene Substituenten**, nennt man es ein **Chiralitätszentrum (asymmetrisches C-Atom, $\text{C}^*$)**. Es existieren zwei spiegelbildliche Moleküle (**Enantiomere**, wie linke und rechte Hand), die sich physikalisch nur in der **Drehrichtung von linear polarisiertem Licht** unterscheiden (optische Aktivität), biologisch aber völlig unterschiedlich wirken können (Schlüssel-Schloss-Prinzip an Enzymen/Rezeptoren!). Ein $1:1$-Gemisch heisst **Racemat** (optisch inaktiv).

---

## 7.3 Kohlenwasserstoffe und Funktionelle Gruppen

### Kohlenwasserstoffe (nur C und H, alle unpolar & wasserunlöslich)
- **Alkane ($\text{C}_n\text{H}_{2n+2}$, gesättigt):** Nur $\text{C}-\text{C}$-Einfachbindungen, reaktionsträge (brennen zu $\text{CO}_2 + \text{H}_2\text{O}$, reagieren mit Halogenen unter UV-Licht).
- **Alkene ($\text{C}_n\text{H}_{2n}$, ungesättigt):** Mindestens eine $\text{C}=\text{C}$-Doppelbindung, reaktiv (Addition!).
- **Alkine ($\text{C}_n\text{H}_{2n-2}$, ungesättigt):** Mindestens eine $\text{C}\equiv\text{C}$-Dreifachbindung.
- **Aromaten (z. B. Benzol $\text{C}_6\text{H}_6$):** Planar-sechsgliedriger Ring mit $6$ **delokalisierten $\pi$-Elektronen** (Mesomeriestabilisierung!). Trotz formal drei Doppelbindungen geht Benzol **keine** Addition mit Bromwasser ein, sondern bevorzugt **elektrophile Substitutionen**, um das stabile aromatische System zu erhalten.

### Übersicht der wichtigsten funktionellen Gruppen

| Stoffklasse | Funktionelle Gruppe | Endung / Name | Besonderheiten & Eigenschaften |
| :--- | :--- | :--- | :--- |
| **Halogenalkane** | $\text{R}-\text{X}$ ($\text{F, Cl, Br, I}$) | Fluor-, Chlor-, Brom- | Polar, keine H-Brücken |
| **Alkohole** | $\text{R}-\text{OH}$ (Hydroxylgruppe) | **-ol** (z. B. Ethanol) | **H-Brücken** $\implies$ hoher Siedepunkt! Unterscheidung: **primär** ($\text{R}-\text{CH}_2\text{OH}$), **sekundär** ($\text{R}_2\text{CHOH}$), **tertiär** ($\text{R}_3\text{COH}$) |
| **Ether** | $\text{R}-\text{O}-\text{R}'$ | ...ether (z. B. Diethylether) | Leicht polar, **keine** H-Brücken unter sich $\implies$ tiefer Siedepunkt, leichtflüchtig |
| **Aldehyde** | $\text{R}-\text{CHO}$ (endständig!) | **-al** (z. B. Ethanal) | Polar (Dipol-Dipol), reduzierend (**Fehling- & Tollens-Probe positiv!**) |
| **Ketone** | $\text{R}-\text{CO}-\text{R}'$ (innenständig!) | **-on** (z. B. Propanon/Aceton) | Polar (Dipol-Dipol), **nicht** leicht oxidierbar (Fehling negativ!) |
| **Carbonsäuren** | $\text{R}-\text{COOH}$ (Carboxylgruppe) | **-säure** (z. B. Ethansäure) | Sehr starke **H-Brücken (Dimere)** $\implies$ sehr hoher Siedepunkt; **schwache Säuren** ($pK_S \approx 4\text{–}5$, da Carboxylat-Anion $\text{R}-\text{COO}^-$ mesomeriestabilisiert!) |
| **Ester** | $\text{R}-\text{COO}-\text{R}'$ | ...säure...ester | Angenehmer Fruchtgeruch, keine eigenen H-Brücken $\implies$ tieferer Siedepunkt als Carbonsäure |
| **Amine** | $\text{R}-\text{NH}_2$ (prim.) | ...amin (z. B. Methylamin) | Freies $e^-$-Paar am $\text{N}$ $\implies$ **schwache Basen** (fischiger Geruch), H-Brücken |
| **Amide** | $\text{R}-\text{CO}-\text{NH}_2$ | ...amid (z. B. Ethanamid) | Neutral (freies $e^-$-Paar delokalisiert), **Peptidbindung** in Proteinen! |

---

## 7.4 Die 5 wichtigsten Reaktionstypen der Organischen Chemie

### 1. Radikalische Substitution ($S_R$) – typisch für Alkane
Reaktion von Alkanen mit Halogenen ($\text{Cl}_2, \text{Br}_2$) unter **UV-Licht** (oder Hitze): Ein $\text{H}$-Atom wird durch ein Halogenatom ersetzt.
$$\text{CH}_4 + \text{Cl}_2 \xrightarrow{h\cdot f\text{ (UV)}} \text{CH}_3\text{Cl} + \text{HCl}$$
**3-stufiger Kettenmechanismus:**
1. **Startreaktion (Initiation):** Homolytische Spaltung von $\text{Cl}_2$ durch UV-Licht in zwei hochreaktive Chlorradikale: $\text{Cl}-\text{Cl} \to 2\,\text{Cl}\cdot$
2. **Kettenfortpflanzung (Propagation):**
   - $\text{Cl}\cdot + \text{CH}_4 \to \text{HCl} + \cdot\text{CH}_3$ (Methylradikal)
   - $\cdot\text{CH}_3 + \text{Cl}_2 \to \text{CH}_3\text{Cl} + \text{Cl}\cdot$ (neues $\text{Cl}\cdot$ startet Zyklus erneut!)
3. **Kettenabbruch (Termination):** Zwei beliebige Radikale rekombinieren (z. B. $2\,\text{Cl}\cdot \to \text{Cl}_2$ oder $2\,\cdot\text{CH}_3 \to \text{C}_2\text{H}_6$).

### 2. Elektrophile Addition ($A_E$) – typisch für Alkene
Die elektronenreiche $\pi$-Bindung eines Alkens zieht ein **Elektrophil** (elektronenarmes Teilchen, z. B. $\text{Br}^{\delta+}$, $\text{H}^+$) an. Die Doppelbindung wird aufgebrochen, zwei neue $\sigma$-Bindungen entstehen.
- **Nachweis für $\text{C}=\text{C}$-Doppelbindungen:** Braunes **Bromwasser ($\text{Br}_2$)** wird beim Schütteln mit einem Alken **sofort im Dunkeln entfärbt** (bei Alkanen erst unter UV-Licht unter $\text{HBr}$-Bildung!).
  $$\text{CH}_2=\text{CH}_2 + \text{Br}_2 \longrightarrow \text{CH}_2\text{Br}-\text{CH}_2\text{Br} \quad \text{(1,2-Dibromethan)}$$
- **Regel von Markovnikov** (bei Addition von $\text{H}-\text{X}$ wie $\text{HBr}$ oder $\text{H}_2\text{O}$ an unsymmetrische Alkene): Das **$\text{H}$-Atom bindet bevorzugt an dasjenige Doppelbindungs-C-Atom, das bereits mehr H-Atome trägt**, weil dadurch das stabilere (höher substituierte) Carbokation als Zwischenstufe entsteht!
  $$\text{CH}_3-\text{CH}=\text{CH}_2 + \text{HBr} \longrightarrow \text{CH}_3-\text{CHBr}-\text{CH}_3 \quad \text{(2-Brompropan, Hauptprodukt)}$$

### 3. Eliminierung (Umkehrung der Addition)
Abspaltung eines kleinen Moleküls (z. B. $\text{H}_2\text{O}$ aus Alkoholen mit konz. $\text{H}_2\text{SO}_4$ in der Hitze, oder $\text{HBr}$ aus Halogenalkanen mit starker Base) unter Bildung einer **$\text{C}=\text{C}$-Doppelbindung**:
$$\text{CH}_3-\text{CH}_2-\text{OH} \xrightarrow{\text{H}_2\text{SO}_4,\,\Delta} \text{CH}_2=\text{CH}_2 + \text{H}_2\text{O}$$

### 4. Veresterung (Kondensation) und Verseifung (Hydrolyse)
- **Veresterung (säurekatalysierte Gleichgewichtsreaktion):** Carbonsäure + Alkohol $\rightleftharpoons$ Ester + Wasser.
  $$\text{CH}_3\text{COOH} + \text{HO}-\text{CH}_2\text{CH}_3 \xrightleftharpoons{\text{H}^+} \text{CH}_3\text{COOCH}_2\text{CH}_3 + \text{H}_2\text{O}$$
- **Basische Esterhydrolyse (Verseifung, irreversibel!):** Ester + $\text{NaOH}$ $\longrightarrow$ Carboxylat-Salz + Alkohol. (Grundlage der Seifenherstellung aus Fetten!)

### 5. Oxidation von Alkoholen (mit z. B. $\text{CuO}$, $\text{MnO}_4^-$ oder $\text{Cr}_2\text{O}_7^{2-}$)
- **Primärer Alkohol** $\xrightarrow{[\text{O}]}$ **Aldehyd** $\xrightarrow{[\text{O}]}$ **Carbonsäure** (z. B. Ethanol $\to$ Ethanal $\to$ Essigsäure)
- **Sekundärer Alkohol** $\xrightarrow{[\text{O}]}$ **Keton** (keine weitere milde Oxidation möglich! z. B. Propan-2-ol $\to$ Propanon/Aceton)
- **Tertiärer Alkohol** $\xrightarrow{[\text{O}]}$ **Keine milde Oxidation möglich**, da das $\text{C}$-Atom der $\text{C}-\text{OH}$-Gruppe kein $\text{H}$-Atom mehr trägt!

> [!warning] Häufige Prüfungsfehler
> 1. **Fünfbindiger Kohlenstoff:** Prüfe bei jeder gezeichneten Strukturformel, dass jedes C-Atom **exakt 4 Bindungen** hat!
> 2. **Alkohol-Oxidation:** Nur **primäre** Alkohole lassen sich zu Aldehyden und Carbonsäuren oxidieren; **sekundäre** ergeben Ketone (Fehling negativ!), **tertiäre** reagieren gar nicht.
> 3. **Aldehyd vs. Keton bei der Fehling-Probe:** Nur **Aldehyde** (und $\alpha$-Hydroxyketone wie Fructose) reduzieren blaues $\text{Cu}^{2+}$ zu ziegelrotem $\text{Cu}_2\text{O}$ (positive Fehling-Probe); normale Ketone wie Aceton reagieren nicht!

---

## Musterbeispiele

> [!example] Musterbeispiel 1: IUPAC-Name und Chiralität bestimmen
> Benenne die Verbindung $\text{CH}_3-\text{CH}(\text{OH})-\text{CH}(\text{CH}_3)-\text{CH}_2-\text{CH}_3$ nach IUPAC und prüfe, ob Chiralitätszentren vorliegen.
>
> **Lösung:**
> 1. **Längste Kette mit $\text{-OH}$-Gruppe:** 5 C-Atome $\implies$ **Pentan-** + **-ol**.
> 2. **Nummerierung:** Von links, damit die $\text{-OH}$-Gruppe die kleinste Nummer ($2$ statt $4$) bekommt $\implies$ **Pentan-2-ol**.
> 3. **Seitenkette:** Am C-3 sitzt eine Methylgruppe $\implies$ **3-Methylpentan-2-ol**.
> 4. **Chiralitätszentren:**
>    - **C-2** trägt: $-\text{H}$, $-\text{OH}$, $-\text{CH}_3$, $-\text{CH}(\text{CH}_3)\text{CH}_2\text{CH}_3$ $\implies$ 4 verschiedene Gruppen $\implies$ **chiral!**
>    - **C-3** trägt: $-\text{H}$, $-\text{CH}_3$, $-\text{CH}_2\text{CH}_3$, $-\text{CH}(\text{OH})\text{CH}_3$ $\implies$ 4 verschiedene Gruppen $\implies$ **ebenfalls chiral!**
>    - Das Molekül hat 2 Chiralitätszentren (maximal $2^2 = 4$ Stereoisomere).

> [!example] Musterbeispiel 2: Reaktionsweg von Propen zu Aceton
> Schlage eine zweistufige Synthese vor, um aus Propen ($\text{CH}_3-\text{CH}=\text{CH}_2$) Aceton (Propanon, $\text{CH}_3-\text{CO}-\text{CH}_3$) herzustellen.
>
> **Lösung:**
> 1. **Schritt 1 – Elektrophile Addition von Wasser ($\text{H}^+$-katalysiert, Markovnikov!):**
>    $$\text{CH}_3-\text{CH}=\text{CH}_2 + \text{H}_2\text{O} \xrightarrow{\text{H}^+} \text{CH}_3-\text{CH}(\text{OH})-\text{CH}_3 \quad \text{(Propan-2-ol, sekundärer Alkohol)}$$
>    *(Nach Markovnikov bindet das $\text{H}$ an C-1, die $\text{OH}$-Gruppe an das mittlere C-2!)*
> 2. **Schritt 2 – Oxidation des sekundären Alkohols (z. B. mit $\text{CuO}$):**
>    $$\text{CH}_3-\text{CH}(\text{OH})-\text{CH}_3 + \text{CuO} \longrightarrow \text{CH}_3-\text{CO}-\text{CH}_3 + \text{Cu} + \text{H}_2\text{O}$$

---

## Übungsaufgaben

> [!question] Aufgabe 1: Isomere zeichnen und benennen
> Zeichne und benenne alle Konstitutionsisomere mit der Summenformel $\text{C}_4\text{H}_{10}\text{O}$, die zur Stoffklasse der **Alkohole** gehören, und ordne sie jeweils als primär, sekundär oder tertiär ein.

> [!success]- Lösung anzeigen
> Es gibt genau **4 Alkohol-Isomere** von $\text{C}_4\text{H}_{10}\text{O}$:
> 1. **Butan-1-ol** ($\text{CH}_3\text{CH}_2\text{CH}_2\text{CH}_2\text{OH}$) $\to$ **primär**
> 2. **Butan-2-ol** ($\text{CH}_3\text{CH}_2\text{CH(OH)CH}_3$) $\to$ **sekundär** (besitzt zudem ein Chiralitätszentrum an C-2!)
> 3. **2-Methylpropan-1-ol** ($\text{(CH}_3)_2\text{CHCH}_2\text{OH}$) $\to$ **primär**
> 4. **2-Methylpropan-2-ol** ($\text{(CH}_3)_3\text{COH}$) $\to$ **tertiär**

> [!question] Aufgabe 2: Cis-Trans-Isomerie erkennen
> Welche der folgenden Alkene zeigen Cis-Trans-Isomerie? Begründe jeweils kurz.
> a) But-1-en  b) But-2-en  c) 1,2-Dichlorethen  d) 2-Methylbut-2-en

> [!success]- Lösung anzeigen
> a) **Nein:** Am C-1 hängen zwei gleiche H-Atome.
> b) **Ja:** Sowohl C-2 als auch C-3 tragen je ein $-\text{H}$ und eine $-\text{CH}_3$-Gruppe.
> c) **Ja:** Sowohl C-1 als auch C-2 tragen je ein $-\text{H}$ und ein $-\text{Cl}$.
> d) **Nein:** Am C-2 hängen zwei identische $-\text{CH}_3$-Gruppen.

> [!question] Aufgabe 3: Unterscheidung zweier Flüssigkeiten im Labor
> In zwei unbeschrifteten Flaschen befinden sich **Hexan** und **Hex-1-en**. Beschreibe einen einfachen chemischen Nachweis, um die beiden Stoffe sicher zu unterscheiden, und formuliere die Reaktionsgleichung.

> [!success]- Lösung anzeigen
> Man gibt zu beiden Proben im Dunkeln einige Tropfen braunes **Bromwasser** ($\text{Br}_2$) und schüttelt.
> - **Hex-1-en** entfärbt das Bromwasser **sofort** durch **elektrophile Addition**:
>   $\text{CH}_3(\text{CH}_2)_3\text{CH}=\text{CH}_2 + \text{Br}_2 \longrightarrow \text{CH}_3(\text{CH}_2)_3\text{CHBr}-\text{CH}_2\text{Br}$ (1,2-Dibromhexan).
> - **Hexan** (gesättigtes Alkan) reagiert im Dunkeln **nicht**; die Braunfärbung bleibt bestehen.

> [!question] Aufgabe 4: Siedepunkte organischer Verbindungen
> Ordne folgende Verbindungen ähnlicher molarer Masse ($M \approx 58\text{–}60\,\text{g/mol}$) nach **steigendem Siedepunkt** und begründe:
> Butan ($\text{C}_4\text{H}_{10}$), Propanal ($\text{CH}_3\text{CH}_2\text{CHO}$), Propan-1-ol ($\text{CH}_3\text{CH}_2\text{CH}_2\text{OH}$), Essigsäure ($\text{CH}_3\text{COOH}$).

> [!success]- Lösung anzeigen
> **Reihenfolge:** Butan ($-0{,}5\,^\circ\text{C}$) $<$ Propanal ($49\,^\circ\text{C}$) $<$ Propan-1-ol ($97\,^\circ\text{C}$) $<$ Essigsäure ($118\,^\circ\text{C}$).
> - **Butan:** unpolar, nur schwache Van-der-Waals-Kräfte.
> - **Propanal:** polarer Dipol ($\text{C}=\text{O}$), Dipol-Dipol-Kräfte (aber keine eigenen H-Brücken).
> - **Propan-1-ol:** bildet Wasserstoffbrückenbindungen über die $\text{-OH}$-Gruppe.
> - **Essigsäure:** bildet über die $\text{-COOH}$-Gruppe besonders starke, paarweise H-Brücken (**Carbonsäure-Dimere**) mit je 2 H-Brücken zwischen zwei Molekülen.

---

## Active Recall (Selbsttest)

#flashcards

**Welche Hybridisierung und welchen Bindungswinkel hat ein Kohlenstoffatom in einer $\text{C}=\text{C}$-Doppelbindung?** :: $sp^2$-Hybridisierung, trigonal-planar, Bindungswinkel $120^\circ$.
**Warum sind Carbonsäuren ($\text{R}-\text{COOH}$, $pK_S \approx 4{,}8$) deutlich saurer als Alkohole ($\text{R}-\text{OH}$, $pK_S \approx 16$)?** :: Nach Protonenabgabe ist die negative Ladung im Carboxylat-Ion ($\text{R}-\text{COO}^-$) über beide Sauerstoffatome **mesomeriestabilisiert** (delokalisiert), während sie im Alkoholat-Ion ($\text{R}-\text{O}^-$) an einem einzigen O-Atom lokalisiert ist.
**Was besagt die Regel von Markovnikov?** :: Bei der elektrophilen Addition von $\text{H}-\text{X}$ an ein unsymmetrisches Alken bindet das H-Atom bevorzugt an das C-Atom der Doppelbindung, das bereits mehr H-Atome trägt.
**Warum reagiert Benzol ($\text{C}_6\text{H}_6$) nicht wie ein normales Alken durch Addition mit Brom?** :: Die 6 $\pi$-Elektronen sind ringförmig delokalisiert (aromatische Mesomeriestabilisierung). Eine Addition würde dieses extrem stabile aromatische System zerstören.
**Was ist ein Racemat?** :: Ein exakt $1:1$-Gemisch aus beiden Enantiomeren einer chiralen Verbindung; es dreht polarisiertes Licht insgesamt nicht (optisch inaktiv).
**Welche Produkte entstehen bei der Verseifung von Essigsäureethylester mit Natronlauge ($\text{NaOH}$)?** :: Natriumacetat ($\text{CH}_3\text{COONa}$) und Ethanol ($\text{CH}_3\text{CH}_2\text{OH}$).

---

## Vernetzungen

- **Vorheriges Kapitel:** [[06_Redoxreaktionen_und_Elektrochemie]] (Oxidation von Alkoholen), [[02_Chemische_Bindungen_und_Molekuelgeometrie]] (VSEPR, Mesomerie, H-Brücken)
- **Nächstes Kapitel:** [[08_Biomolekuele_und_Kunststoffe]] (direkte Anwendung aller funktionellen Gruppen auf Zucker, Fette, Proteine & Polymere!)
- **Chemie intern:** [[05_Saeuren_Basen_pH_und_Puffer]] (Carbonsäuren als schwache Säuren, Amine als schwache Basen)
- **Biologie:** [[02_Enzyme_und_Stoffwechsel_Atmung_Photosynthese]] (Chiralität/Stereospezifität von Enzymen, organische Stoffwechselwege)
- **Übersicht:** [[00_MOC_Chemie]] | [[04_Vernetzung_Interdisziplinaer]]

---

[[07_Organische_Chemie_Stoffklassen_und_Reaktionen|⬅️ Kapitel 7: Organische Chemie]] | [[00_MOC_Chemie|🧪 MOC Chemie]] | [[00_HOME_Passerelle_2027|🏠 Home]] | [[02_Probetest_Naturwissenschaften_Bio_Chemie_Physik|📝 Probetest Nawi ➡️]]

# 8. Biomoleküle und Kunststoffe (Makromoleküle)

> [!abstract] 🖼️ Die 4 Biomoleküle & 3 Kunststoff-Klassen
> ![[Grafik_Chemie_Biomolekuele_Polymere.png]]

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP13_Chemie_Saeure_Base_Redox_und_Organik|EP13: Säure-Base, Redox & Organik]]
> ![[EP13_Chemie_Saeure_Base_Redox_und_Organik.mp3]]

> [!tip] GIBB Technische BM (TALS) Kontext
> Dieses Kapitel ist die **goldene Brücke zwischen Chemie und Biologie** (Biomoleküle) sowie zu deinem technischen Hintergrund (Kunststoffe/Werkstoffkunde). Während du Thermoplaste, Duroplaste und Elastomere vielleicht schon grob aus der Werkstoffkunde kennst, sind die **chemische Struktur und die Reaktionen von Kohlenhydraten, Lipiden, Proteinen und Nukleinsäuren** sowie die **drei Polymerisationsmechanismen** (Polymerisation, Polykondensation, Polyaddition) in der Passerelle hochgradig prüfungsrelevant – oft auch als fächerübergreifende Transferaufgaben mit Biologie!

## Lernziele (SMK-Richtlinien)
- [ ] Kohlenhydrate in Mono-, Di- und Polysaccharide einteilen, Glucose und Fructose in Fischer- und Haworth-Projektion erkennen (D/L- und $\alpha/\beta$-Konfiguration) und die glykosidische Bindung (inkl. Unterschied Stärke/Glykogen vs. Cellulose) erklären.
- [ ] Nachweisreaktionen für Kohlenhydrate (Fehling-Probe für reduzierende Zucker, Lugolsche Iod-Kaliumiodid-Probe für Stärke) chemisch erklären.
- [ ] Aufbau von Fetten (Triglyceride aus Glycerin + gesättigten/ungesättigten Fettsäuren), Phospholipiden (Biomembran) sowie die Herstellung und Waschwirkung von Seifen (Tensiden, Micellen) erklären.
- [ ] Aufbau von Aminosäuren (Zwitterion, Ampholyt), Bildung der Peptidbindung, die vier Strukturebenen von Proteinen (Primär- bis Quartärstruktur) und Ursachen der Denaturierung beschreiben.
- [ ] Den chemischen Grundaufbau von Nukleinsäuren (Nukleotid aus Phosphat, Pentose, Base; H-Brücken zwischen Basenpaaren) skizzieren.
- [ ] Die drei Kunststoff-Synthesemechanismen (radikalische Polymerisation, Polykondensation, Polyaddition) mit konkreten Beispielen (PE, PVC, PET, Nylon, Polyurethan) formulieren und die drei Kunststoffklassen (Thermoplaste, Duroplaste, Elastomere) strukturchemisch begründen.

---

## 8.1 Kohlenhydrate (Saccharide)

Kohlenhydrate sind Polyhydroxyaldehyde (**Aldosen**, z. B. Glucose) oder Polyhydroxyketone (**Ketosen**, z. B. Fructose) mit der allgemeinen Summenformel $\text{C}_n(\text{H}_2\text{O})_m$.

### Monosaccharide: Glucose und Fructose ($\text{C}_6\text{H}_{12}\text{O}_6$)
- **D-Glucose (Traubenzucker, Aldohexose):** Besitzt 4 Chiralitätszentren (C-2 bis C-5). In der **Fischer-Projektion** (offenkettig) zeigt die $\text{OH}$-Gruppe am untersten Chiralitätszentrum (C-5) nach **rechts** $\implies$ **D-Reihe** (links = L-Reihe).
- **Ringschluss zur Haworth-Projektion:** In wässriger Lösung liegen $>99\,\%$ der Glucosemoleküle als stabiler 6-Ring (**Pyranose**) vor, indem die $\text{OH}$-Gruppe an C-5 intramolekular an die Aldehydgruppe (C-1) addiert (**Halbacetal**). Dabei entsteht an C-1 ein neues Chiralitätszentrum (anomeres C-Atom):
  - **$\alpha$-D-Glucose:** $\text{OH}$ an C-1 zeigt in der Haworth-Projektion nach **unten**.
  - **$\beta$-D-Glucose:** $\text{OH}$ an C-1 zeigt in der Haworth-Projektion nach **oben**.
- **D-Fructose (Fruchtzucker, Ketohexose):** Bildet bevorzugt einen 5-Ring (**Furanose**).

### Disaccharide und Polysaccharide (Glykosidische Bindung)
Durch **Kondensation** (Abspaltung von $\text{H}_2\text{O}$) zwischen zwei Monosacchariden entsteht eine **glykosidische Bindung** ($\text{C}-\text{O}-\text{C}$):
- **Maltose (Malzzucker):** $\alpha$-Glucose + Glucose ($\alpha$-1,4-glykosidisch) $\to$ **reduzierend** (noch ein freies Halbacetal am zweiten Ring!).
- **Lactose (Milchzucker):** $\beta$-Galactose + Glucose ($\beta$-1,4-glykosidisch) $\to$ **reduzierend**.
- **Saccharose (Haushaltszucker):** $\alpha$-Glucose + $\beta$-Fructose ($\alpha$-1,2-glykosidisch) $\to$ **NICHT reduzierend**, da beide anomeren C-Atome (C-1 der Glucose und C-2 der Fructose) in der Bindung blockiert sind!

| Polysaccharid | Monomer & Verknüpfung | Räumliche Struktur & Funktion | Verdauung Mensch |
| :--- | :--- | :--- | :---: |
| **Stärke** (Amylose + Amylopektin) | $\alpha$-D-Glucose ($\alpha$-1,4; verzweigt $\alpha$-1,6) | **Schraubenförmige Helix** (Amylose); pflanzlicher Energiespeicher | **Ja** (Amylase) |
| **Glykogen** | $\alpha$-D-Glucose ($\alpha$-1,4; sehr stark $\alpha$-1,6-verzweigt) | Kompakte, stark verzweigte Speicherform in Leber & Muskeln (schnelle Mobilisierung) | **Ja** |
| **Cellulose** | $\beta$-D-Glucose ($\beta$-1,4-glykosidisch) | **Gestreckte, unverzweigte Faserstränge** (stabilisiert durch unzählige H-Brücken $\to$ extrem reissfest); pflanzliche Zellwand | **Nein** (unsere Enzyme spalten nur $\alpha$-1,4!) |

**Wichtige Nachweise:**
- **Fehling-Probe:** Nachweis **reduzierender Zucker** (Glucose, Fructose, Maltose, Lactose – *nicht* Saccharose!). Reduktion von blauem $\text{Cu}^{2+}$ zu ziegelrotem $\text{Cu}_2\text{O}$-Niederschlag.
- **Lugolsche Probe (Iod-Kaliumiodid):** Blaufärbung mit **Stärke** (Polyiodid-Ionen lagern sich in den Hohlraum der Amylose-Helix ein – Einschlussverbindung).

---

## 8.2 Lipide (Fette, Phospholipide) und Seifen

### Fette und Öle (Triglyceride)
Fette sind **Dreifach-Ester (Triacylglyceride)** aus dem dreiwertigen Alkohol **Glycerin** (Propan-1,2,3-triol) und drei **Fettsäuren** (langkettige, unverzweigte Monocarbonsäuren mit gerader C-Anzahl, meist $\text{C}_{14}\text{–}\text{C}_{20}$).
- **Gesättigte Fettsäuren** (keine $\text{C}=\text{C}$-Doppelbindungen, z. B. Palmitin-/Stearinsäure): Gestreckte Ketten können sich dicht aneinanderlagern $\implies$ starke Van-der-Waals-Kräfte $\implies$ **feste Fette** (Butter, tierische Fette).
- **Ungesättigte Fettsäuren** (eine oder mehrere ***cis*-$\text{C}=\text{C}$-Doppelbindungen**, z. B. Ölsäure, Linolsäure): Die *cis*-Doppelbindung erzeugt einen **Knick** in der Kette $\implies$ schlechtere Packung $\implies$ schwächere Van-der-Waals-Kräfte $\implies$ tieferer Schmelzpunkt, **flüssige Öle** (Olivenöl, Rapsöl). Durch **Fetthärtung** (katalytische Hydrierung mit $\text{H}_2$) werden Öle zu fester Margarine.

### Phospholipide und Seifen (Amphiphile Moleküle)
- **Phospholipide:** Glycerin verestert mit **2 Fettsäuren** (unpolar, **hydrophob/lipophil**) und **1 Phosphatgruppe** mit polarer Kopfgruppe (polar, **hydrophil**). Bilden in Wasser spontan die **Lipiddoppelschicht** aller Biomembranen!
- **Seifen (Tenside):** Entstehen durch **Verseifung** von Fetten mit $\text{NaOH}$ (Kernseife) oder $\text{KOH}$ (Schmierseife):
  $$\text{Fett (Triglycerid)} + 3\,\text{NaOH} \longrightarrow \text{Glycerin} + 3\,\text{R}-\text{COO}^-\text{Na}^+ \text{ (Seife / Fettsäure-Salz)}$$
  **Waschwirkung:** Seifenanionen sind **amphiphil** (hydrophiler Carboxylat-Kopf + hydrophober Alkyl-Schwanz). Sie setzen die Oberflächenspannung des Wassers herab und umschliessen unpolare Fetttröpfchen zu wasserlöslichen **Micellen** (Schwänze nach innen ins Fett, negativ geladene Köpfe nach aussen ins Wasser $\to$ elektrostatische Abstossung verhindert Wiederverklumpen). *Nachteil in hartem Wasser:* $\text{Ca}^{2+}/\text{Mg}^{2+}$ bilden schwerlösliche **Kalkseife**.

---

## 8.3 Aminosäuren, Proteine und Nukleinsäuren

### Aminosäuren und Peptidbindung
Proteinogene $\alpha$-Aminosäuren besitzen am $\alpha$-C-Atom eine Aminogruppe ($-\text{NH}_2$), eine Carboxylgruppe ($-\text{COOH}$), ein $-\text{H}$ und einen charakteristischen Rest $-\text{R}$ (20 verschiedene; alle ausser Glycin sind chiral, in der Natur fast nur **L-Aminosäuren**).
- **Zwitterion & Ampholyt:** In neutraler wässriger Lösung (am **isoelektrischen Punkt, IEP**) überträgt die saure $-\text{COOH}$-Gruppe ein Proton auf die basische $-\text{NH}_2$-Gruppe $\implies$ **$\text{H}_3\text{N}^+-\text{CH(R)}-\text{COO}^-$** (hoher Schmelzpunkt, gute Wasserlöslichkeit, Pufferwirkung!).
- **Peptidbindung:** Kondensation zwischen der $-\text{COOH}$-Gruppe einer Aminosäure und der $-\text{NH}_2$-Gruppe der nächsten unter Wasserabspaltung $\implies$ **Amidbindung** ($-\text{CO}-\text{NH}-$). Diese ist durch **Mesomerie planar und starr** (nicht frei drehbar!).

### Die vier Strukturebenen der Proteine
1. **Primärstruktur:** Lineare **Aminosäuresequenz** (Reihenfolge der Aminosäuren, verknüpft durch kovalente Peptidbindungen).
2. **Sekundärstruktur:** Regelmässige lokale Raumstrukturen (**$\alpha$-Helix** und **$\beta$-Faltblatt**), stabilisiert durch **Wasserstoffbrücken** zwischen dem Peptidrückgrat ($\text{C}=\text{O} \cdots \text{H}-\text{N}$).
3. **Tertiärstruktur:** Dreidimensionale Gesamt-Faltung der Polypeptidkette, stabilisiert durch Wechselwirkungen zwischen den **Seitenketten R**: hydrophobe Wechselwirkungen, H-Brücken, Ionenbindungen (Salzbrücken) und kovalente **Disulfidbrücken** ($-\text{S}-\text{S}-$ zwischen zwei Cystein-Resten).
4. **Quartärstruktur:** Zusammenlagerung mehrerer einzelner Polypeptidketten (Untereinheiten) zu einem funktionellen Proteinkomplex (z. B. Hämoglobin aus 4 Untereinheiten).

**Denaturierung:** Zerstörung der Sekundär-, Tertiär- und Quartärstruktur (Verlust der biologischen Funktion, z. B. Eiweiss gerinnt beim Kochen), während die Primärstruktur intakt bleibt. Auslöser: **Hitze** (bricht H-Brücken), **starke pH-Änderung** (zerstört Ionenbindungen durch Protonierung/Deprotonierung), **Schwermetallionen** (spalten Disulfidbrücken), organische Lösungsmittel.

### Chemischer Grundaufbau der Nukleinsäuren (DNA & RNA)
Nukleinsäuren sind Polymere aus **Nukleotiden** (Phosphorsäure + Pentose [Desoxyribose in DNA, Ribose in RNA] + organische Stickstoffbase [A, T/U, G, C]). Die Nukleotide sind über **Phosphodiesterbindungen** (Esterbindung zwischen Phosphat am $5'$-C und $\text{OH}$ am $3'$-C) verknüpft. In der DNA-Doppelhelix halten **Wasserstoffbrücken** die komplementären Basen zusammen (**A=T**: 2 H-Brücken; **G$\equiv$C**: 3 H-Brücken).

---

## 8.4 Kunststoffe (Synthetische Polymere)

Kunststoffe bestehen aus riesigen Kettenmolekülen (**Makromolekülen**), die aus tausenden kleinen Bausteinen (**Monomeren**) synthetisiert werden.

```mermaid
flowchart TD
    Syn["Kunststoff-Synthese"] --> P1["Polymerisation (Monomere mit C=C-Doppelbindung, kein Nebenprodukt)"]
    Syn --> P2["Polykondensation (bifunktionelle Monomere, Abspaltung von z.B. H2O)"]
    Syn --> P3["Polyaddition (Umlagerung von H-Atomen, kein Nebenprodukt)"]
    P1 --> B1["PE, PP, PVC, PS, PTFE"]
    P2 --> B2["Polyester (PET), Polyamide (Nylon)"]
    P3 --> B3["Polyurethane (PU), Epoxidharze"]
```

### Die drei Synthesemechanismen im Detail
1. **Radikalische Polymerisation:** Monomere mit **$\text{C}=\text{C}$-Doppelbindung** werden durch einen Radikalstarter (z. B. Peroxid) in einer Kettenreaktion (Start, Wachstum, Abbruch) aneinandergereiht – **ohne Nebenprodukt**:
   - Ethen ($\text{CH}_2=\text{CH}_2$) $\to$ **Polyethylen (PE)**: $-[\text{CH}_2-\text{CH}_2]_n-$
   - Chlorethen (Vinylchlorid, $\text{CH}_2=\text{CHCl}$) $\to$ **Polyvinylchlorid (PVC)**
   - Styrol $\to$ **Polystyrol (PS)**; Tetrafluorethen $\to$ **Teflon (PTFE)**
2. **Polykondensation:** Monomere mit mindestens **zwei funktionellen Gruppen** reagieren stufenweise unter **Abspaltung eines kleinen Moleküls** (meist $\text{H}_2\text{O}$ oder $\text{HCl}$):
   - Dicarbonsäure + Dialkohol (Diol) $\to$ **Polyester** (z. B. **PET**) + $\text{H}_2\text{O}$
   - Dicarbonsäure + Diamin $\to$ **Polyamid** (z. B. **Nylon 6,6**, wie Peptidbindungen!) + $\text{H}_2\text{O}$
3. **Polyaddition:** Monomere mit verschiedenen funktionellen Gruppen (z. B. Diisocyanat + Diol) verbinden sich durch **Protonenübertragung** ohne Abspaltung von Nebenprodukten $\to$ **Polyurethane (PU)** (Schaumstoffe, Lacke).

### Die drei Kunststoffklassen (Struktur $\leftrightarrow$ Verhalten beim Erwärmen)

| Klasse | Molekülstruktur | Zwischenmolekulare Kräfte / Vernetzung | Thermisches & mechanisches Verhalten | Beispiele |
| :--- | :--- | :--- | :--- | :--- |
| **Thermoplaste** | Unverzweigte oder leicht verzweigte **lineare Ketten** | Nur **zwischenmolekulare Kräfte** (Van-der-Waals, Dipol, H-Brücken) | Beim Erwärmen **schmelzbar & plastisch verformbar**, schweissbar, gut recycelbar | PE, PP, PVC, PET, PS, Nylon |
| **Elastomere** | **Weitmaschig** dreidimensional vernetzte Ketten | Wenige kovalente Quervernetzungen (z. B. Schwefelbrücken bei Vulkanisation) | **Gummielastisch** (dehnbar, kehren in Ausgangsform zurück), **nicht schmelzbar** (zersetzen sich bei hoher Hitze) | Natur-/Synthesekautschuk, Silikone, Autoreifen |
| **Duroplaste** | **Engmaschig** dreidimensional vernetzt | Zahlreiche starke **kovalente Bindungen** in alle Raumrichtungen | **Hart, spröde, formstabil** bis zur Zersetzungstemperatur, **nicht schmelzbar**, nicht verformbar | Bakelit, Melaminharze, Epoxidharze (Steckdosen, Leiterplatten) |

> [!warning] Häufige Prüfungsfehler
> 1. **Saccharose und Fehling-Probe:** Saccharose (Haushaltszucker) besteht zwar aus Glucose und Fructose, reagiert aber **negativ** mit Fehling, weil beide anomeren C-Atome in der glykosidischen Bindung blockiert sind! Erst nach saurer Hydrolyse (Spaltung in Glucose + Fructose) wird Fehling positiv.
> 2. **Polymerisation vs. Polykondensation:** Bei der **Polymerisation** brauchst du eine $\text{C}=\text{C}$-Doppelbindung und es entsteht **kein** Nebenprodukt; bei der **Polykondensation** brauchst du zwei funktionelle Gruppen pro Monomer (z. B. $-\text{COOH}$ und $-\text{OH}$/$-\text{NH}_2$) und es wird **$\text{H}_2\text{O}$ abgespalten**!
> 3. **Denaturierung vs. Hydrolyse:** Bei der **Denaturierung** eines Proteins werden *keine* Peptidbindungen gespalten (Primärstruktur bleibt intakt!); die Spaltung der Peptidbindungen (z. B. bei der Verdauung durch Enzyme) heisst **Hydrolyse**.

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Warum ist Butter fest und Olivenöl flüssig?
> Erkläre den Aggregatzustand von Butter (fest bei $20\,^\circ\text{C}$) und Olivenöl (flüssig bei $20\,^\circ\text{C}$) auf molekularer Ebene.
>
> **Lösung:**
> - Beide sind Triglyceride (unpolare Moleküle), deren Schmelzpunkt primär durch die Stärke der **Van-der-Waals-Kräfte** zwischen den Fettsäureketten bestimmt wird.
> - **Butter** enthält überwiegend **gesättigte Fettsäuren** mit gestreckten, frei drehbaren Kohlenwasserstoffketten. Diese können sich eng und parallel aneinanderlagern $\implies$ grosse Kontaktfläche $\implies$ starke Van-der-Waals-Kräfte $\implies$ hoher Schmelzpunkt (fest).
> - **Olivenöl** enthält überwiegend **ungesättigte Fettsäuren** (Ölsäure) mit ***cis*-$\text{C}=\text{C}$-Doppelbindungen**. Diese erzeugen einen starren Knick in der Kette, wodurch die Moleküle sich nicht dicht packen können $\implies$ kleinere Kontaktfläche $\implies$ schwächere Van-der-Waals-Kräfte $\implies$ tiefer Schmelzpunkt (flüssig).

> [!example] Musterbeispiel 2: Reaktionstyp und Monomer eines Kunststoffs erkennen
> Ein Kunststoff hat folgende Wiederholungseinheit: $-[\text{NH}-(\text{CH}_2)_6-\text{NH}-\text{CO}-(\text{CH}_2)_4-\text{CO}]-_n$.
> a) Zu welcher Kunststofffamilie gehört dieses Polymer, und durch welchen Reaktionstyp entsteht es?
> b) Gib die Strukturformeln der beiden Monomere an.
>
> **Lösung:**
> a) Man erkennt die **Amidgruppe** ($-\text{NH}-\text{CO}-$): Es handelt sich um ein **Polyamid** (konkret Nylon 6,6). Es entsteht durch **Polykondensation** unter Wasserabspaltung ($\text{H}_2\text{O}$).
> b) Schneide gedanklich die Amidbindung $-\text{NH}-\text{CO}-$ auf und ergänze $\text{H}$ am Stickstoff bzw. $\text{OH}$ am Carbonyl-C:
>    - Monomer 1 (Diamin): $\text{H}_2\text{N}-(\text{CH}_2)_6-\text{NH}_2$ (Hexan-1,6-diamin)
>    - Monomer 2 (Dicarbonsäure): $\text{HOOC}-(\text{CH}_2)_4-\text{COOH}$ (Hexandisäure / Adipinsäure)

---

## Übungsaufgaben

> [!question] Aufgabe 1: Stärke vs. Cellulose
> Sowohl Stärke als auch Cellulose bestehen zu 100 % aus D-Glucose-Bausteinen. Warum kann der Mensch Stärke (Kartoffeln, Brot) als Energiequelle verdauen, Cellulose (Holz, Papier) aber nicht?

> [!success]- Lösung anzeigen
> Der Unterschied liegt in der Art der glykosidischen Bindung:
> - **Stärke** besteht aus **$\alpha$-D-Glucose** ($\alpha$-1,4-glykosidisch verknüpft, schraubenförmige Struktur).
> - **Cellulose** besteht aus **$\beta$-D-Glucose** ($\beta$-1,4-glykosidisch verknüpft, lineare Fasern).
> - Da menschliche Verdauungsenzyme (Amylasen) extrem substratspezifisch sind (Schlüssel-Schloss-Prinzip), können sie nur $\alpha$-1,4-Bindungen spalten, nicht aber $\beta$-1,4-Bindungen.

> [!question] Aufgabe 2: Aminosäuren in verschiedenen pH-Bereichen
> Zeichne die Strukturformel der Aminosäure Alanin ($\text{R} = -\text{CH}_3$)
> a) in stark saurer Lösung ($\text{pH} = 1$),
> b) am isoelektrischen Punkt ($\text{pH} = 6$),
> c) in stark basischer Lösung ($\text{pH} = 13$).

> [!success]- Lösung anzeigen
> a) **Stark sauer ($\text{pH} = 1$, Kation):** Beide Gruppen sind protoniert: $\text{H}_3\text{N}^+-\text{CH}(\text{CH}_3)-\text{COOH}$.
> b) **Neutral / IEP ($\text{pH} = 6$, Zwitterion):** Netto ungeladen: $\text{H}_3\text{N}^+-\text{CH}(\text{CH}_3)-\text{COO}^-$.
> c) **Stark basisch ($\text{pH} = 13$, Anion):** Beide Gruppen sind deprotoniert: $\text{H}_2\text{N}-\text{CH}(\text{CH}_3)-\text{COO}^-$.

> [!question] Aufgabe 3: Kunststoffauswahl in der Technik
> Warum verwendet man für den Griff einer heissen Bratpfanne oder für elektrische Steckdosen einen **Duroplasten** und keinen **Thermoplasten**? Begründe auf molekularer Ebene.

> [!success]- Lösung anzeigen
> **Thermoplaste** bestehen aus unvernetzten linearen Ketten, die nur durch schwache zwischenmolekulare Kräfte zusammengehalten werden; bei Erwärmung gleiten die Ketten aneinander vorbei und der Kunststoff schmilzt. **Duroplaste** sind hingegen engmaschig dreidimensional über starke **kovalente Bindungen** vernetzt; die Ketten können sich beim Erwärmen nicht verschieben, sodass das Bauteil bis zur Zersetzungstemperatur absolut formstabil bleibt.

> [!question] Aufgabe 4: Polymerisation von Propen
> Formuliere einen Ausschnitt aus der Polymerkette (3 Monomereinheiten) von **Polypropylen (PP)** aus dem Monomer Propen ($\text{CH}_2=\text{CH}-\text{CH}_3$) und benenne den Reaktionstyp.

> [!success]- Lösung anzeigen
> Reaktionstyp: **Radikalische (bzw. koordinative) Polymerisation** (Aufbrechen der $\text{C}=\text{C}$-Doppelbindung, kein Nebenprodukt).
> Strukturausschnitt (die $-\text{CH}_3$-Gruppe steht als Seitenkette an jedem zweiten C-Atom der Hauptkette!):
> $$-\text{CH}_2-\text{CH}(\text{CH}_3)-\text{CH}_2-\text{CH}(\text{CH}_3)-\text{CH}_2-\text{CH}(\text{CH}_3)-$$

---

## Active Recall (Selbsttest)

#flashcards

**Worin unterscheiden sich $\alpha$-D-Glucose und $\beta$-D-Glucose in der Haworth-Projektion?** :: An der Stellung der $\text{OH}$-Gruppe am anomeren C-1-Atom: bei $\alpha$ zeigt sie nach unten, bei $\beta$ nach oben.
**Warum gibt Saccharose eine negative Fehling-Probe, Maltose aber eine positive?** :: In Maltose ist am zweiten Glucosering noch ein freies Halbacetal (C-1) vorhanden, das sich zur reduzierenden Aldehydgruppe öffnen kann; in Saccharose sind beide anomeren C-Atome in der $\alpha$-1,2-glykosidischen Bindung blockiert.
**Was bedeutet der Begriff «amphiphil» am Beispiel einer Seife?** :: Das Molekül besitzt gleichzeitig einen polaren, wasserliebenden (hydrophilen) Teil ($-\text{COO}^-$) und einen unpolaren, fettliebenden (lipophilen/hydrophoben) Teil (lange Alkylkette).
**Welche chemischen Wechselwirkungen stabilisieren die Sekundärstruktur eines Proteins?** :: Wasserstoffbrückenbindungen zwischen der $\text{C}=\text{O}$-Gruppe und der $\text{N}-\text{H}$-Gruppe des Peptidrückgrats.
**Worin unterscheiden sich Elastomere und Duroplaste in ihrer molekularen Struktur?** :: Beide sind dreidimensional kovalent vernetzt (daher nicht schmelzbar); Elastomere sind jedoch **weitmaschig** vernetzt (elastisch dehnbar), während Duroplaste **engmaschig** vernetzt sind (hart und spröde).
**Welche Bindungsart verbindet die einzelnen Monomere in Nylon (Polyamid) – und wo kommt genau diese Bindung in der Biologie vor?** :: Die Amidbindung ($-\text{CO}-\text{NH}-$); in der Biologie entspricht sie exakt der **Peptidbindung** in Proteinen.

---

## Vernetzungen

- **Vorheriges Kapitel:** [[07_Organische_Chemie_Stoffklassen_und_Reaktionen]] (Ester, Amide, Alkene, Chiralität, Oxidation)
- **Prüfungssimulation:** [[02_Probetest_Naturwissenschaften_Bio_Chemie_Physik]]
- **Biologie (direkte Überschneidung!):** [[01_Zellbiologie_und_Biomembranen]] (Phospholipid-Doppelschicht), [[02_Enzyme_und_Stoffwechsel_Atmung_Photosynthese]] (Enzyme als Proteine, Glucose-Stoffwechsel), [[03_Molekulargenetik_und_Proteinbiosynthese]] (DNA/RNA-Chemie, Translation/Peptidbindung), [[05_Humanbiologie_Kreislauf_Atmung_Verdauung]] (Verdauung von Stärke, Fetten, Proteinen)
- **Übersicht:** [[00_MOC_Chemie]] | [[04_Vernetzung_Interdisziplinaer]]