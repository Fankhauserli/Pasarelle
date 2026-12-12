---
title: "04 Klassische Genetik, Meiose und Gentechnik"
subject: "Biologie"
chapter: 4
tags:
  - passerelle2027
  - biologie
  - genetik
  - meiose
  - mendel
  - stammbaumanalyse
  - gentechnik
bm_gap: "sehr hoch"
status: "offen"
estimated_hours: 13
---

[[03_Molekulargenetik_und_Proteinbiosynthese|⬅️ Kapitel 3]] | [[00_MOC_Biologie|🧬 MOC Biologie]] | [[05_Humanbiologie_Kreislauf_Atmung_Verdauung|Kapitel 5 ➡️]] | [[00_HOME_Passerelle_2027|🏠 Home]]

# 🧪 04 Klassische Genetik, Meiose und Gentechnik

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP02_Biologie_Genetik_DNA_und_Gentechnik|EP02: DNA, Proteinbiosynthese, Mendel & CRISPR]]
> ![[EP02_Biologie_Genetik_DNA_und_Gentechnik.mp3]]

> [!abstract] 🖼️ 2. Mendelsche Regel (Punnett-Quadrat 3:1) & Mitose vs. Meiose
> ![[Grafik_Bio_Mendel_Mitose_Meiose.png]]

> [!tip] GIBB Technische BM (TALS) Kontext
> Dieses Kapitel ist dein **Punkte-Garant** an der Passerelle! Zwar ist es für dich inhaltlich neu (**Gap: sehr hoch**), aber die klassische Genetik (Mendel-Regeln, Kreuzungsschemata, Stammbaumanalysen) ist reine **angewandte Kombinatorik und Logik** (direkte Verbindung zu [[07_Stochastik_Kombinatorik_und_Wahrscheinlichkeit]]!). Wer das Ausschlussverfahren für Stammbäume und die Grundlagen der Meiose sauber beherrscht, holt hier nahezu 100 % der Punkte.

---

## 🎯 Lernziele (SMK-Richtlinien)

- [ ] Den Ablauf von **Meiose I** (Reduktionsteilung) und **Meiose II** (Äquationsteilung) beschreiben, **inter- und intrachromosomale Rekombination (Crossing-over)** erklären und **Mitose vs. Meiose** exakt vergleichen können.
- [ ] Genetische Grundbegriffe (**Gen, Allel, Genotyp, Phänotyp, homozygot, heterozygot, dominant, rezessiv, intermediär, kodominant**) sicher anwenden können.
- [ ] Die **1., 2. und 3. Mendelsche Regel** inkl. **Rückkreuzung** anwenden und korrekte Kreuzungsschemata (Punnett-Quadrate) mit Wahrscheinlichkeiten erstellen können.
- [ ] **Autosomal-dominante, autosomal-rezessive, X-chromosomal-dominante und X-chromosomal-rezessive Erbgänge** in menschlichen **Stammbäumen** systematisch bestimmen und Genotypen ableiten können.
- [ ] Zentrale Methoden der **Gentechnik** (**Restriktionsenzyme, Plasmide/Klonierung, PCR, Gelelektrophorese, genetischer Fingerabdruck, CRISPR-Cas9**) erklären sowie Anwendungen und ethische Fragen fundiert diskutieren können.

---

## 1. Meiose (Reifeteilung) und Genetische Rekombination

Körperzellen des Menschen sind **diploid ($2n = 46$)** – sie besitzen jedes Chromosom doppelt: ein **homologes Chromosom** von der Mutter und eines vom Vater (22 Paar **Autosomen** + 1 Paar **Gonosomen / Geschlechtschromosomen**: XX = Frau, XY = Mann). Würden bei der Befruchtung zwei diploide Zellen verschmelzen, würde sich die Chromosomenzahl in jeder Generation verdoppeln ($46 \rightarrow 92 \rightarrow 184 \dots$).

**Lösung der Natur – die Meiose:** In den Keimdrüsen (Hoden/Eierstöcke) halbiert die Meiose den Chromosomensatz von diploid ($2n$) auf **haploid ($1n = 23$)** und sorgt gleichzeitig für enorme genetische Vielfalt (**Rekombination**). Sie besteht aus **zwei aufeinanderfolgenden Teilungen** (nach nur *einer* DNA-Replikation in der S-Phase!):

