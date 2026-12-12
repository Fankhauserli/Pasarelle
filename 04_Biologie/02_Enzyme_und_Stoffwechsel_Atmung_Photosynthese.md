---
title: "02 Enzyme und Stoffwechsel (Atmung & Photosynthese)"
subject: "Biologie"
chapter: 2
tags:
  - passerelle2027
  - biologie
  - enzyme
  - stoffwechsel
  - zellatmung
  - photosynthese
bm_gap: "sehr hoch"
status: "offen"
estimated_hours: 14
---

[[01_Zellbiologie_und_Biomembranen|⬅️ Kapitel 1]] | [[00_MOC_Biologie|🧬 MOC Biologie]] | [[03_Molekulargenetik_und_Proteinbiosynthese|Kapitel 3 ➡️]] | [[00_HOME_Passerelle_2027|🏠 Home]]

# ⚡ 02 Enzyme und Stoffwechsel (Atmung & Photosynthese)

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP01_Biologie_Zelle_und_Stoffwechsel|EP01: Zelle, Osmose, Enzyme & Stoffwechsel]]
> ![[EP01_Biologie_Zelle_und_Stoffwechsel.mp3]]

> [!abstract] 🖼️ Enzymkinetik, Denaturierung & Enzymhemmung
> ![[Grafik_Bio_Enzymkinetik_Hemmung.png]]

> [!abstract] 🖼️ Visuelle Übersicht: Stoffwechsel-Kreislauf (Photosynthese & Zellatmung)
> ![[Grafik_Bio_Zellatmung_Photosynthese.jpg]]

> [!tip] GIBB Technische BM (TALS) Kontext
> Stoffwechsel ist das Herzstück der Biochemie und ein **absoluter Prüfungsklassiker** an der Passerelle. Auch wenn du in der TALS keine Zellatmung oder Photosynthese hattest (**Gap: sehr hoch**), kannst du hier enorm von deinem **Chemie- und Physikwissen** profitieren: Enzyme sind schlicht **Katalysatoren** (senken $E_A$, ändern aber nicht $\Delta G$), die Zellatmung ist eine kontrollierte **Redoxreaktion** (Oxidation von Glucose zu $\text{CO}_2$, Reduktion von $\text{O}_2$ zu $\text{H}_2\text{O}$), und die ATP-Synthase funktioniert wie eine molekulare **Turbine**, angetrieben durch einen Protonengradienten!

---

## 🎯 Lernziele (SMK-Richtlinien)

- [ ] Aufbau und Wirkungsweise von **Enzymen** (aktives Zentrum, Schlüssel-Schloss- & Induced-Fit-Modell, Senkung der Aktivierungsenergie) erklären können.
- [ ] Die Abhängigkeit der Enzymaktivität von **Temperatur**, **pH-Wert** und **Substratkonzentration** ($v_{\max}$, $K_M$-Wert) grafisch und molekular erklären können.
- [ ] **Kompetitive**, **nicht-kompetitive (allosterische)** Hemmung sowie **Endprodukthemmung (Feedback)** unterscheiden und in Diagrammen erkennen können.
- [ ] Aufbau und Rolle von **ATP** als universeller Energiewährung der Zelle erklären können.
- [ ] Die vier Teilschritte der **Zellatmung** (Glykolyse, oxidative Decarboxylierung, Citratzyklus, Atmungskette) inkl. Reaktionsort, Edukten, Produkten und ATP-Bilanz darstellen können.
- [ ] **Alkoholische Gärung** und **Milchsäuregärung** mit der Zellatmung vergleichen und ihre biologische Funktion ($\text{NAD}^+$-Regeneration!) begründen können.
- [ ] Aufbau eines Laubblattes und Chloroplasten beschreiben sowie **Lichtreaktion** (Photolyse, Elektronentransport, ATP/NADPH) und **Calvin-Zyklus** der **Photosynthese** erklären können.
- [ ] Die Abhängigkeit der Photosyntheserate von Lichtintensität, $\text{CO}_2$-Konzentration und Temperatur analysieren können.

---

## 1. Biokatalyse und Enzyme

Bei Körpertemperatur ($37\,^\circ\text{C}$) würden fast alle lebenswichtigen chemischen Reaktionen millionenfach zu langsam ablaufen. **Enzyme** sind hochspezifische **Biokatalysatoren** (fast immer Proteine), die diese Reaktionen ermöglichen.

> [!info] Definition: Enzym und Biokatalyse
> Ein **Enzym** setzt die **Aktivierungsenergie $E_A$** einer chemischen Reaktion stark herab, indem es einen alternativen Reaktionsweg ermöglicht. Dadurch beschleunigt es die Reaktion enorm, geht aber selbst **unverändert** aus der Reaktion hervor.
> **Wichtig:** Ein Enzym verändert **nicht** die freie Reaktionsenthalpie $\Delta G$ (also ob eine Reaktion exergon oder endergon ist) und verschiebt **nicht** die Lage des chemischen Gleichgewichts!

