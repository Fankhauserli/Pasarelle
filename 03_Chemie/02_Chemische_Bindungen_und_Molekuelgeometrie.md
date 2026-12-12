---
title: "Chemische Bindungen und Molekülgeometrie"
subject: "Chemie"
chapter: 2
tags:
  - passerelle2027
  - chemie
  - bindungen
  - vsepr
  - zwischenmolekulare-kraefte
bm_gap: "hoch"
status: "offen"
estimated_hours: 12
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
