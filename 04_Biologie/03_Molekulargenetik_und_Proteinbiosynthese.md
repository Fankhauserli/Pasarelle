---
title: "03 Molekulargenetik und Proteinbiosynthese"
subject: "Biologie"
chapter: 3
tags:
  - passerelle2027
  - biologie
  - molekulargenetik
  - dna
  - proteinbiosynthese
  - mutationen
bm_gap: "sehr hoch"
status: "offen"
estimated_hours: 14
---

[[02_Enzyme_und_Stoffwechsel_Atmung_Photosynthese|⬅️ Kapitel 2]] | [[00_MOC_Biologie|🧬 MOC Biologie]] | [[04_Klassische_Genetik_Meiose_und_Gentechnik|Kapitel 4 ➡️]] | [[00_HOME_Passerelle_2027|🏠 Home]]

# 🧬 03 Molekulargenetik und Proteinbiosynthese

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP02_Biologie_Genetik_DNA_und_Gentechnik|EP02: DNA, Proteinbiosynthese, Mendel & CRISPR]]
> ![[EP02_Biologie_Genetik_DNA_und_Gentechnik.mp3]]

> [!abstract] 🖼️ Visuelle Übersicht: Proteinbiosynthese (Transkription & Translation)
> ![[Grafik_Bio_DNA_Proteinbiosynthese.jpg]]

> [!tip] GIBB Technische BM (TALS) Kontext
> Die Molekulargenetik ist wie **Informatik auf molekularer Ebene**! Du hast zwar kein Vorwissen aus der TALS (**Gap: sehr hoch**), aber als Techniker:in wirst du die Logik sofort durchschauen: Die **DNA** ist die schreibgeschützte Festplatte mit dem Quellcode (4 Zeichen: A, T, G, C), die **mRNA** ist eine temporäre Arbeitskopie, die **Codesonne** ist die Übersetzungstabelle (3 Basen = 1 Aminosäure), und die **Ribosomen** sind die 3D-Drucker, die daraus fertige Proteine bauen. Mutationen sind schlicht Bit-Flips oder Bit-Shifts im Code!

---

## 🎯 Lernziele (SMK-Richtlinien)

- [ ] Den chemischen Aufbau von **DNA** und **RNA** (Nukleotide, Zucker-Phosphat-Rückgrat, komplementäre Basenpaarung, Antiparallelität $5' \rightarrow 3'$) präzise beschreiben können.
- [ ] Den Mechanismus der **semikonservativen DNA-Replikation** inkl. aller Enzyme (Helicase, Primase, DNA-Polymerase III, Ligase) sowie **Leitstrang** und **Folgestrang (Okazaki-Fragmente)** erklären können.
- [ ] Die Schritte der **Proteinbiosynthese** (**Transkription**, **mRNA-Prozessierung/Spleissen** bei Eukaryoten, **Translation** an Ribosomen mit tRNA) detailliert darstellen können.
- [ ] Den **genetischen Code** (Eigenschaften: Triplett, eindeutig, degeneriert, kommafrei, universell) charakterisieren und sicher DNA-Sequenzen über mRNA mithilfe der **Codesonne** in Aminosäuresequenzen übersetzen können.
- [ ] Die **Genregulation bei Prokaryoten** anhand des **Operon-Modells** (Substratinduktion am *lac*-Operon, Endproduktrepression am *trp*-Operon) erklären können.
- [ ] **Genmutationen** (Punktmutationen: stumm, Missense, Nonsense; Rastermutationen: Insertion, Deletion), **Chromosomen-** und **Genommutationen** unterscheiden und ihre Folgen für Proteine vorhersagen können.

---

## 1. Aufbau von DNA und RNA