### Funktionsprinzip: Substrat- und Wirkungsspezifität
- **Aktives Zentrum:** Räumliche Tasche im Enzym, an der das **Substrat** ($S$) bindet → Bildung des **Enzym-Substrat-Komplexes ($ES$)** → Umwandlung zum **Produkt ($P$)** → Freisetzung.
  $$E + S \rightleftharpoons ES \rightarrow E + P$$
- **Schlüssel-Schloss-Prinzip:** Nur das räumlich und ladungsmässig passende Substrat passt ins aktive Zentrum (**Substratspezifität**). Zudem katalysiert ein Enzym jeweils nur eine bestimmte Reaktion (**Wirkungsspezifität**).
- **Induced-Fit-Modell (Präzisierung):** Das Enzym ist nicht starr; bei der Bindung des Substrats passt sich das aktive Zentrum flexibel an, wodurch Bindungen im Substrat gedehnt und leichter spaltbar werden.
- **Cofaktoren / Coenzyme:** Viele Enzyme benötigen nicht-proteinische Helfer (z. B. Metallionen wie $\text{Mg}^{2+}$, $\text{Fe}^{2+}$ oder organische **Coenzyme** wie $\text{NAD}^+$, $\text{FAD}$, die Elektronen/Protonen übertragen).

### Einflussfaktoren auf die Enzymaktivität

1. **Temperatur (Optimumkurve, asymmetrisch!):**
   - *Anstieg (links vom Optimum):* Gemäss der **RGT-Regel** (Reaktionsgeschwindigkeit-Temperatur-Regel) verdoppelt bis verdreifacht sich die Reaktionsgeschwindigkeit pro $10\,^\circ\text{C}$ Temperaturerhöhung (mehr kinetische Energie → mehr wirksame Zusammenstösse).
   - *Optimum:* Beim Menschen meist ca. $37\,^\circ\text{C}$ (bei hitzeliebenden Bakterien bis $90\,^\circ\text{C}$).
   - *Steiler Abfall (rechts vom Optimum):* Ab ca. $42 - 45\,^\circ\text{C}$ brechen schwache Bindungen (Wasserstoffbrücken, Ionenbindungen) in der Tertiärstruktur des Proteins → irreversible **Denaturierung**! Das aktive Zentrum verliert seine Form, das Enzym ist dauerhaft inaktiv. *(Kälte denaturiert Enzyme NICHT, sie "frieren" nur reversibel ein!)*

2. **pH-Wert (symmetrische Glockenkurve):**
   - Verändert der pH-Wert die $\text{H}^+$-Konzentration, ändert sich der Ladungszustand von Aminosäure-Seitenketten im Enzym → Strukturänderung → Aktivitätsverlust (bei extremem pH Denaturierung).
   - Jedes Enzym hat ein spezifisches **pH-Optimum**, das seinem Einsatzort entspricht: z. B. **Pepsin** (Magen) bei $\text{pH} \approx 2$, **Amylase** (Mund) bei $\text{pH} \approx 7$, **Trypsin** (Dünndarm) bei $\text{pH} \approx 8$.

3. **Substratkonzentration $[S]$ (Sättigungskurve / Michaelis-Menten-Kinetik):**
   - Bei kleinem $[S]$ steigt die Reaktionsgeschwindigkeit $v$ fast linear an (viele freie aktive Zentren).
   - Bei hohem $[S]$ flacht die Kurve ab und nähert sich der Maximalgeschwindigkeit **$v_{\max}$** (alle Enzymmoleküle sind ständig mit Substrat besetzt = **Enzymsättigung**).
   - **Michaelis-Menten-Konstante $K_M$:** Diejenige Substratkonzentration, bei der genau die **halbe Maximalgeschwindigkeit** ($\frac{1}{2}\,v_{\max}$) erreicht ist.
     - **Kleiner $K_M$-Wert** = **hohe Affinität** des Enzyms zum Substrat (schon wenig Substrat reicht für hohe Aktivität).
     - **Grosser $K_M$-Wert** = **geringe Affinität** zum Substrat.

### Enzymhemmung (Inhibition) – Prüfungs-Favorit!