### Ablauf der Meiose
1. **Meiose I (Reduktionsteilung – Trennung der homologen Chromosomen!):**
   - **Prophase I:** Homologe Zwei-Chromatid-Chromosomen (mütterlich & väterlich) lagern sich eng paarweise aneinander (**Tetrade** aus 4 Chromatiden). Es kommt zum **Crossing-over** (Stückaustausch zwischen Nicht-Schwesterchromatiden an den Chiasmata) → **intrachromosomale Rekombination** (neue Allelkombinationen auf *demselben* Chromosom!).
   - **Metaphase I:** Die homologen Chromosomenpaare ordnen sich **zufällig** links und rechts der Äquatorialebene an → **interchromosomale Rekombination** (beim Menschen gibt es $2^{23} \approx 8{,}4\,\text{Millionen}$ mögliche Verteilungen von väterlichen und mütterlichen Chromosomen!).
   - **Anaphase I:** Die **homologen Zwei-Chromatid-Chromosomen** werden getrennt und zu den Polen gezogen (die Zentromere teilen sich *noch nicht*!).
   - **Telophase I:** Es entstehen **2 haploide Zellen ($1n = 23$)**, aber jedes Chromosom besteht noch aus **zwei Chromatiden**!
2. **Meiose II (Äquationsteilung – läuft ab wie eine Mitose!):**
   - Ohne erneute DNA-Replikation ordnen sich die 23 Zwei-Chromatid-Chromosomen in der **Metaphase II** in der Äquatorialebene an.
   - In der **Anaphase II** teilen sich die Zentromere und die **Schwesterchromatiden** werden getrennt.
   - **Ergebnis:** **4 genetisch unterschiedliche, haploide Keimzellen (Gameten, $1n = 23$ Ein-Chromatid-Chromosomen)**! *(Bei der Frau wird 1 grosse Eizelle + 3 kleine Polkörperchen gebildet; beim Mann 4 funktionelle Spermien.)*

### Vergleich: Mitose vs. Meiose (Prüfungsklassiker!)

| Merkmal | Mitose | Meiose |
| :--- | :--- | :--- |
| **Ort** | Alle teilungsfähigen Körperzellen (somatisch) | Keimdrüsen (Hoden, Eierstöcke; bei Pflanzen: Staub-/Fruchtblätter) |
| **Funktion** | Wachstum, Zellerneuerung, ungeschlechtliche Vermehrung | Bildung haploider Keimzellen (Gameten), genetische Vielfalt |
| **Anzahl Teilungen** | 1 Kernteilung | 2 aufeinanderfolgende Kernteilungen (Meiose I & II) |
| **Tochterzellen** | **2 diploide ($2n$)** Tochterzellen | **4 haploide ($1n$)** Tochterzellen |
| **Genetische Identität** | Genetisch **identisch** zur Mutterzelle (Klone) | Genetisch **verschieden** (durch Crossing-over & Zufallsverteilung) |
| **Paarung Homologer / Crossing-over** | **Nein** | **Ja** (in Prophase I) |
| **Was wird getrennt?** | Schwesterchromatiden (Anaphase) | Anaphase I: **homologe Chromosomen**; Anaphase II: **Schwesterchromatiden** |

---

## 2. Klassische Genetik und Mendelsche Regeln

### Grundbegriffe
- **Gen:** DNA-Abschnitt, der ein Merkmal (Protein) codiert.
- **Allel:** Unterschiedliche Ausprägungsvariante desselben Gens am gleichen Genort (Locus) auf homologen Chromosomen (z. B. Allel $A$ = rote Blüte, Allel $a$ = weisse Blüte).
- **Genotyp:** Die tatsächliche Allelkombination eines Individuums ($AA$, $Aa$ oder $aa$).
  - **Homozygot (reinerbig):** Zwei gleiche Allele ($AA$ oder $aa$).
  - **Heterozygot (mischerbig):** Zwei verschiedene Allele ($Aa$).