Nukleinsäuren sind Ketten (Polymere) aus einzelnen Bausteinen, den **Nukleotiden**. Jedes Nukleotid besteht aus drei Teilen:
1. Einer **Phosphatgruppe** (am $5'$-C-Atom des Zuckers).
2. Einem **Pentose-Zucker** (5 C-Atome: **Desoxyribose** in der DNA, **Ribose** in der RNA).
3. Einer **organischen Base** (am $1'$-C-Atom): Adenin (**A**), Thymin (**T** – nur DNA), Uracil (**U** – nur RNA), Guanin (**G**), Cytosin (**C**).

### Die DNA-Doppelhelix (Watson & Crick, 1953)
- **Zucker-Phosphat-Rückgrat (aussen):** Die Phosphatgruppe am $5'$-C-Atom eines Nukleotids bindet kovalent an die OH-Gruppe am $3'$-C-Atom des nächsten Zuckers. Dadurch hat jeder Strang eine eindeutige Richtung: ein **$5'$-Ende** (freie Phosphatgruppe) und ein **$3'$-Ende** (freie OH-Gruppe).
- **Antiparallelität:** Die beiden DNA-Stränge verlaufen genau gegenläufig: Ein Strang von $5' \rightarrow 3'$, der Partnerstrang von $3' \rightarrow 5'$.
- **Komplementäre Basenpaarung (innen):** Die Basen ragen nach innen und bilden spezifische **Wasserstoffbrückenbindungen** (H-Brücken):
  - **Adenin (A) $\leftrightarrow$ Thymin (T):** **2 Wasserstoffbrücken**
  - **Guanin (G) $\leftrightarrow$ Cytosin (C):** **3 Wasserstoffbrücken** *(GC-reiche DNA ist daher thermisch stabiler / hat eine höhere Schmelztemperatur!)*

| Merkmal | DNA (Desoxyribonukleinsäure) | RNA (Ribonukleinsäure) |
| :--- | :--- | :--- |
| **Zucker** | Desoxyribose (ein O-Atom weniger am $2'$-C) | Ribose (OH-Gruppe am $2'$-C) |
| **Basen** | A, **T**, G, C | A, **U (Uracil)**, G, C |
| **Struktur** | Meist **Doppelstrang** (Doppelhelix), sehr lang & stabil | Meist **Einzelstrang**, kurz & kurzlebig |
| **Vorkommen (Euk.)** | Zellkern (sowie Mitochondrien & Chloroplasten) | Zellkern und Zytoplasma |
| **Funktion** | Langfristiger Informationsspeicher | Arbeitskopie (**mRNA**), Adapter (**tRNA**), Ribosomen-Bestandteil (**rRNA**) |

---

## 2. Semikonservative DNA-Replikation

Vor jeder Zellteilung (in der **S-Phase** der Interphase) muss die gesamte DNA exakt verdoppelt werden. Im **Meselson-Stahl-Experiment (1958)** wurde bewiesen, dass die Replikation **semikonservativ** verläuft: Jede neue DNA-Doppelhelix besteht aus **einem alten (elterlichen) Originalstrang** und **einem neu synthetisierten Tochterstrang**.

### Ablauf an der Replikationsgabel (Enzyme & Problem der Antiparallelität!)

> [!info] Goldene Regel aller DNA- und RNA-Polymerasen
> **Polymerasen können neue Nukleotide ausschliesslich am freien $3'$-Ende anhängen!**
> Deshalb erfolgt jede Neusynthese streng in **$5' \rightarrow 3'$-Richtung** (und die Matrize wird entsprechend in $3' \rightarrow 5'$-Richtung abgelesen).

1. **Entwindung (Helicase):** Das Enzym **Helicase** löst unter ATP-Verbrauch die Wasserstoffbrücken zwischen den Basen und öffnet die Doppelhelix wie einen Reissverschluss (**Replikationsgabel**). Topoisomerase verhindert ein Verdrillen davor.
2. **Startpunkt (Primase):** Die DNA-Polymerase kann nicht "aus dem Nichts" beginnen, sie braucht ein freies $3'$-Ende. Deshalb setzt das Enzym **Primase** zunächst ein kurzes RNA-Startstück (einen **Primer**) an die Matrize.
3. **Synthese (DNA-Polymerase III):** Verknüpft freie Nukleotide komplementär zur Matrize in $5' \rightarrow 3'$-Richtung. Wegen der Antiparallelität entstehen zwei unterschiedliche Stränge:
   - **Leitstrang (Leading Strand):** Die Matrize läuft $3' \rightarrow 5'$ in Richtung der sich öffnenden Gabel → die DNA-Polymerase III kann **kontinuierlich** in einem Stück hinter der Helicase her synthetisieren.
   - **Folgestrang (Lagging Strand):** Die Matrize läuft $5' \rightarrow 3'$ in Gabelrichtung → die DNA-Polymerase III muss **diskontinuierlich** (stückweise, weg von der Gabel) arbeiten! Es werden immer wieder neue RNA-Primer gesetzt und kurze DNA-Abschnitte, sogenannte **Okazaki-Fragmente**, synthetisiert.
4. **Fertigstellung (DNA-Polymerase I & Ligase):** Die **DNA-Polymerase I** entfernt die RNA-Primer und ersetzt sie durch DNA-Nukleotide. Zuletzt verknüpft das Enzym **DNA-Ligase** die noch offenen Lücken im Zucker-Phosphat-Rückgrat zwischen den Okazaki-Fragmenten zu einem durchgehenden Strang.

*(Die DNA-Polymerase besitzt zudem eine **Proofreading-/Korrekturlesefunktion**: Fehlerrate sinkt auf ca. $1$ Fehler pro $10^9$ Basen!)*

---

## 3. Proteinbiosynthese (Vom Gen zum Protein)

Das **zentrale Dogma der Molekularbiologie** beschreibt den Informationsfluss in jeder Zelle:

```mermaid
flowchart LR
    DNA["DNA (Zellkern)"] -->|"1. Transkription (RNA-Polymerase)"| PM["prä-mRNA"]
    PM -->|"2. Prozessierung (Capping, Poly-A, Spleissen)"| M["reife mRNA"]
    M -->|"Kernpore ins Zytoplasma"| T["3. Translation (Ribosom + tRNA)"]
    T --> P["Polypeptidkette -> Faltung -> funktionelles Protein"]
```

### Schritt 1: Transkription (Abschreiben der DNA in mRNA)
- **Initiation:** Die **RNA-Polymerase** bindet an eine spezifische Startsequenz vor dem Gen, den **Promotor** (z. B. TATA-Box), und öffnet die DNA lokal.
- **Elongation:** Nur einer der beiden DNA-Stränge wird abgelesen – der **codogene Strang (Matrizenstrang, $3' \rightarrow 5'$)**! Die RNA-Polymerase baut komplementär dazu die **mRNA** in **$5' \rightarrow 3'$-Richtung** auf (mit **U** statt T gegenüber von A!).
  - *Tipp:* Der andere, nicht abgelesene DNA-Strang (**nicht-codogener Strang / Sinnstrang, $5' \rightarrow 3'$) hat exakt dieselbe Basensequenz wie die fertige mRNA** (nur mit T statt U)!
- **Termination:** Bei einer Stoppsequenz (**Terminator**) löst sich die RNA-Polymerase, die DNA schliesst sich wieder, die mRNA ist frei.

### Schritt 2: mRNA-Prozessierung (NUR bei Eukaryoten!)
Bei Prokaryoten beginnt die Translation sofort an der mRNA (kein Zellkern). Bei Eukaryoten entsteht zunächst eine unreife **prä-mRNA**, die im Zellkern dreifach bearbeitet wird:
1. **Capping ($5'$-Kappe):** Modifiziertes Guanin am $5'$-Ende schützt vor Abbau und hilft beim Andocken am Ribosom.
2. **Polyadenylierung (Poly-A-Schwanz):** Bis zu 250 Adenin-Nukleotide am $3'$-Ende (Schutz vor enzymatischem Abbau, Export aus dem Kern).
3. **Spleissen (Splicing):** Eukaryotische Gene enthalten codierende Abschnitte (**Exons**) und nicht-codierende Zwischenstücke (**Introns**). Das Spleissosom schneidet die **Introns heraus** und klebt die **Exons** zusammen.
   - **Alternatives Spleissen:** Durch unterschiedliche Kombinationen der Exons kann **ein einziges Gen mehrere verschiedene Proteine** codieren! (Erklärt, warum der Mensch mit nur ca. $20\,000$ Genen über $100\,000$ verschiedene Proteine bildet!)

### Schritt 3: Der genetische Code
Wie werden 4 Basen (A, U, G, C) in 20 verschiedene Aminosäuren übersetzt?
- 1 Base = $4^1 = 4$ Kombinationen (zu wenig).
- 2 Basen = $4^2 = 16$ Kombinationen (zu wenig).
- **3 Basen (Triplett / Codon)** = **$4^3 = 64$ Kombinationen** → reicht für alle 20 Aminosäuren plus Stoppsignale!

**Die 5 Eigenschaften des genetischen Codes:**
1. **Triplett-Code:** Jeweils 3 Basen auf der mRNA bilden ein **Codon**.
2. **Eindeutig:** Ein bestimmtes Codon codiert immer für genau **eine** bestimmte Aminosäure (z. B. `AUG` = Startcodon & Methionin).
3. **Degeneriert (redundant):** Da es 61 sinnvolle Codons für nur 20 Aminosäuren gibt, werden die meisten Aminosäuren durch **mehrere** Codons codiert (oft variiert die 3. Base → *Wobble-Effekt*, schützt vor Punktmutationen!).
4. **Kommafrei & nicht überlappend:** Die Basen werden lückenlos hintereinander im festen **Leseraster** abgelesen.
5. **Universell:** Fast alle Lebewesen (vom Bakterium bis zum Menschen) verwenden exakt denselben Code! *(Ermöglicht erst Gentechnik, z. B. menschliches Insulin in Bakterien!)*

> [!info] Wichtige Codons auswendig kennen
> - **Startcodon:** `5'-AUG-3'` (codiert für Methionin, Met)
> - **Stoppcodons (3 Stück):** `UAA`, `UAG`, `UGA` (codieren für **keine** Aminosäure → brechen die Translation ab!)
> - **Codesonne ablesen:** Immer von **innen ($5'$) nach aussen ($3'$)** und immer die **mRNA-Sequenz** verwenden (niemals die DNA oder tRNA direkt!).

### Schritt 4: Translation (Übersetzung in ein Protein)
Findet an den **Ribosomen** im Zytoplasma statt. Die Vermittler sind **tRNA-Moleküle** (Transfer-RNA, kleeblattförmig): Sie tragen unten ein zum mRNA-Codon komplementäres **Anticodon** und oben die genau passende **Aminosäure** (beladen durch spezifische Aminoacyl-tRNA-Synthetasen).

Ein Ribosom besitzt drei Bindungsstellen: **A-Stelle** (Aminoacyl/Ankunft), **P-Stelle** (Peptidyl/Polypeptidkette) und **E-Stelle** (Exit/Ausgang).
1. **Initiation:** Kleine ribosomale Untereinheit bindet an die mRNA und sucht das Startcodon **`AUG`**. Die Start-tRNA (Anticodon `UAC`, beladen mit Methionin) dockt an, die grosse Untereinheit schliesst sich an → Start-tRNA sitzt in der **P-Stelle**.
2. **Elongation:**
   - Die nächste passende beladene tRNA dockt an der freien **A-Stelle** an.
   - Das Ribosom knüpft eine **Peptidbindung** zwischen der Aminosäure(kette) an der P-Stelle und der neuen Aminosäure an der A-Stelle.
   - Das Ribosom rückt genau **ein Triplett (3 Basen)** in $5' \rightarrow 3'$-Richtung weiter: Die leere tRNA rutscht in die **E-Stelle** und verlässt das Ribosom; die tRNA mit der wachsenden Kette rutscht in die **P-Stelle**; die **A-Stelle** ist wieder frei für die nächste tRNA.
3. **Termination:** Erreicht das Ribosom ein **Stoppcodon** (`UAA`, `UAG`, `UGA`), bindet keine tRNA, sondern ein **Release-Faktor** (Protein). Die fertige Polypeptidkette wird freigesetzt und faltet sich in ihre dreidimensionale Struktur; das Ribosom zerfällt in seine Untereinheiten.

---

## 4. Genregulation bei Prokaryoten (Operon-Modell)

Bakterien verschwenden keine Energie: Sie produzieren Enzyme nur dann, wenn sie wirklich gebraucht werden. Bei Prokaryoten liegen funktionell zusammengehörige **Strukturgene** direkt hintereinander und werden gemeinsam über einen **Promotor** und einen davor/daneben liegenden **Operator** ("Schalter") gesteuert → diese Einheit nennt man **Operon** (Jacob & Monod, 1961). Ein entferntes **Regulatorgen** bildet ständig ein **Repressorprotein**.

| Typ | Beispiel | Zustand des Repressors (ohne Effektor) | Was passiert bei Zugabe des Stoffes? | Biologischer Sinn |
| :--- | :--- | :--- | :--- | :--- |
| **Substratinduktion** (Abbauweg) | ***lac*-Operon** (Abbau von Lactose) | **Aktiv!** Bindet am Operator → blockiert RNA-Polymerase → **Gen AUS**. | **Lactose** bindet als *Induktor* an den Repressor → dieser wird **inaktiv** und löst sich → **Gen AN** (Enzyme werden gebaut). | Abbau-Enzyme werden nur produziert, wenn das Substrat (Lactose) da ist! |
| **Endproduktrepression** (Aufbauweg) | ***trp*-Operon** (Synthese der Aminosäure Tryptophan) | **Inaktiv!** Kann nicht am Operator binden → **Gen AN** (Tryptophan wird produziert). | Überschüssiges **Tryptophan** bindet als *Corepressor* an den Repressor → dieser wird **aktiv**, blockiert den Operator → **Gen AUS**. | Aufbau-Enzyme werden abgeschaltet, sobald genug Endprodukt vorhanden ist! |

---

## 5. Mutationen (Veränderungen im Erbgut)

Mutationen sind ungerichtete, sprunghafte Veränderungen der DNA (spontan durch Replikationsfehler oder ausgelöst durch **Mutagene** wie UV-Strahlung, Röntgenstrahlung, Chemikalien). **Nur Keimbahnmutationen** (in Ei-/Samenzellen) werden vererbt; somatische Mutationen (in Körperzellen) können z. B. zu Krebs führen.

### 5.1 Genmutationen (Veränderungen innerhalb eines einzelnen Gens)
1. **Punktmutation (Basenaustausch / Substitution):** Eine einzige Base wird ausgetauscht. Drei mögliche Folgen:
   - **Stumme (synonyme) Mutation:** Durch die Degeneriertheit des Codes codiert das neue Triplett für **dieselbe** Aminosäure → keine Auswirkung auf das Protein!
   - **Missense-Mutation (Fehlsinnmutation):** Das neue Triplett codiert für eine **andere** Aminosäure → Protein kann weniger aktiv oder defekt sein (Paradebeispiel: **Sichelzellanämie**, Austausch einer einzigen Base im Hämoglobin-Gen!).
   - **Nonsense-Mutation (Unsinnmutation):** Es entsteht vorzeitig ein **Stoppcodon** → verkürztes, meist völlig funktionsloses Protein!
2. **Rastermutation (Frameshift-Mutation):** Durch Einfügen (**Insertion**) oder Verlust (**Deletion**) von 1 oder 2 Basen (nicht durch 3 teilbar!) verschiebt sich ab dieser Stelle das gesamte **Leseraster**! Alle nachfolgenden Aminosäuren sind komplett falsch, oft entsteht rasch ein Stoppcodon → schwerwiegendste Genmutation! *(Werden genau 3 Basen gelöscht/eingefügt, fehlt/ergänzt sich nur 1 Aminosäure, das Raster bleibt erhalten.)*

### 5.2 Chromosomen- und Genommutationen
- **Chromosomenmutationen:** Strukturelle Veränderungen grösserer Chromosomenabschnitte: **Deletion** (Verlust), **Duplikation** (Verdopplung), **Inversion** (Umkehrung um $180^\circ$), **Translokation** (Verlagerung auf ein anderes Chromosom).
- **Genommutationen:** Veränderung der **Anzahl** ganzer Chromosomen (durch Fehlverteilung = **Nondisjunction** in der Meiose):
  - **Aneuploidie:** Einzelne Chromosomen zu viel oder zu wenig, z. B. **Trisomie 21** (Down-Syndrom: 47 Chromosomen), **Turner-Syndrom** (X0: 45 Chromosomen), **Klinefelter-Syndrom** (XXY: 47 Chromosomen).
  - **Polyploidie:** Vervielfachung ganzer Chromosomensätze ($3n, 4n$ – bei Pflanzen oft erwünscht für grössere Früchte, z. B. Weizen, Erdbeeren; beim Menschen tödlich).

> [!warning] Häufige Prüfungsfehler
> 1. **Strangverwechslung bei der Transkription:** Achte penibel auf $3'$ und $5'$! Der codogene Strang läuft $3' \rightarrow 5'$, die mRNA wird dazu komplementär in $5' \rightarrow 3'$ gebaut. Wenn die Prüfung dir den **codogenen Strang in $5' \rightarrow 3'$-Richtung** gibt, musst du ihn für das Ablesen erst umdrehen!
> 2. **Uracil vs. Thymin:** In der **mRNA und tRNA gibt es kein T** (nur U)! In der **DNA gibt es kein U** (nur T)!
> 3. **tRNA-Anticodon in der Codesonne nachschlagen:** **Todsünde!** In der Codesonne stehen ausschliesslich **mRNA-Codons** ($5' \rightarrow 3'$).

---

## 💡 Musterbeispiele

> [!example] Musterbeispiel 1: Komplette Proteinbiosynthese (DNA → mRNA → Protein)
> **Aufgabe:** Gegeben ist ein Ausschnitt des **codogenen DNA-Strangs**:
> `3' - T A C  G G A  C T T  A T C - 5'`
> a) Bestimme die Sequenz des nicht-codogenen DNA-Strangs, der mRNA und der zugehörigen tRNA-Anticodons.
> b) Übersetze in die Aminosäuresequenz (bekannte Codons: `AUG`=Met, `CCU`=Pro, `GAA`=Glu, `UAG`=Stopp).
>
> **Lösung:**
> 1. **Nicht-codogener DNA-Strang** (komplementär, antiparallel):
>    `5' - A T G  C C T  G A A  T A G - 3'`
> 2. **mRNA** (komplementär zum codogenen Strang, U statt T):
>    `5' - A U G  C C U  G A A  U A G - 3'`
>    *(Kontrolle: Identisch zum nicht-codogenen Strang mit U statt T!)*
> 3. **tRNA-Anticodons** (komplementär zur mRNA):
>    `3'-UAC-5'`, `3'-GGA-5'`, `3'-CUU-5'`, (kein tRNA für Stoppcodon `UAG`!)
> 4. **Aminosäuresequenz:**
>    **Met – Pro – Glu – [Stopp]** (Tripeptid aus 3 Aminosäuren).

> [!example] Musterbeispiel 2: Auswirkungen verschiedener Mutationen analysieren
> **Aufgabe:** Betrachte die mRNA aus Musterbeispiel 1: `5'-AUG CCU GAA UAG-3'` (Met–Pro–Glu–Stopp).
> Welche Mutationsart und welche Auswirkung auf das Protein entsteht, wenn:
> a) Die 6. Base (`U`) zu `C` mutiert (`CCC` codiert ebenfalls für Pro)?
> b) Die 7. Base (`G`) zu `U` mutiert (`UAA` = Stopp)?
> c) Zwischen der 3. und 4. Base ein zusätzliches `G` eingefügt wird (`GCC`=Ala, `UGA`=Stopp)?
>
> **Lösung:**
> a) Neue mRNA: `5'-AUG CCC GAA UAG-3'` → **Met–Pro–Glu–Stopp**. Da trotz Basenaustausch dieselbe Aminosäure (Pro) eingebaut wird, liegt eine **stumme Punktmutation** vor (keine Auswirkung dank Degeneriertheit des Codes).
> b) Neue mRNA: `5'-AUG CCU UAA UAG-3'` → **Met–Pro–[Stopp]**. Es liegt eine **Nonsense-Mutation** vor: Das Protein bricht vorzeitig ab und ist funktionslos.
> c) Neue mRNA: `5'-AUG GCC UGA AUA G-3'` → **Met–Ala–[Stopp]**. Es handelt sich um eine **Insertion (Rastermutation / Frameshift)**: Das Leseraster verschiebt sich ab dem 2. Codon komplett, es wird eine falsche Aminosäure (Ala) eingebaut und sofort ein vorzeitiges Stoppcodon (`UGA`) erzeugt.