| Hemmtyp | Mechanismus | Wirkung auf $v_{\max}$ | Wirkung auf $K_M$ | Beispiel / Bedeutung |
| :--- | :--- | :--- | :--- | :--- |
| **Kompetitive Hemmung** | Hemmstoff (Inhibitor) ist dem Substrat räumlich ähnlich und **konkurriert** um das **aktive Zentrum**. | **Unverändert!** (Durch hohe Substratkonzentration $[S]$ kann der Hemmstoff verdrängt werden.) | **Erhöht** (scheinbare Affinität sinkt) | Malonat hemmt Succinat-Dehydrogenase; Ethanol als Gegengift bei Methanolvergiftung |
| **Nicht-kompetitive (allosterische) Hemmung** | Hemmstoff bindet an ein **allosterisches Zentrum** (nicht am aktiven Zentrum!) → Konformationsänderung → aktives Zentrum wird unbrauchbar. | **Gesunken!** (Auch viel Substrat kann den Hemmstoff nicht verdrängen.) | **Unverändert** | Schwermetalle ($\text{Pb}^{2+}$, $\text{Hg}^{2+}$ binden oft irreversibel!); **Endprodukthemmung** |

> [!info] Endprodukthemmung (Negative Rückkopplung / Feedback)
> In mehrstufigen Stoffwechselketten ($A \xrightarrow{E_1} B \xrightarrow{E_2} C \xrightarrow{E_3} D$) wirkt das Endprodukt $D$ häufig als **allosterischer Hemmstoff** auf das erste Enzym $E_1$. Ist genug $D$ vorhanden, schaltet sich die Produktionskette selbstständig ab – sinkt $[D]$, läuft sie wieder an. Das spart der Zelle enorm viel Energie!

---

## 2. ATP – Die universelle Energiewährung

Zellen können die Energie aus Glucose nicht direkt für Muskelkontraktion oder Ionenpumpen nutzen. Sie wandeln sie in **Adenosintriphosphat (ATP)** um (Aufbau: Adenin + Ribose + **3 Phosphatgruppen**).

Zwischen den negativ geladenen Phosphatgruppen herrscht starke elektrostatische Abstossung ("gespannte Feder"). Bei der Hydrolyse (Spaltung mit Wasser) der äussersten Phosphatgruppe wird viel freie Energie frei:
$$\text{ATP} + \text{H}_2\text{O} \rightleftharpoons \text{ADP} + \text{P}_i \qquad (\Delta G^\circ \approx -30{,}5\,\text{kJ/mol})$$
- **Exergone Prozesse** (z. B. Zellatmung) liefern Energie, um aus $\text{ADP} + \text{P}_i$ wieder $\text{ATP}$ aufzubauen (**Phosphorylierung**).
- **Endergone Prozesse** (z. B. aktiver Transport, Muskelarbeit, Proteinsynthese) nutzen die Spaltung von ATP (**energetische Kopplung**). Ein Mensch setzt pro Tag etwa sein eigenes Körpergewicht an ATP um!

---

## 3. Zellatmung (Aerober Abbau von Glucose)

**Gesamtgleichung der Zellatmung:**
$$\text{C}_6\text{H}_{12}\text{O}_6 + 6\,\text{O}_2 \longrightarrow 6\,\text{CO}_2 + 6\,\text{H}_2\text{O} \qquad (\Delta G^\circ \approx -2870\,\text{kJ/mol})$$

Statt Glucose in einem explosiven Schritt zu verbrennen (wobei alles als Wärme verloren ginge), baut die Zelle Glucose in **vier kontrollierten Teilschritten** ab. Dabei werden Elektronen (zusammen mit Protonen als $\text{H}$-Atome) auf die **Reduktionsäquivalente** $\text{NAD}^+$ (→ $\text{NADH} + \text{H}^+$) und $\text{FAD}$ (→ $\text{FADH}_2$) übertragen.

```mermaid
flowchart LR
    G["1. Glykolyse (Zytoplasma): Glucose -> 2 Pyruvat + 2 ATP + 2 NADH"] --> OD["2. Ox. Decarboxylierung (Matrix): 2 Pyruvat -> 2 Acetyl-CoA + 2 CO2 + 2 NADH"]
    OD --> CZ["3. Citratzyklus (Matrix): 2 Acetyl-CoA -> 4 CO2 + 2 ATP + 6 NADH + 2 FADH2"]
    CZ --> AK["4. Atmungskette (innere Mito-Membran): NADH/FADH2 + O2 -> H2O + ca. 28-34 ATP"]
    G -.->|"ohne O2"| GA["Gärung (Zytoplasma): Regeneration von NAD+ -> Ethanol oder Lactat (nur 2 ATP)"]
```

### Die 4 Schritte im Detail (pro 1 Molekül Glucose)