- **Phänotyp:** Das äusserlich sichtbare (oder messbare) Erscheinungsbild.
- **Erbgangstypen:**
  - **Dominant-rezessiv:** Bei Heterozygoten ($Aa$) setzt sich das dominante Allel ($A$) vollständig durch; das rezessive ($a$) tritt nur bei $aa$ in Erscheinung.
  - **Intermediär:** Bei Heterozygoten entsteht eine **Mischform** (z. B. rot $RR$ × weiss $WW$ → rosa $RW$).
  - **Kodominant:** Beide Allele werden bei Heterozygoten **gleichzeitig und vollständig** ausgeprägt (Paradebeispiel: menschliche **Blutgruppe AB**, Genotyp $I^A I^B$ → beide Antigene A und B auf den Erythrozyten!).

### Die 3 Mendelschen Regeln (Gregor Mendel, 1865)
Notation: **P** = Elterngeneration (Parental), **$\text{F}_1$** = 1. Tochtergeneration (Filial), **$\text{F}_2$** = 2. Tochtergeneration.

1. **1. Mendelsche Regel (Uniformitätsregel):**
   Kreuzt man zwei Individuen, die sich in einem Merkmal unterscheiden und beide **reinerbig (homozygot)** sind ($AA \times aa$), so sind alle Nachkommen der **$\text{F}_1$-Generation untereinander gleich (uniform)** – alle haben den Genotyp $Aa$.
2. **2. Mendelsche Regel (Spaltungsregel):**
   Kreuzt man die mischerbigen Individuen der $\text{F}_1$-Generation untereinander ($Aa \times Aa$), so spaltet sich die $\text{F}_2$-Generation in festen Zahlenverhältnissen auf:
   - **Dominant-rezessiv:** Phänotyp-Verhältnis **$3 : 1$** (Genotyp: $1\,AA : 2\,Aa : 1\,aa$).
   - **Intermediär:** Phänotyp-Verhältnis **$1 : 2 : 1$** (identisch zum Genotyp!).
3. **3. Mendelsche Regel (Unabhängigkeits- / Neukombinationsregel):**
   Betrachtet man **zwei Merkmale gleichzeitig** (dihybrider Erbgang, z. B. Erbsenform $R/r$ und -farbe $G/g$), werden die Allele **unabhängig voneinander** vererbt und neu kombiniert – **vorausgesetzt, die beiden Gene liegen auf verschiedenen Chromosomen** (nicht gekoppelt!).
   - Kreuzung $\text{F}_1 \times \text{F}_1$ ($RrGg \times RrGg$) ergibt ein $4 \times 4$-Punnett-Quadrat mit dem berühmten Phänotyp-Verhältnis **$9 : 3 : 3 : 1$**!

> [!info] Rückkreuzung (Testkreuzung)
> Wie findet man heraus, ob ein Individuum mit dominantem Phänotyp homozygot ($AA$) oder heterozygot ($Aa$) ist? Man kreuzt es mit einem **homozygot rezessiven** Partner ($aa$):
> - Sind **alle** Nachkommen dominant ($100\,\%$ $Aa$) → gesuchtes Individuum war **$AA$**.
> - Zeigen **ca. $50\,\%$** der Nachkommen den rezessiven Phänotyp ($1\,Aa : 1\,aa$) → gesuchtes Individuum war **$Aa$**.

---

## 3. Menschliche Stammbaumanalyse (Systematisches Ausschlussverfahren)

In Stammbäumen gilt weltweit: **Quadrat ($\square$) = Mann**, **Kreis ($\bigcirc$) = Frau**, **ausgefüllt ($\blacksquare / \bullet$) = Merkmalsträger (krank)**, **leer = gesund (phänotypisch)**.

### Entscheidungsbaum für Stammbäume (auswendig können!)

```mermaid
flowchart TD
    S["Stammbaum analysieren"] --> Q1{"Haben 2 GESUNDE Eltern ein KRANKES Kind?"}
    Q1 -->|"JA! (Beweis für REZESSIV)"| R["REZESSIVER Erbgang"]
    Q1 -->|"NEIN: Haben 2 KRANKE Eltern ein GESUNDES Kind?"| Q2{"JA? (Beweis für DOMINANT)"}
    Q2 -->|"JA"| D["DOMINANTER Erbgang"]
    Q2 -->|"NEIN (meist jede Gen. betroffen)"| D2["Wahrscheinlich DOMINANT (beide prüfen!)"]
    R --> R1{"Kranke Mutter -> GESUNDER Sohn? ODER Gesunder Vater -> KRANKE Tochter?"}
    R1 -->|"JA (schliesst X-rezessiv AUS!)"| AR["Autosomal-rezessiv"]
    R1 -->|"NEIN (v. a. Männer betroffen)"| XR["X-chromosomal-rezessiv (oder autosomal-rezessiv)"]
    D --> D1{"Kranker Vater -> GESUNDE Tochter? ODER Kranker Vater -> KRANKER Sohn?"}
    D1 -->|"JA (schliesst X-dominant AUS!)"| AD["Autosomal-dominant"]
    D1 -->|"NEIN (alle Töchter kranker Väter krank)"| XD["X-chromosomal-dominant (oder autosomal-dominant)"]
```