---

## ✍️ Übungsaufgaben

> [!question] Aufgabe 1: Chargaff-Regeln (Basenzusammensetzung)
> Eine Analyse einer doppelsträngigen DNA-Probe ergibt einen Anteil von **$22\,\%$ Adenin**.
> a) Berechne die prozentualen Anteile von Thymin, Guanin und Cytosin.
> b) Warum ist diese Rechnung bei einer einzelsträngigen RNA nicht möglich?
>
> > [!success]- Lösung anzeigen
> > a) Da in doppelsträngiger DNA immer $A = T$ und $G = C$ gilt:
> > - **Thymin (T) = $22\,\%$** (zusammen $A + T = 44\,\%$).
> > - Für $G + C$ bleiben $100\,\% - 44\,\% = 56\,\%$.
> > - Da $G = C$, gilt: **Guanin (G) = $28\,\%$** und **Cytosin (C) = $28\,\%$**.
> > b) Eine einzelsträngige RNA besitzt keinen komplementären Partnerstrang; daher können die vier Basen in beliebigen Verhältnissen zueinander vorkommen.

> [!question] Aufgabe 2: DNA-Replikation – Leitstrang vs. Folgestrang
> Warum kann die DNA-Polymerase III an einer Replikationsgabel nur einen der beiden Stränge kontinuierlich synthetisieren, während der andere Strang stückweise (Okazaki-Fragmente) aufgebaut werden muss? Welche zwei weiteren Enzyme sind nötig, um aus den Okazaki-Fragmenten einen fertigen DNA-Strang zu machen?
>
> > [!success]- Lösung anzeigen
> > Die beiden Stränge der DNA-Doppelhelix sind **antiparallel** ($3' \rightarrow 5'$ und $5' \rightarrow 3'$). Da die DNA-Polymerase III neue Nukleotide **ausschliesslich in $5' \rightarrow 3'$-Richtung** anfügen kann, kann sie nur am Leitstrang kontinuierlich in Richtung der sich öffnenden Replikationsgabel arbeiten. Am gegenüberliegenden Folgestrang muss sie entgegen der Öffnungsrichtung immer wieder neu ansetzen, sobald die Helicase ein neues Stück freilegt.
> > Zur Fertigstellung entfernt die **DNA-Polymerase I** die RNA-Primer und ersetzt sie durch DNA, und die **DNA-Ligase** schliesst die Lücken im Zucker-Phosphat-Rückgrat.