| Schritt | Reaktionsort | Edukte | Produkte | ATP-Gewinn |
| :--- | :--- | :--- | :--- | :---: |
| **1. Glykolyse** | Zytoplasma | 1 Glucose ($\text{C}_6$) | 2 Pyruvat ($\text{C}_3$), $2\,\text{NADH}+\text{H}^+$ | **2 ATP** (netto: 2 investiert, 4 gewonnen) |
| **2. Oxidative Decarboxylierung** | Mitochondrien-Matrix | 2 Pyruvat ($\text{C}_3$) | 2 Acetyl-CoA ($\text{C}_2$), $2\,\text{CO}_2$, $2\,\text{NADH}+\text{H}^+$ | **0 ATP** |
| **3. Citratzyklus** (2 Durchläufe!) | Mitochondrien-Matrix | 2 Acetyl-CoA ($\text{C}_2$) | $4\,\text{CO}_2$, $6\,\text{NADH}+\text{H}^+$, $2\,\text{FADH}_2$ | **2 ATP** (via GTP) |
| **4. Atmungskette & Chemiosmose** | Innere Mitochondrienmembran | $10\,\text{NADH}+\text{H}^+$, $2\,\text{FADH}_2$, $6\,\text{O}_2$ | $6\,\text{H}_2\text{O}$, $10\,\text{NAD}^+$, $2\,\text{FAD}$ | **ca. 28–34 ATP** *(Lehrbuchwert meist 32 oder 38 total)* |

#### Wie funktioniert die Atmungskette (Oxidative Phosphorylierung)?
1. **Elektronentransport:** $\text{NADH}+\text{H}^+$ und $\text{FADH}_2$ geben ihre energiereichen Elektronen an Proteinkomplexe (Komplexe I–IV) in der inneren Mitochondrienmembran ab. Die Elektronen wandern schrittweise von Komplex zu Komplex bis zum **terminalen Elektronenakzeptor Sauerstoff ($\text{O}_2$)**, der zusammen mit Protonen zu **Wasser ($\text{H}_2\text{O}$)** reduziert wird. *(Deshalb müssen wir atmen! Ohne $\text{O}_2$ staut sich die gesamte Kette zurück!)*
2. **Aufbau eines Protonengradienten:** Die beim Elektronentransport freiwerdende Energie nutzen die Proteinkomplexe, um **Protonen ($\text{H}^+$)** aus der Matrix in den **Intermembranraum** zu pumpen → dort entsteht ein niedriger pH-Wert und eine positive Ladung (elektrochemischer Gradient).
3. **Chemiosmose (ATP-Synthase):** Die Protonen können nur durch einen einzigen Kanal – das Enzym **ATP-Synthase** – passiv zurück in die Matrix strömen. Dieser Protonenstrom treibt die ATP-Synthase wie eine Wassermühle an und presst $\text{ADP} + \text{P}_i$ zu **ATP** zusammen!

> [!info] Energiebilanz der Zellatmung
> Pro Glucosemolekül entstehen netto **32 ATP** (nach moderner Bilanz: $2{,}5\,\text{ATP}$ pro $\text{NADH}$, $1{,}5\,\text{ATP}$ pro $\text{FADH}_2$; in älteren Schweizer Lehrbüchern oft noch **38 ATP** mit $3\,\text{ATP}/\text{NADH}$ und $2\,\text{ATP}/\text{FADH}_2$). Der Wirkungsgrad liegt bei rund $35 - 40\,\%$ – der Rest wird als **Wärme** frei (hält unsere Körpertemperatur konstant).

---

## 4. Gärung (Anaerober Abbau ohne Sauerstoff)

Fehlt Sauerstoff ($\text{O}_2$), bricht die Atmungskette sofort ab. In der Folge staut sich $\text{NADH}+\text{H}^+$ an und es fehlt oxidiertes **$\text{NAD}^+$**. Ohne $\text{NAD}^+$ steht aber auch die **Glykolyse** still – die Zelle würde sterben!

**Einziger Zweck der Gärung:** Das in der Glykolyse gebildete $\text{NADH}+\text{H}^+$ wird wieder zu **$\text{NAD}^+$ regeneriert**, indem man die Elektronen auf Pyruvat (bzw. Acetaldehyd) überträgt. So kann wenigstens die Glykolyse weiterlaufen und **2 ATP pro Glucose** liefern!

1. **Milchsäuregärung** (z. B. Milchsäurebakterien in Joghurt; menschliche **Skelettmuskeln** bei intensiver Belastung / Sauerstoffschuld):
   $$\text{C}_6\text{H}_{12}\text{O}_6 \longrightarrow 2\,\text{C}_3\text{H}_6\text{O}_3\text{ (Lactat/Milchsäure)} \qquad (\text{Gewinn: } 2\,\text{ATP})$$