### Die 4 wichtigsten Erbgänge im Überblick

| Erbgang | Entscheidende Erkennungsmerkmale & Ausschlusskriterien | Beispiele |
| :--- | :--- | :--- |
| **Autosomal-rezessiv** | **Beweis für rezessiv:** Zwei *gesunde* Eltern (Konduktoren $Aa \times Aa$) haben ein *krankes* Kind ($aa$). Generationen werden oft übersprungen. Beide Geschlechter gleich oft betroffen. | Mukoviszidose, Albinismus, Phenylketonurie (PKU), Sichelzellanämie |
| **Autosomal-dominant** | **Beweis für dominant:** Zwei *kranke* Eltern ($Aa \times Aa$) haben ein *gesundes* Kind ($aa$). Tritt meist in jeder Generation auf. Vater kann an Sohn vererben (schliesst X-chromosomal aus!). | Chorea Huntington, Marfan-Syndrom, Vielfingrigkeit |
| **X-chromosomal-rezessiv** | Männer ($X^a Y$, hemizygot!) sind viel häufiger betroffen als Frauen (brauchen $X^a X^a$). **Ausschlusskriterien:** (1) Eine *kranke Mutter* ($X^a X^a$) MUSS nur kranke Söhne haben – hat sie einen *gesunden Sohn*, ist X-rezessiv **ausgeschlossen**! (2) Eine *kranke Tochter* ($X^a X^a$) MUSS einen *kranken Vater* haben! | Rot-Grün-Sehschwäche, Bluterkrankheit (Hämophilie A) |
| **X-chromosomal-dominant** | **Ausschlusskriterium:** Ein *kranker Vater* ($X^A Y$) vererbt sein $X^A$ an **alle** Töchter (100 % krank!) und an **keinen** Sohn (alle Söhne gesund, sofern Mutter gesund). Hat ein kranker Vater eine *gesunde Tochter* oder einen *kranken Sohn* → X-dominant **ausgeschlossen**! | Vitamin-D-resistente Rachitis |

*(Hinweis: **Y-chromosomale Erbgänge** betreffen ausschliesslich Männer; jeder kranke Vater vererbt das Merkmal an 100 % seiner Söhne.)*

---

## 4. Gentechnik und Molekulare Biotechnologie

Weil der genetische Code universell ist, kann man Gene gezielt schneiden, vervielfältigen, analysieren und zwischen Arten übertragen.

### 4.1 Klassische Klonierung (z. B. Herstellung von Humaninsulin in Bakterien)
1. **Isolierung des Gens:** Aus menschlichen Zellen wird die Insulin-mRNA isoliert und mit dem Enzym **Reverse Transkriptase** in intronfreie **cDNA** umgeschrieben (wichtig, da Bakterien nicht spleissen können!).
2. **Schneiden mit Restriktionsenzymen ("molekulare Scheren"):** Restriktionsenzyme erkennen spezifische kurze DNA-Sequenzen (Palindrome) und schneiden die DNA oft versetzt, sodass einzelsträngige, überstehende Enden entstehen (**Sticky Ends**). Sowohl die cDNA als auch ein ringförmiges Bakterien-**Plasmid** (Vektor) werden mit **demselben** Restriktionsenzym geschnitten.
3. **Verknüpfung:** Da die Sticky Ends komplementär sind, lagern sich Gen und Plasmid zusammen; **DNA-Ligase** klebt das Rückgrat fest → **rekombinantes Plasmid**.
4. **Transformation & Selektion:** Das Plasmid wird in Bakterien (*E. coli*) eingeschleust. Da das Plasmid zusätzlich ein **Antibiotikaresistenz-Gen** trägt, überleben auf einem Antibiotika-Nährboden nur erfolgreich transformierte Bakterien und produzieren nun reines Humaninsulin.