> [!question] Aufgabe 3: Spleissen und Bakterien in der Gentechnik
> Ein menschliches Gen für ein Hormon ist $12\,000$ Basenpaare lang, das fertige Protein besteht aber nur aus $150$ Aminosäuren.
> a) Wie viele Basen codieren tatsächlich für die $150$ Aminosäuren (inkl. Stoppcodon)?
> b) Erkläre die riesige Differenz zu den $12\,000$ Basenpaaren.
> c) Warum scheitert es, wenn man dieses unveränderte menschliche Gen direkt in ein Bakterium (*E. coli*) einbaut?
>
> > [!success]- Lösung anzeigen
> > a) $150 \times 3\text{ Basen} + 3\text{ Basen (Stoppcodon)} = 453\text{ Basen}$.
> > b) Eukaryotische Gene enthalten sehr lange nicht-codierende **Introns** (sowie regulatorische Bereiche), die beim **Spleissen** aus der prä-mRNA herausgeschnitten werden. Nur die **Exons** bilden die reife mRNA.
> > c) Prokaryoten (Bakterien) besitzen **keine Introns und kein Spleissosom**! Sie würden die Introns einfach mitübersetzen und ein völlig unbrauchbares Protein erzeugen. (In der Gentechnik verwendet man daher intronfreie **cDNA**, siehe [[04_Klassische_Genetik_Meiose_und_Gentechnik]]!)