2. **Alkoholische Gärung** (z. B. Hefepilze beim Bierbrauen, Weinbau, Brotbacken – $\text{CO}_2$ lässt den Teig aufgehen!):
   $$\text{C}_6\text{H}_{12}\text{O}_6 \longrightarrow 2\,\text{C}_2\text{H}_5\text{OH}\text{ (Ethanol)} + 2\,\text{CO}_2 \qquad (\text{Gewinn: } 2\,\text{ATP})$$

---

## 5. Photosynthese (Aufbau von Glucose aus Lichtenergie)

**Gesamtgleichung der Photosynthese:**
$$6\,\text{CO}_2 + 6\,\text{H}_2\text{O} \xrightarrow{\text{Licht, Chlorophyll}} \text{C}_6\text{H}_{12}\text{O}_6 + 6\,\text{O}_2 \qquad (\Delta G^\circ \approx +2870\,\text{kJ/mol})$$

### Aufbau eines Laubblattes (Querschnitt von oben nach unten)
- **Cuticula:** Wachsschicht (Verdunstungsschutz).
- **Obere Epidermis:** Schutzschicht (durchsichtig, keine Chloroplasten).
- **Palisadengewebe:** Dicht gepackte, säulenförmige Zellen mit sehr vielen Chloroplasten → **Hauptort der Photosynthese**.
- **Schwammgewebe:** Lockeres Gewebe mit grossen Luftzwischenräumen (Interzellularen) für den Gasaustausch ($\text{CO}_2$, $\text{O}_2$, $\text{H}_2\text{O}$-Dampf). Enthält **Leitbündel** (**Xylem** transportiert Wasser/Mineralien von der Wurzel nach oben; **Phloem** transportiert Zucker von den Blättern in alle Pflanzenteile).
- **Untere Epidermis mit Spaltöffnungen (Stomata):** Zwei bohnenförmige **Schliesszellen** regulieren durch Turgoränderung die Öffnung der Spalte (Gasaustausch vs. Wasserverlust!).

### Die zwei Teilreaktionen im Chloroplasten

```mermaid
flowchart LR
    L["Lichtenergie + H2O"] --> LR["Lichtreaktion (Thylakoidmembran): Photolyse, O2-Abgabe, Elektronentransport"]
    LR -->|"ATP + NADPH+H+"| CZ["Calvin-Zyklus / Sekundärreaktion (Stroma): CO2-Fixierung durch RuBisCO"]
    CO2["CO2 aus Luft"] --> CZ
    CZ -->|"ADP + NADP+"| LR
    CZ --> GL["Glucose (C6H12O6)"]
```

#### 1. Lichtabhängige Reaktion (Primärreaktion) – an der Thylakoidmembran
- **Lichtabsorption:** Chlorophyll a/b und Carotinoide in den **Photosystemen II und I (PS II & PS I)** absorbieren vor allem **blaues und rotes Licht** (grünes Licht wird reflektiert → deshalb erscheinen Blätter grün = *Grünlücke*!).
- **Photolyse des Wassers (am PS II):** Lichtenergie schlägt Elektronen aus dem Chlorophyll von PS II. Die entstehende Elektronenlücke wird durch die Spaltung von Wasser geschlossen:
  $$2\,\text{H}_2\text{O} \longrightarrow \text{O}_2 + 4\,\text{H}^+ + 4\,e^-$$
  *(Merke: Der freigesetzte Sauerstoff $\text{O}_2$ stammt zu 100 % aus dem **Wasser**, NICHT aus dem $\text{CO}_2$!)*
- **Elektronentransportkette & Chemiosmose:** Die Elektronen wandern von PS II über eine Transportkette zu PS I (dort erneute Lichtanregung) und schliesslich auf **$\text{NADP}^+$**, sodass **$\text{NADPH} + \text{H}^+$** entsteht. Gleichzeitig werden Protonen in den **Thylakoidinnenraum** gepumpt → der Rückfluss über die **ATP-Synthase** ins Stroma liefert **ATP** (Photophosphorylierung).

#### 2. Lichtunabhängige Reaktion (Calvin-Zyklus / Sekundärreaktion) – im Stroma
Nutzt das ATP und $\text{NADPH}+\text{H}^+$ aus der Lichtreaktion, um $\text{CO}_2$ zu Glucose aufzubauen (läuft auch ohne direktes Licht, solange ATP/NADPH vorhanden sind):
1. **$\text{CO}_2$-Fixierung:** Das häufigste Enzym der Erde, **RuBisCO**, bindet $\text{CO}_2$ an den $\text{C}_5$-Körper **Ribulose-1,5-bisphosphat (RuBP)**. Der instabile $\text{C}_6$-Körper zerfällt sofort in zwei $\text{C}_3$-Moleküle (3-Phosphoglycerat, PGS).
2. **Reduktion:** Unter Verbrauch von **ATP** und **$\text{NADPH}+\text{H}^+$** wird PGS zu energiereichem **Glycerinaldehyd-3-phosphat (G3P / GAP)** reduziert. Aus 6 fixierten $\text{CO}_2$ werden 2 Moleküle G3P abgezweigt und zu **1 Molekül Glucose ($\text{C}_6\text{H}_{12}\text{O}_6$)** zusammengesetzt.
3. **Regeneration:** Die restlichen 10 Moleküle G3P werden unter ATP-Verbrauch wieder zu 6 Molekülen RuBP ($\text{C}_5$) regeneriert → der Zyklus schliesst sich.