### 4.2 PCR (Polymerase-Kettenreaktion) – der "DNA-Kopierer"
Mit der PCR (Kary Mullis, 1983) lässt sich ein spezifischer DNA-Abschnitt in wenigen Stunden millionenfach vervielfältigen (nach $n$ Zyklen entstehen theoretisch $2^n$ Kopien; z. B. $2^{30} \approx 1\,\text{Milliarde}$!). Benötigt werden: Ziel-DNA, zwei spezifische **Primer**, freie Nukleotide (dNTPs) und hitzestabile **Taq-Polymerase** (aus dem Hitze-Bakterium *Thermus aquaticus*).

Jeder Zyklus besteht aus **3 Temperaturschritten**:
1. **Denaturierung ($94 - 96\,^\circ\text{C}$):** Wasserstoffbrücken brechen auf → DNA wird einzelsträngig.
2. **Annealing / Hybridisierung ($50 - 65\,^\circ\text{C}$):** Die kurzen Primer lagern sich komplementär an die beiden Einzelstränge an.
3. **Elongation ($72\,^\circ\text{C}$, Temperaturoptimum der Taq-Polymerase):** Die Taq-Polymerase synthetisiert in $5' \rightarrow 3'$-Richtung die komplementären Stränge.

### 4.3 Gelelektrophorese & Genetischer Fingerabdruck
- **Prinzip der Gelelektrophorese:** DNA-Fragmente werden in ein Gel (Agarose) gegeben und ein elektrisches Feld angelegt. Da das Phosphat-Rückgrat der DNA **negativ geladen** ist, wandern alle Fragmente zur **positiven Anode ($+$)**.
- **Trennung nach Grösse:** **Kleine (kurze) DNA-Fragmente** schlüpfen schneller durch die Gelporen und wandern **weiter** als grosse (lange) Fragmente! Ein DNA-Grössenstandard (Marker) erlaubt die Längenbestimmung.
- **Genetischer Fingerabdruck (Forensik / Vaterschaftstest):** Man analysiert nicht-codierende DNA-Bereiche mit kurzen, sich wiederholenden Basenfolgen, sog. **STRs** (*Short Tandem Repeats*). Die Anzahl der Wiederholungen ist bei jedem Menschen (ausser eineiigen Zwillingen) individuell verschieden. Nach PCR und Gelelektrophorese entsteht ein einzigartiges Bandenmuster. Bei einem Vaterschaftstest muss **jede Bande des Kindes** entweder bei der Mutter oder beim leiblichen Vater vorkommen!

### 4.4 CRISPR-Cas9 (Genome Editing / "Genschere")
Ein revolutionäres, ursprünglich aus dem bakteriellen Immunsystem stammendes Werkzeug:
- Eine programmierbare **Guide-RNA (gRNA)** leitet das Enzym **Cas9** exakt an eine gewünschte Zielsequenz im Genom.
- Cas9 setzt dort einen präzisen **Doppelstrangbruch**.
- Die Zelle repariert den Bruch: Entweder wird das Gen durch fehlerhafte Reparatur gezielt ausgeschaltet (**Knock-out**), oder man liefert eine korrigierte DNA-Vorlage mit, die passgenau eingebaut wird (**Knock-in**).
- **Anwendung & Ethik:** Riesiges Potenzial bei Erbkrankheiten (z. B. Sichelzellanämie – erste zugelassene Therapie!), Krebsforschung und resistenten Nutzpflanzen. **Ethische Grenzen:** Während *somatische* Gentherapie (nur Körperzellen des Patienten) breit akzeptiert ist, sind Eingriffe in die **menschliche Keimbahn** (vererbbare Veränderungen an Embryonen / "Designer-Babys") wegen unvorhersehbarer Risiken (Off-Target-Effekte) und gesellschaftlicher Folgen weltweit (und in der Schweiz gesetzlich) streng verboten.