> [!question] Aufgabe 4: Mutation im *lac*-Operon
> Was passiert bei einem Bakterium mit der Produktion der Lactose-abbauenden Enzyme, wenn durch eine Mutation im Operator-Bereich der aktive Repressor **nicht mehr an den Operator binden** kann?
>
> > [!success]- Lösung anzeigen
> > Da der Repressor den Operator nicht mehr blockieren kann, kann die RNA-Polymerase das *lac*-Operon **dauerhaft (konstitutiv)** ablesen – selbst dann, wenn **gar keine Lactose** vorhanden ist. Das Bakterium verschwendet dadurch unnötig Energie und Aminosäuren.

---

## 🧠 Active Recall (Selbsttest)

#flashcards

**Wie viele Wasserstoffbrücken bestehen zwischen A–T und wie viele zwischen G–C?** :: A–T: **2** H-Brücken; G–C: **3** H-Brücken.
**In welcher Richtung synthetisieren DNA- und RNA-Polymerasen immer?** :: Ausschliesslich in **$5' \rightarrow 3'$-Richtung** (Matrize wird in $3' \rightarrow 5'$ gelesen).
**Nenne die Funktion von Helicase, Primase und Ligase bei der Replikation.** :: Helicase entwindet die Doppelhelix (trennt H-Brücken); Primase setzt den RNA-Primer (Startpunkt); Ligase verknüpft die Okazaki-Fragmente im Rückgrat.
**Was ist der Unterschied zwischen Exons und Introns?** :: **Exons** sind codierende Sequenzen, die in der reifen mRNA bleiben ("**ex**pressed"); **Introns** sind nicht-codierende Zwischenstücke, die beim Spleissen herausgeschnitten werden.
**Was bedeutet "der genetische Code ist degeneriert, aber eindeutig"?** :: **Eindeutig:** 1 Codon = immer genau 1 bestimmte Aminosäure. **Degeneriert:** 1 Aminosäure kann durch mehrere verschiedene Codons codiert werden.
**Was ist der Unterschied zwischen Substratinduktion (*lac*-Operon) und Endproduktrepression (*trp*-Operon)?** :: Beim *lac*-Operon ist der Repressor standardmässig **aktiv** (Gen AUS) und wird durch das Substrat Lactose inaktiviert (Gen AN). Beim *trp*-Operon ist er standardmässig **inaktiv** (Gen AN) und wird durch das Endprodukt Tryptophan aktiviert (Gen AUS).
**Warum ist eine Deletion von 1 Base viel schlimmer als eine Deletion von 3 Basen?** :: 1 Base erzeugt eine **Rastermutation (Frameshift)**, sodass alle nachfolgenden Tripletts falsch abgelesen werden. Bei 3 Basen geht nur genau 1 Aminosäure verloren, das Leseraster dahinter bleibt intakt.

---

## 🔗 Vernetzungen

- **Biologie:** [[01_Zellbiologie_und_Biomembranen]] (Zellkern, Ribosomen, S-Phase), [[04_Klassische_Genetik_Meiose_und_Gentechnik]] (Vererbung von Mutationen & Gentechnik/PCR), [[07_Immunsystem_und_Gesundheit]] (mRNA-Impfstoffe & Viren), [[08_Evolutionsbiologie_und_Artbildung]] (Mutationen als Rohstoff der Evolution)
- **Chemie:** [[02_Chemische_Bindungen_und_Molekuelgeometrie]] (Wasserstoffbrücken), [[08_Biomolekuele_und_Kunststoffe]] (Aufbau von Nukleinsäuren & Proteinen/Peptidbindung)