### Abhängigkeit der Photosyntheserate von Umweltfaktoren (Prinzip des limitierenden Faktors)
1. **Lichtintensität:** Bei Dunkelheit ist die Netto-$\text{O}_2$-Produktion negativ (Pflanze betreibt nur Zellatmung!). Steigt das Licht, steigt die Photosynthese bis zum **Lichtkompensationspunkt** (Photosynthese = Zellatmung, Netto-Gasaustausch = 0). Danach steigt sie weiter bis zur **Lichtsättigung** (dann limitiert meist $\text{CO}_2$ oder die Temperatur).
2. **$\text{CO}_2$-Konzentration:** In der Luft liegt $\text{CO}_2$ bei ca. $0{,}04\,\%$, was oft der limitierende Faktor ist. Erhöhung auf $0{,}1\,\%$ steigert die Photosyntheserate deutlich (Sättigungskurve; genutzt in Gewächshäusern!).
3. **Temperatur:** Da der Calvin-Zyklus enzymatisch abläuft (v. a. RuBisCO), folgt er bei ausreichend Licht einer typischen **Enzym-Optimumkurve** (RGT-Regel bis ca. $25-35\,^\circ\text{C}$, danach Abfall durch Denaturierung). Bei Schwachlicht hat Temperatur kaum Einfluss, weil die physikalische Lichtreaktion temperaturunabhängig ist!

> [!warning] Häufige Prüfungsfehler
> 1. **Woher kommt der $\text{O}_2$ bei der Photosynthese?** Immer aus der Photolyse von **Wasser ($\text{H}_2\text{O}$)**, niemals aus $\text{CO}_2$!
> 2. **Zweck der Gärung:** Die Gärung selbst produziert **kein ATP**! Das ATP (2 pro Glucose) stammt allein aus der Glykolyse. Die Gärung dient ausschliesslich der **Regeneration von $\text{NAD}^+$**.
> 3. **Lichtkompensationspunkt:** Hier ist die Photosyntheserate **nicht null**, sondern exakt **gleich gross wie die Zellatmungsrate**!

---

## 💡 Musterbeispiele

> [!example] Musterbeispiel 1: Methanolvergiftung und kompetitive Hemmung
> **Aufgabe:** Das Enzym *Alkoholdehydrogenase (ADH)* in der Leber baut Ethanol ($\text{C}_2\text{H}_5\text{OH}$) zu relativ harmlosem Ethanal ab. Leider setzt ADH auch Methanol ($\text{CH}_3\text{OH}$, z. B. aus gepanschtem Schnaps) um – dabei entsteht jedoch giftiges Methanal und Ameisensäure (führt zur Erblindung/Tod). In der Notfallmedizin verabreicht man bei einer Methanolvergiftung hochdosiert **Ethanol** (Trinkalkohol). Erkläre den biochemischen Mechanismus.
>
> **Lösung:**
> 1. **Mechanismus:** Ethanol und Methanol sind strukturell sehr ähnlich und binden beide am **aktiven Zentrum** der Alkoholdehydrogenase (ADH). Ethanol wirkt hier als **kompetitiver Hemmstoff** gegenüber Methanol (und hat zudem eine deutlich höhere Affinität / kleineren $K_M$-Wert zur ADH).
> 2. **Wirkung:** Durch die hohe Ethanolkonzentration verdrängt Ethanol das Methanol aus den aktiven Zentren der ADH.
> 3. **Folge:** Methanol wird nicht mehr zu giftiger Ameisensäure umgewandelt, sondern kann unverändert über die Nieren und Lunge ausgeschieden werden.