> [!warning] Häufige Prüfungsfehler
> 1. **Stammbaumanalyse nicht "raten":** Beweise einen Erbgang immer durch **Ausschluss der anderen**! Nenne konkret die Personen (z. B. "Eltern I-1 und I-2 sind gesund, Kind II-3 ist krank → rezessiv").
> 2. **Konduktorinnen bei X-rezessiv:** Wenn gesunde Eltern ($X^A X^a \times X^A Y$) einen Sohn bekommen, ist die Wahrscheinlichkeit für die Krankheit **$50\,\%$** (bezogen auf den Sohn!), aber für ein Kind unbekannten Geschlechts **$25\,\%$**! Lies die Fragestellung exakt!
> 3. **Gelelektrophorese-Richtung:** Die Starttaschen sind am **Minuspol (Kathode)**, die DNA wandert zum **Pluspol (Anode)** – **kurze** Stücke am weitesten!

---

## 💡 Musterbeispiele

> [!example] Musterbeispiel 1: Stammbaumanalyse & Risikoberechnung
> **Aufgabe:** In einer Familie sind die Eltern I-1 (Mann) und I-2 (Frau) gesund. Sie haben drei Kinder: einen gesunden Sohn II-1, eine kranke Tochter II-2 und einen gesunden Sohn II-3.
> a) Bestimme den einzig möglichen Erbgang (autosomal-dominant, autosomal-rezessiv, X-dominant oder X-rezessiv) mit Begründung.
> b) Wie gross ist die Wahrscheinlichkeit, dass der gesunde Sohn II-1 heterozygot (Anlageträger) ist?
>
> **Lösung:**
> a) **Bestimmung des Erbgangs:**
>    - *Rezessiv vs. Dominant:* Da zwei **gesunde Eltern** (I-1, I-2) ein **krankes Kind** (II-2) haben, müssen beide Eltern das krankmachende Allel verdeckt tragen → der Erbgang ist **zwingend rezessiv** (dominant ist ausgeschlossen).
>    - *Autosomal vs. X-chromosomal:* Wäre der Erbgang X-chromosomal-rezessiv, müsste die kranke Tochter II-2 den Genotyp $X^a X^a$ besitzen. Sie bräuchte also ein $X^a$ von ihrer Mutter und ein $X^a$ von ihrem Vater. Ihr Vater I-1 wäre dann aber $X^a Y$ und somit zwingend **krank**! Da I-1 gesund ist, ist X-chromosomal-rezessiv **ausgeschlossen**.
>    - **Fazit:** Der Erbgang ist eindeutig **autosomal-rezessiv**.
> b) **Wahrscheinlichkeit für II-1 (Achtung, bedingte Wahrscheinlichkeit!):**
>    - Beide Eltern sind heterozygot: $Aa \times Aa$.
>    - Mögliche Genotypen der Kinder laut Punnett-Quadrat: $AA$ ($1/4$), $Aa$ ($2/4$), $aa$ ($1/4$).
>    - Wir wissen bereits, dass II-1 **gesund** ist → der Genotyp $aa$ fällt weg!
>    - Es bleiben 3 gleich wahrscheinliche gesunde Möglichkeiten: $\{AA, Aa, Aa\}$. Davon sind **2** heterozygot.
>    - **Antwort:** $P(\text{II-1 ist } Aa \mid \text{gesund}) = \mathbf{\frac{2}{3} \approx 66{,}7\,\%}$! *(Häufigster Trick in der Passerelle – nicht $50\,\%$!)*

> [!example] Musterbeispiel 2: Dihybrider Erbgang (3. Mendelsche Regel)
> **Aufgabe:** Bei Meerschweinchen ist schwarzes Fell ($S$) dominant über weisses ($s$), und raues Fell ($R$) dominant über glattes ($r$). Die Gene liegen auf verschiedenen Chromosomen. Man kreuzt ein doppelt heterozygotes Tier ($SsRr$) mit einem weissen, glatthaarigen Tier ($ssrr$). Bestimme die Phänotypen und deren Anteile bei den Nachkommen.
>
> **Lösung:**
> 1. **Keimzellen (Gameten):**
>    - Tier 1 ($SsRr$) bildet 4 gleich häufige Gametentypen: $SR$, $Sr$, $sR$, $sr$ (je $25\,\%$).
>    - Tier 2 ($ssrr$) bildet nur 1 Gametentyp: $sr$ ($100\,\%$).
> 2. **Kreuzungsschema:**
>    - $SR \times sr \rightarrow SsRr$ (schwarz, rau)
>    - $Sr \times sr \rightarrow Ssrr$ (schwarz, glatt)
>    - $sR \times sr \rightarrow ssRr$ (weiss, rau)
>    - $sr \times sr \rightarrow ssrr$ (weiss, glatt)
> 3. **Ergebnis:** Alle 4 Phänotypen treten im Verhältnis **$1 : 1 : 1 : 1$** (je **$25\,\%$**) auf (dihybride Rückkreuzung).