> [!example] Musterbeispiel 2: Wirkungsweise von Entkopplern (z. B. DNP / Braunes Fettgewebe)
> **Aufgabe:** Die Substanz *2,4-Dinitrophenol (DNP)* macht die innere Mitochondrienmembran für Protonen ($\text{H}^+$) frei durchlässig. Welche Auswirkungen hat DNP auf (a) die ATP-Produktion, (b) den Sauerstoffverbrauch und (c) die Körpertemperatur?
>
> **Lösung:**
> a) **ATP-Produktion bricht stark ein:** Da $\text{H}^+$-Ionen direkt durch die Membran zurück in die Matrix fliessen ("Kurzschluss"), bricht der Protonengradient zusammen. Die ATP-Synthase wird nicht mehr angetrieben.
> b) **Sauerstoffverbrauch steigt massiv an:** Da die Zelle verzweifelt versucht, den ATP-Mangel auszugleichen (und der Gegendruck des Protonengradienten wegfällt), laufen Glykolyse, Citratzyklus und Elektronentransportkette auf Hochtouren → maximaler $\text{O}_2$-Verbrauch.
> c) **Körpertemperatur steigt gefährlich an (Fieber/Überhitzung):** Die gesamte Energie des Protonengradienten, die sonst in ATP gespeichert würde, wird direkt als **Wärme** freigesetzt. *(Genau dieses Prinzip nutzen Neugeborene und Winterschläfer kontrolliert im "braunen Fettgewebe" über das Protein Thermogenin zur Wärmeerzeugung!)*

---

## ✍️ Übungsaufgaben

> [!question] Aufgabe 1: Enzymkinetik interpretieren
> Ein Enzym zeigt ohne Hemmstoff $v_{\max} = 120\,\mu\text{mol/min}$ und $K_M = 4\,\text{mmol/L}$. Nach Zugabe von Stoff X misst man $v_{\max} = 120\,\mu\text{mol/min}$ und $K_M = 12\,\text{mmol/L}$. Nach Zugabe von Stoff Y misst man $v_{\max} = 60\,\mu\text{mol/min}$ und $K_M = 4\,\text{mmol/L}$.
> Bestimme für X und Y jeweils die Art der Enzymhemmung und begründe.
>
> > [!success]- Lösung anzeigen
> > - **Stoff X:** **Kompetitive Hemmung**. Begründung: $v_{\max}$ bleibt unverändert (bei sehr viel Substrat wird X verdrängt), aber $K_M$ steigt von $4$ auf $12\,\text{mmol/L}$ (man braucht dreimal so viel Substrat für die halbe Maximalgeschwindigkeit).
> > - **Stoff Y:** **Nicht-kompetitive (allosterische) Hemmung**. Begründung: $v_{\max}$ sinkt auf die Hälfte (die Hälfte der Enzymmoleküle ist effektiv ausgeschaltet und kann auch durch Substratüberschuss nicht reaktiviert werden), während die verbleibenden aktiven Enzyme ihre normale Affinität behalten ($K_M$ unverändert).

> [!question] Aufgabe 2: Vergleich Zellatmung vs. Milchsäuregärung beim 400-m-Sprint
> Warum müssen Muskeln bei einem maximalen 400-m-Sprint auf Milchsäuregärung umschalten, und wie viel mehr Glucose muss der Muskel pro gewonnenem ATP-Molekül bei der Gärung im Vergleich zur Zellatmung (Annahme: 32 ATP) verbrauchen?
>
> > [!success]- Lösung anzeigen
> > Bei maximaler Belastung kann der Blutkreislauf nicht schnell genug $\text{O}_2$ in die Muskelfasern liefern. Um weiterhin rasch ATP über die Glykolyse zu gewinnen, regeneriert der Muskel $\text{NAD}^+$ über die Milchsäuregärung.
> > **Verhältnis:** Zellatmung liefert $32\,\text{ATP/Glucose}$, Gärung nur $2\,\text{ATP/Glucose}$. Der Muskel muss bei der Gärung also **16-mal so viel Glucose** verbrauchen, um dieselbe Menge ATP zu erzeugen!

> [!question] Aufgabe 3: Experiment mit schwerem, stabilem Sauerstoff-Isotop ($^{18}\text{O}$)
> Um die Herkunft des Sauerstoffs bei der Photosynthese zu klären, wurden zwei Gruppen von Grünalgen belichtet:
> - Gruppe A erhielt normales $\text{CO}_2$, aber mit schwerem Sauerstoff markiertes Wasser ($\text{H}_2^{18}\text{O}$).
> - Gruppe B erhielt markiertes $\text{C}^{18}\text{O}_2$, aber normales Wasser ($\text{H}_2^{16}\text{O}$).
> In welcher Gruppe enthält das freigesetzte Sauerstoffgas $\text{O}_2$ das Isotop $^{18}\text{O}$, und wo landet das $^{18}\text{O}$ in Gruppe B?
>
> > [!success]- Lösung anzeigen
> > - **Gruppe A:** Das freigesetzte $\text{O}_2$-Gas besteht aus $^{18}\text{O}_2$, weil der Sauerstoff ausschliesslich bei der **Photolyse des Wassers** in der Lichtreaktion entsteht.
> > - **Gruppe B:** Das freigesetzte $\text{O}_2$-Gas ist normales $^{16}\text{O}_2$. Das $^{18}\text{O}$ aus dem $\text{C}^{18}\text{O}_2$ wird im **Calvin-Zyklus** in die **Glucose** (und in dabei entstehendes Reaktionswasser) eingebaut.