---

## ✍️ Übungsaufgaben

> [!question] Aufgabe 1: Rot-Grün-Sehschwäche (X-chromosomal-rezessiv)
> Die Rot-Grün-Sehschwäche wird X-chromosomal-rezessiv vererbt ($X^R$ = normalsichtig, $X^r$ = rot-grün-blind). Eine normalsichtige Frau, deren Vater rot-grün-blind ist, heiratet einen normalsichtigen Mann.
> a) Bestimme die Genotypen der Frau und des Mannes.
> b) Erstelle ein Kreuzungsschema und berechne die Wahrscheinlichkeit, dass (i) ihr erster Sohn und (ii) ihre erste Tochter rot-grün-blind wird.
>
> > [!success]- Lösung anzeigen
> > a) Da der Vater der Frau rot-grün-blind ($X^r Y$) ist, hat sie von ihm zwingend das Allel $X^r$ geerbt; da sie selbst normalsichtig ist, ist sie Konduktorin: **$X^R X^r$**. Der normalsichtige Mann hat den Genotyp **$X^R Y$**.
> > b) Gameten Frau: $X^R, X^r$; Gameten Mann: $X^R, Y$.
> >    Nachkommen: $X^R X^R$ (gesunde Tochter), $X^R X^r$ (gesunde Konduktorin), $X^R Y$ (gesunder Sohn), $X^r Y$ (rot-grün-blinder Sohn).
> >    - (i) Wahrscheinlichkeit für einen Sohn: **$50\,\%$** ($1/2$).
> >    - (ii) Wahrscheinlichkeit für eine Tochter: **$0\,\%$** (alle Töchter bekommen vom Vater das gesunde $X^R$).

> [!question] Aufgabe 2: Kodominanz – Blutgruppen-Vaterschaftstest
> Eine Mutter hat Blutgruppe A, ihr Kind hat Blutgruppe 0. Zwei Männer kommen als Vater infrage: Mann 1 hat Blutgruppe B, Mann 2 hat Blutgruppe AB.
> Kann einer der beiden Männer sicher als Vater ausgeschlossen werden? Begründe mit Genotypen!
>
> > [!success]- Lösung anzeigen
> > - Blutgruppe 0 hat immer den homozygot rezessiven Genotyp **$ii$**. Das Kind muss also ein $i$-Allel von der Mutter (Mutter muss $I^A i$ sein) und ein $i$-Allel vom Vater geerbt haben.
> > - **Mann 1 (Blutgruppe B):** Kann den Genotyp $I^B I^B$ oder **$I^B i$** haben → er **kann** ein $i$-Allel vererben (als Vater **möglich**).
> > - **Mann 2 (Blutgruppe AB):** Hat zwingend den Genotyp **$I^A I^B$** (kodominant). Er besitzt kein $i$-Allel und kann nur $I^A$ oder $I^B$ vererben → **Mann 2 ist zu 100 % ausgeschlossen!**

> [!question] Aufgabe 3: PCR-Exponentielles Wachstum
> In einer Kriminalprobe wird exakt **1 doppelsträngiges DNA-Molekül** eines Zielabschnitts gefunden. Wie viele Kopien liegen nach 20 PCR-Zyklen theoretisch vor, und warum würde eine normale menschliche DNA-Polymerase in der PCR nicht funktionieren?
>
> > [!success]- Lösung anzeigen
> > - Anzahl Kopien nach 20 Zyklen: $2^{20} = \mathbf{1\,048\,576}$ Kopien (über 1 Million!).
> > - Eine menschliche DNA-Polymerase (Temperaturoptimum $37\,^\circ\text{C}$) würde bereits im ersten Denaturierungsschritt bei **$95\,^\circ\text{C}$ irreversibel denaturieren**. Deshalb verwendet man die hitzestabile **Taq-Polymerase**.

> [!question] Aufgabe 4: Meiose – Fehler und Folgen
> Was passiert, wenn sich in der **Anaphase I** der Meiose bei der Bildung einer menschlichen Eizelle das homologe Chromosomenpaar Nr. 21 nicht trennt (**Nondisjunction**), die Meiose II aber normal abläuft? Gib die Chromosomenzahl der 4 resultierenden Zellen an und nenne die Folge bei Befruchtung durch ein normales Spermium.
>
> > [!success]- Lösung anzeigen
> > - Nach Meiose I erhält eine Zelle beide Chromosomen 21 ($n+1 = 24$ Zwei-Chromatid-Chr.), die andere keines ($n-1 = 22$).
> > - Nach Meiose II entstehen **2 Zellen mit 24 Chromosomen** (Chromosom 21 doppelt) und **2 Zellen mit 22 Chromosomen** (Chromosom 21 fehlt).
> > - Befruchtet ein normales Spermium ($n=23$) eine Eizelle mit 24 Chromosomen, entsteht eine Zygote mit **$47$ Chromosomen (Trisomie 21 / Down-Syndrom)**. Bei Befruchtung einer 22er-Eizelle entsteht eine Monosomie 21 (45 Chromosomen, nicht lebensfähig).

---

## 🧠 Active Recall (Selbsttest)

#flashcards

**Was genau wird in der Anaphase I und was in der Anaphase II der Meiose getrennt?** :: Anaphase I: **homologe Zwei-Chromatid-Chromosomen**. Anaphase II: **Schwesterchromatiden**.
**Worin unterscheiden sich intrachromosomale und interchromosomale Rekombination?** :: Intrachromosomal = **Crossing-over** (Prophase I, Austausch auf einem Chromosom); interchromosomal = **zufällige Verteilung** ganzer väterlicher/mütterlicher Chromosomen (Metaphase I).
**Wann gilt die 3. Mendelsche Regel (Verhältnis $9:3:3:1$) *nicht*?** :: Wenn die beiden Gene auf **demselben Chromosom** liegen (**Genkopplung**).
**Welches Phänomen im Stammbaum beweist eindeutig einen rezessiven Erbgang?** :: Zwei **gesunde** Eltern haben ein **krankes** Kind.
**Welches Phänomen beweist eindeutig, dass ein rezessiver Erbgang *nicht* X-chromosomal sein kann?** :: Eine kranke Mutter hat einen gesunden Sohn **oder** ein gesunder Vater hat eine kranke Tochter.
**Warum schneidet man Ziel-DNA und Plasmid in der Gentechnik mit demselben Restriktionsenzym?** :: Damit zueinander **komplementäre Sticky Ends** entstehen, die sich per Basenpaarung zusammenlagern können.
**Nenne die drei Schritte eines PCR-Zyklus inkl. ungefährer Temperaturen.** :: 1. Denaturierung ($\approx 95\,^\circ\text{C}$), 2. Annealing/Primerbindung ($\approx 55\,^\circ\text{C}$), 3. Elongation ($\approx 72\,^\circ\text{C}$).
**Wofür stehen Guide-RNA und Cas9 beim CRISPR-Cas9-Verfahren?** :: Guide-RNA führt das System gezielt zur DNA-Zielsequenz; Cas9 ist die Endonuklease ("Schere"), die dort den Doppelstrangbruch setzt.

---

## 🔗 Vernetzungen

- **Biologie:** [[01_Zellbiologie_und_Biomembranen]] (Mitose vs. Meiose), [[03_Molekulargenetik_und_Proteinbiosynthese]] (DNA-Struktur, Spleissen/cDNA, Mutationen), [[05_Humanbiologie_Kreislauf_Atmung_Verdauung]] (AB0-Blutgruppen), [[08_Evolutionsbiologie_und_Artbildung]] (Rekombination & Hardy-Weinberg)
- **Mathematik:** [[07_Stochastik_Kombinatorik_und_Wahrscheinlichkeit]] (Wahrscheinlichkeitsrechnung & bedingte Wahrscheinlichkeit in Stammbäumen), [[08_Folgen_Reihen_und_Wachstum]] (exponentielle PCR-Amplifikation $2^n$)