> [!question] Aufgabe 4: Engelmanns Bakterienversuch (1882)
> Der Botaniker Engelmann zerlegte weisses Licht mit einem Prisma in seine Spektralfarben (Violett bis Rot) und beleuchtete damit eine fadenförmige Grünalge im Wasser. Dazu gab er sauerstoffliebende (aerobe) Bakterien. Wo sammelten sich die meisten Bakterien an, und wo die wenigsten? Begründe!
>
> > [!success]- Lösung anzeigen
> > Die meisten Bakterien sammelten sich im **blauen** (ca. $430-450\,\text{nm}$) und **roten** (ca. $650-680\,\text{nm}$) Spektralbereich an, die wenigsten im **grünen** Bereich (ca. $500-560\,\text{nm}$).
> > **Begründung:** Chlorophyll absorbiert besonders stark blaues und rotes Licht → dort ist die Photosyntheserate und somit die $\text{O}_2$-Produktion am höchsten, was die aeroben Bakterien anlockt. Grünes Licht wird kaum absorbiert (*Grünlücke*) → kaum $\text{O}_2$-Bildung.

---

## 🧠 Active Recall (Selbsttest)

#flashcards

**Ändert ein Enzym die freie Reaktionsenthalpie $\Delta G$ oder die Aktivierungsenergie $E_A$?** :: Nur die **Aktivierungsenergie $E_A$** (wird gesenkt). $\Delta G$ und das Gleichgewicht bleiben unverändert.
**Warum fällt die Enzymaktivität bei hohen Temperaturen steil ab, während sie bei $0\,^\circ\text{C}$ nur langsam gegen null geht?** :: Bei Hitze erfolgt eine irreversible **Denaturierung** (Zerstörung der Raumstruktur); bei Kälte sinkt lediglich die Teilchenbewegung (reversibel).
**Was bedeutet ein sehr kleiner $K_M$-Wert eines Enzyms?** :: Sehr **hohe Affinität** zum Substrat (bereits eine geringe Substratkonzentration reicht für $\frac{1}{2}\,v_{\max}$).
**Wo in der Zelle finden die vier Schritte der Zellatmung statt?** :: Glykolyse im **Zytoplasma**; oxidative Decarboxylierung & Citratzyklus in der **Mitochondrien-Matrix**; Atmungskette an der **inneren Mitochondrienmembran**.
**Welche Rolle spielt Sauerstoff ($\text{O}_2$) in der Zellatmung?** :: Er ist der **terminale Elektronenakzeptor** am Ende der Atmungskette (wird mit $\text{H}^+$ zu $\text{H}_2\text{O}$ reduziert).
**Was sind die Produkte der Lichtreaktion der Photosynthese, die direkt im Calvin-Zyklus benötigt werden?** :: **ATP** und **$\text{NADPH} + \text{H}^+$** (zudem entsteht $\text{O}_2$ als Nebenprodukt, das abgegeben wird).
**Welches Enzym fixiert $\text{CO}_2$ im Calvin-Zyklus, und wo befindet es sich?** :: **RuBisCO**, im **Stroma** der Chloroplasten.
**Was versteht man unter dem Lichtkompensationspunkt einer Pflanze?** :: Die Lichtintensität, bei der die Photosyntheserate exakt gleich gross ist wie die Zellatmungsrate (Netto-$\text{O}_2$- und $\text{CO}_2$-Austausch = 0).

---

## 🔗 Vernetzungen

- **Biologie:** [[01_Zellbiologie_und_Biomembranen]] (Aufbau von Mitochondrien & Chloroplasten), [[05_Humanbiologie_Kreislauf_Atmung_Verdauung]] (Verdauungsenzyme & Sauerstofftransport), [[09_Oekologie_und_Stoffkreislaeufe]] (Kohlenstoffkreislauf & Primärproduktion)
- **Chemie:** [[04_Reaktionskinetik_Energetik_und_Gleichgewicht]] (Katalysatoren, Aktivierungsenergie, RGT-Regel), [[05_Saeuren_Basen_pH_und_Puffer]] (pH-Wert), [[06_Redoxreaktionen_und_Elektrochemie]] (Redoxreaktionen bei Atmung & Photosynthese), [[08_Biomolekuele_und_Kunststoffe]] (Proteinstruktur & Kohlenhydrate)
- **Mathematik:** [[02_Funktionen_und_Funktionsklassen]] (Sättigungsfunktionen)
