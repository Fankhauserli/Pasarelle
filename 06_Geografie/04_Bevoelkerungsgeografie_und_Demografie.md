---
title: "04 Bevölkerungsgeografie und Demografie"
subject: "Geografie"
chapter: 4
tags: [passerelle2027, geografie, demografie, bevoelkerung, migration, pyramide, hdi, gini]
bm_gap: "sehr hoch"
status: "offen"
estimated_hours: 12
---

⬅️ [[03_Hydrologie_Gletscher_und_Naturgefahren|03 Hydrologie & Gletscher]] | [[00_MOC_Geografie|🌍 MOC Geografie]] | 🏠 [[00_HOME_Passerelle_2027|Home]] | [[05_Urbanisierung_Siedlungs_und_Raumplanung|05 Urbanisierung & Raumplanung]] ➡️

# 👥 04 Bevölkerungsgeografie und Demografie

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP06_Geografie_Mensch_Stadt_Wirtschaft_Schweiz|EP06: Demografie, Stadt, Wirtschaft & Schweiz]]
> ![[EP06_Geografie_Mensch_Stadt_Wirtschaft_Schweiz.mp3]]

> [!abstract] 🖼️ Die 3 Grundtypen von Alterspyramiden (Pyramide, Glocke, Urne)
> ![[Grafik_Geo_Bevoelkerungspyramiden.png]]

> [!abstract] 🖼️ Visuelle Übersicht: 5-Phasen-Modell des Demografischen Übergangs
> ![[Grafik_Geo_Demografischer_Uebergang.png]]

> [!tip] GIBB Technische BM (TALS) Kontext
> Willkommen in der **Humangeografie**! Auch wenn du keine Geografie in der TALS hattest, bringen dir deine Mathematikkenntnisse ([[08_Folgen_Reihen_und_Wachstum]]: exponentielles Wachstum, Verdopplungszeit, Raten und Prozente) hier sofort Sicherheit. Demografie-Aufgaben (Bevölkerungspyramiden auswerten, Phasen des demografischen Übergangs bestimmen, Push-/Pull-Faktoren analysieren) kommen in **fast jeder Passerelle-Prüfung** vor – besonders im Zusammenhang mit **China 2027** ([[08_Regionalgeografie_China_2027_und_USA]])!

---

## 🎯 Lernziele (SMK-Richtlinien)

- [ ] Die Entwicklung der Weltbevölkerung beschreiben und zentrale demografische Kennzahlen (Geburtenrate, Sterberate, natürliche Wachstumsrate, Verdopplungszeit, Gesamtfruchtbarkeitsrate, Lebenserwartung) berechnen und interpretieren.
- [ ] Das **Modell des demografischen Übergangs** (5 Phasen) vollständig erklären, Ursachen für das Sinken von Sterbe- und Geburtenrate nennen und konkrete Länder einordnen.
- [ ] **Bevölkerungspyramiden** (Pyramide, Bienenkorb/Glocke, Urne/Pilz) sicher interpretieren sowie Konzepte wie **demografische Dividende**, **Altersquotient** und **Überalterung** erläutern.
- [ ] Formen, Ursachen (**Push- und Pull-Faktoren**) und Folgen von **Migration** (Brain Drain, Brain Gain, Remittances) analysieren.
- [ ] Entwicklungsindikatoren (**BIP/BNE pro Kopf, HDI, Gini-Koeffizient**) vergleichen und deren Aussagekraft sowie Grenzen kritisch beurteilen.

---

## 1. Weltbevölkerung & Demografische Kennzahlen

Die Weltbevölkerung wuchs Jahrtausende sehr langsam, erreichte um **1800** die erste Milliarde und explodierte danach (1927: 2 Mrd., 1960: 3 Mrd., 1999: 6 Mrd., **2022: 8 Mrd.**). Laut UNO-Prognosen verlangsamt sich das Wachstum deutlich und dürfte in der zweiten Hälfte des 21. Jahrhunderts bei ca. **10 Mrd.** seinen Höhepunkt erreichen – wobei das künftige Wachstum fast ausschliesslich in **Subsahara-Afrika** stattfindet, während Europa und Ostasien (Japan, Südkorea, **China**!) bereits schrumpfen.

> [!info] Zentrale demografische Kennzahlen & Formeln
> - **Rohe Geburtenrate ($G$):** Lebendgeborene pro $1000$ Einwohner pro Jahr (in Promille, $\text{‰}$).
> - **Rohe Sterberate ($S$):** Gestorbene pro $1000$ Einwohner pro Jahr (in $\text{‰}$).
> - **Natürliche Wachstumsrate ($w$):**
>   $$w = G - S \quad (\text{in ‰; geteilt durch } 10 = \text{in } \%)$$
> - **Gesamtbevölkerungswachstum:** Berücksichtigt zusätzlich den **Wanderungssaldo** (Einwanderung $-$ Auswanderung).
> - **Verdopplungszeit ($T_2$, Faustformel / 70er-Regel):**
>   $$T_2 \approx \frac{70}{w\text{ [in \%]}} \quad \text{(exakt: } T_2 = \frac{\ln 2}{\ln(1 + w/100)}\text{)}$$
> - **Gesamtfruchtbarkeitsrate / Fertilitätsrate (TFR):** Durchschnittliche Kinderzahl pro Frau im gebärfähigen Alter (15–49 Jahre).
>   - **Bestandserhaltungsniveau** in Industrieländern: **$\text{TFR} \approx 2{,}1$ Kinder/Frau** (warum $2{,}1$ und nicht $2{,}0$? Wegen leichter Kindersterblichkeit und leichtem Knabenüberschuss bei Geburten).
>   - Beispiele: Niger $\approx 6{,}0$, Welt $\approx 2{,}2$, USA $\approx 1{,}6$, Schweiz $\approx 1{,}35$, China $\approx 1{,}0$, Südkorea $\approx 0{,}75$.

---

## 2. Modell des demografischen Übergangs (5 Phasen)

Das Modell beschreibt den historischen Übergang einer Gesellschaft von **hohen Geburten- und Sterberaten** zu **niedrigen Geburten- und Sterberaten** im Zuge von Industrialisierung, Medizin und Bildung.

```mermaid
flowchart LR
    P1["Phase 1: Prätransformativ (G hoch, S hoch -> Wachstum gering)"] --> P2["Phase 2: Frühtransformativ (G hoch, S sinkt rasch -> Bevölkerungsexplosion!)"]
    P2 --> P3["Phase 3: Mitteltransformativ (G sinkt rasch, S sinkt weiter -> Maximum des Wachstums überschritten)"]
    P3 --> P4["Phase 4: Spättransformativ (G tief, S tief -> sehr langsames Wachstum)"]
    P4 --> P5["Phase 5: Posttransformativ (G < S -> Natürliche Schrumpfung & Überalterung)"]
```

| Phase | Geburtenrate ($G$) | Sterberate ($S$) | Natürliches Wachstum | Ursachen & typische Beispiele |
| :--- | :---: | :---: | :--- | :--- |
| **1. Prätransformativ** | Sehr hoch ($\approx 40\text{ ‰}$) | Sehr hoch ($\approx 38\text{ ‰}$) | Gering, stark schwankend (Seuchen, Hungersnöte) | Agrargesellschaft, fehlende Medizin/Hygiene. **Beispiele:** Europa vor 1800; heute kaum noch Staaten (höchstens isolierte indigene Gruppen). |
| **2. Frühtransformativ** | Bleibt hoch ($\approx 40\text{ ‰}$) | **Sinkt stark** ($\rightarrow 15\text{ ‰}$) | **Stark beschleunigt** (Schere öffnet sich!) | Bessere Medizin (Impfungen, Antibiotika), Hygiene, Ernährung $\rightarrow$ Kindersterblichkeit sinkt sofort; Kinderwunsch bleibt kulturell/ökonomisch hoch (Altersvorsorge!). **Beispiele:** Niger, Tschad, Somalia. |
| **3. Mitteltransformativ** | **Sinkt stark** ($\rightarrow 20\text{ ‰}$) | Sinkt langsam weiter ($\approx 8\text{ ‰}$) | Noch hoch, aber **abschwächend** (Wendepunkt) | Bildung von Frauen, Urbanisierung, Verhütung, Kinder werden von «Arbeitskräften» zu «Kostenfaktor», beginnende Sozialsysteme. **Beispiele:** Indien, Kenia, Ägypten, Indonesien. |
| **4. Spättransformativ** | Tief ($\approx 10\text{–}13\text{ ‰}$) | Tief ($\approx 8\text{–}10\text{ ‰}$) | Gering bis stagnierend | Hoher Lebensstandard, Gleichberechtigung, Karriereorientierung, hohe Lebenserwartung. **Beispiele:** Schweiz, USA, Frankreich, Brasilien. |
| **5. Posttransformativ** | Sehr tief ($< 9\text{ ‰}$) | Leicht steigend (wegen Alterung, $\approx 10\text{–}12\text{ ‰}$) | **Negativ (Schrumpfung!)** | Dauerhaft $\text{TFR} \ll 2{,}1$, rasche Überalterung; ohne Zuwanderung schrumpft die Bevölkerung. **Beispiele:** Japan, Italien, Deutschland, Südkorea, **China** (seit 2022!). |

---

## 3. Altersstruktur & Bevölkerungspyramiden

Eine **Bevölkerungspyramide** zeigt die Altersverteilung nach Geschlecht (links Männer, rechts Frauen; y-Achse = Alter in 5-Jahres-Kohorten, x-Achse = Anzahl oder Prozent).

| Grundform | Aussehen | Demografische Bedeutung | Beispiele & Herausforderungen |
| :--- | :--- | :--- | :--- |
| **Pyramide (Dreieck / Pagode)** | Sehr breite Basis (viele Kinder), schmale Spitze | **Stark wachsende, sehr junge Bevölkerung** (Phase 2/3) | Nigeria, Niger, Afghanistan. **Folgen:** Enormer Bedarf an Schulen, Arbeitsplätzen, Wohnraum; aber auch Chance auf **demografische Dividende**, wenn Bildung & Jobs geschaffen werden! |
| **Glocke / Bienenkorb** | Mittlere Jahrgänge stark, Basis etwa gleich breit | **Stagnierende bis leicht wachsende Bevölkerung** (Phase 4) | USA, Frankreich, Irland. Relativ stabiles Verhältnis zwischen Erwerbstätigen und Rentnern. |
| **Urne / Pilz / Zwiebel** | **Schmale Basis** (wenig Kinder), breite Mitte/Spitze | **Schrumpfende, stark alternde Bevölkerung** (Phase 5) | **Schweiz**, Deutschland, Japan, Italien, **China**. **Folgen:** Fachkräftemangel, steigende Gesundheits-/Pflegekosten, Finanzierungsdruck auf AHV/Rentensysteme! |

> [!info] Wichtige Konzepte zur Altersstruktur
> - **Demografische Dividende:** Wenn die Geburtenrate rasch sinkt, entsteht für ca. 30–40 Jahre ein besonders hoher Anteil an Menschen im **erwerbsfähigen Alter (15–64 Jahre)** bei gleichzeitig wenig Kindern und noch wenig Alten $\rightarrow$ enormer Wirtschaftsschub (z. B. China 1980–2015, Südkorea 1970–2000).
> - **Altersquotient:** Verhältnis der über 65-Jährigen zu den 20–64-Jährigen (in der Schweiz steigt er von heute ca. $32\,\%$ bis 2050 auf über $50\,\%$ $\rightarrow$ auf einen Rentner kommen bald weniger als 2 Erwerbstätige!).
> - **Sondereffekte in Pyramiden erkennen:** Einkerbungen zeigen Kriege (z. B. 2. Weltkrieg), Hungersnöte (z. B. China 1959–61) oder Geburtenknicks («Pillenknick» ab ca. 1965); ein starker **Männerüberschuss** in bestimmten Altersgruppen deutet auf Arbeitsmigration (z. B. Golfstaaten) oder selektive Geburtenpolitik (z. B. China/Indien) hin.

---

## 4. Migration: Ursachen & Auswirkungen

**Migration** ist die dauerhafte oder längerfristige Verlagerung des Lebensmittelpunktes über eine räumliche Grenze (**Binnenmigration** innerhalb eines Staates, z. B. Landflucht in China; **internationale Migration** über Staatsgrenzen).

### Push- und Pull-Faktoren

| Dimension | Push-Faktoren (Abstossung im Herkunftsland) | Pull-Faktoren (Anziehung im Zielland) |
| :--- | :--- | :--- |
| **Ökonomisch** | Armut, hohe Arbeitslosigkeit, tiefe Löhne, fehlende Perspektiven | Hohe Löhne, Arbeitskräfte-/Fachkräftemangel, gute Karrierechancen |
| **Politisch** | Krieg, Bürgerkrieg, Verfolgung, Diktatur, Korruption | Frieden, Rechtsstaatlichkeit, Menschenrechte, politische Stabilität |
| **Ökologisch** | Dürren, Überschwemmungen, Bodendegradation, Klimawandel | Sichere Umweltbedingungen, Wasser-/Nahrungssicherheit |
| **Sozial** | Schlechte Bildung/Gesundheitsversorgung, Diskriminierung | Gute Schulen/Universitäten, Sozialsysteme, bestehende Familiennetzwerke |

### Folgen für Herkunfts- und Zielländer

- **Brain Drain (Abwanderung von Hochqualifizierten):** Herkunftsländer verlieren dringend benötigte Ärzt*innen, Ingenieur*innen und Lehrkräfte, deren Ausbildung sie bezahlt haben.
- **Brain Gain:** Zielländer (wie die **Schweiz** oder die **USA**) profitieren direkt von qualifizierten Arbeitskräften ohne eigene Ausbildungskosten und mildern ihre demografische Alterung ab.
- **Remittances (Rücküberweisungen):** Geld, das Migrant*innen an ihre Familien im Heimatland schicken – weltweit über **650 Mrd. USD pro Jahr** (mehr als die gesamte staatliche Entwicklungshilfe!). Sie lindern Armut direkt, können aber Konsumabhängigkeit schaffen.

---

## 5. Entwicklungsindikatoren: BIP, HDI & Gini-Koeffizient

Wie misst man den Entwicklungsstand eines Landes? Rein wirtschaftliche Masse reichen nicht aus:

| Indikator | Definition & Wertebereich | Vorteile | Grenzen / Kritik |
| :--- | :--- | :--- | :--- |
| **BIP / BNE pro Kopf** | Wert aller in einem Jahr produzierten Güter & Dienstleistungen (BIP = Inland, BNE = Inländer) geteilt durch Einwohnerzahl (oft **kaufkraftbereinigt, KKP/PPP**). | Einfach vergleichbar, misst wirtschaftliche Leistungsfähigkeit. | Sagt **nichts** über Einkommensverteilung, Umweltzerstörung, unbezahlte Haus-/Care-Arbeit, Gesundheit oder Freiheit aus! |
| **HDI** (*Human Development Index*, UNO) | Kombinierter Index zwischen **$0$ und $1$** aus 3 gleichgewichteten Dimensionen:<br>1. **Gesundheit** (Lebenserwartung)<br>2. **Bildung** (durchschnittliche & erwartete Schuljahre)<br>3. **Lebensstandard** (BNE/Kopf in KKP) | Erfasst Lebensqualität deutlich breiter als das BIP (z. B. Schweiz $\approx 0{,}967$, China $\approx 0{,}79$, Niger $\approx 0{,}41$). | Berücksichtigt weder **Einkommensungleichheit** noch **ökologische Nachhaltigkeit** oder **Menschenrechte** (dafür gibt es erweiterte Indizes wie IHDI). |
| **Gini-Koeffizient** | Mass für die **Ungleichverteilung** von Einkommen oder Vermögen (**$0$ = perfekte Gleichheit**, **$1$ bzw. $100$ = maximale Ungleichheit**, eine Person besitzt alles). | Zeigt soziale Disparitäten innerhalb eines Landes sichtbar auf (z. B. Südafrika $\approx 0{,}63$, USA $\approx 0{,}41$, China $\approx 0{,}38$, Schweiz $\approx 0{,}33$, Norwegen $\approx 0{,}27$). | Misst nur die Verteilung, nicht das absolute Wohlstandsniveau (ein sehr armes Land kann einen tiefen Gini haben!). |

> [!warning] Häufige Prüfungsfehler
> 1. **Promille ($\text{‰}$) vs. Prozent ($\%$):** Geburten- und Sterberaten werden fast immer in **Promille** angegeben! $G = 35\text{ ‰}$ und $S = 10\text{ ‰}$ ergibt $w = 25\text{ ‰} = \mathbf{2{,}5\,\%}$ (nicht $25\,\%$!).
> 2. **Phase 5 Sterberate:** In Phase 5 steigt die *rohe* Sterberate leicht an, **nicht** weil die Medizin schlechter wird, sondern weil der Anteil sehr alter Menschen in der Bevölkerung stark zugenommen hat!
> 3. **HDI-Komponenten:** Der HDI enthält **nicht** den Gini-Koeffizienten und **nicht** den $\text{CO}_2$-Ausstoss, sondern exakt: **Lebenserwartung, Bildung, BNE/Kopf (KKP)**.

---

## 💡 Musterbeispiele

> [!example] Musterbeispiel 1: Demografische Kennzahlen berechnen & einordnen
> **Aufgabenstellung:** Land X hat eine Geburtenrate von $G = 38\text{ ‰}$, eine Sterberate von $S = 10\text{ ‰}$ und eine Fertilitätsrate von $\text{TFR} = 5{,}1$. Land Y hat $G = 8{,}5\text{ ‰}$, $S = 11{,}5\text{ ‰}$ und $\text{TFR} = 1{,}3$.
> a) Berechnen Sie für beide Länder die natürliche Wachstumsrate in Prozent und für Land X die Verdopplungszeit.
> b) Ordnen Sie beide Länder dem Modell des demografischen Übergangs und der passenden Bevölkerungspyramide zu.
>
> **Schritt-für-Schritt-Lösung:**
> a) **Land X:**
>    $$w_X = G - S = 38\text{ ‰} - 10\text{ ‰} = 28\text{ ‰} = \mathbf{2{,}8\,\%}$$
>    $$T_2 \approx \frac{70}{2{,}8} = \mathbf{25\text{ Jahre}}$$
>    **Land Y:**
>    $$w_Y = 8{,}5\text{ ‰} - 11{,}5\text{ ‰} = -3{,}0\text{ ‰} = \mathbf{-0{,}3\,\%}\text{ (natürliche Schrumpfung!)}$$
> b) **Land X** befindet sich in **Phase 2 (frühtransformativ)** mit einer klassischen **Pyramidenform** (breite Basis, rasches Wachstum, z. B. Tansania/Uganda).
>    **Land Y** befindet sich in **Phase 5 (posttransformativ)** mit einer **Urnen-/Pilzform** (schmale Basis, Überalterung, z. B. Japan/Italien/Deutschland).

> [!example] Musterbeispiel 2: HDI vs. BIP pro Kopf interpretieren
> **Aufgabenstellung:** Land A (z. B. ein erdölexportierender Staat) hat ein sehr hohes BNE pro Kopf ($55\,000\text{ USD}$), aber einen eher mittleren HDI ($0{,}76$) und einen hohen Gini-Koeffizienten ($0{,}52$). Land B hat ein deutlich tieferes BNE pro Kopf ($22\,000\text{ USD}$), aber einen hohen HDI ($0{,}84$) und tiefen Gini ($0{,}29$). Interpretieren Sie diesen Befund!
>
> **Schritt-für-Schritt-Lösung:**
> - In **Land A** konzentriert sich der enorme Rohstoffreichtum auf eine kleine Elite (hoher Gini $= 0{,}52$). Ein grosser Teil der Bevölkerung profitiert kaum von den Einnahmen; Investitionen in breite **Bildung** und **Gesundheitsversorgung** sind unzureichend, weshalb der HDI trotz hohem Durchschnitts-BNE relativ tief bleibt.
> - In **Land B** ist der geringere materielle Wohlstand deutlich gerechter verteilt (tiefer Gini $= 0{,}29$) und wird gezielt in ein gutes Bildungs- und Gesundheitssystem investiert $\rightarrow$ höhere Lebenserwartung und Schulbildung führen zu einem deutlich höheren HDI.

---

## ✍️ Übungsaufgaben

> [!question] Aufgabe 1: Demografischer Übergang – Ursachen
> Erklären Sie, warum im Modell des demografischen Übergangs in Phase 2 zuerst die Sterberate stark sinkt, während die Geburtenrate erst in Phase 3 verzögert nachzieht (so genannte «demografische Schere»).

> [!success]- Lösung anzeigen
> **Sterberate sinkt sofort (Phase 2):** Medizinische Fortschritte (Impfungen, Antibiotika, sauberes Trinkwasser, Hygiene) und bessere Ernährung wirken unmittelbar und werden von allen Gesellschaften sofort akzeptiert $\rightarrow$ Kindersterblichkeit fällt rasch.
> **Geburtenrate sinkt verzögert (Phase 3):** Viele Kinder sind in traditionellen Agrargesellschaften tief kulturell/religiös verankert und dienen als **Arbeitskräfte** sowie einzige **Altersvorsorge**. Erst wenn Urbanisierung, Frauenbildung, Zugang zu Verhütungsmitteln, Berufstätigkeit von Frauen und erste staatliche Sozialsysteme greifen, ändern sich die Werte und der Kinderwunsch sinkt.

> [!question] Aufgabe 2: Bevölkerungswachstum & Verdopplungszeit
> Ein Land hat heute 40 Millionen Einwohner und eine konstante natürliche Wachstumsrate von $2{,}0\,\%$ pro Jahr (Wanderungssaldo = 0).
> a) Nach wie vielen Jahren hat sich die Bevölkerung (nach der 70er-Regel) auf 80 Millionen verdoppelt?
> b) Wie gross ist die Bevölkerung (exakt berechnet) nach 20 Jahren?

> [!success]- Lösung anzeigen
> a) $T_2 \approx \frac{70}{2{,}0} = \mathbf{35\text{ Jahre}}$.
> b) Exponentielles Wachstum: $N(20) = 40 \cdot (1 + 0{,}02)^{20} = 40 \cdot 1{,}02^{20} \approx 40 \cdot 1{,}4859 \approx \mathbf{59{,}4\text{ Mio. Einwohner}}$.

> [!question] Aufgabe 3: Überalterung in der Schweiz
> Die Schweiz hat eine Fertilitätsrate von ca. $1{,}35$ Kindern pro Frau, dennoch wächst ihre Gesamtbevölkerung seit Jahren kontinuierlich (aktuell rund 9 Mio. Einwohner).
> a) Wie ist dieser scheinbare Widerspruch zu erklären?
> b) Nennen Sie je zwei wirtschaftliche Chancen und zwei gesellschaftliche Herausforderungen dieser Entwicklung.

> [!success]- Lösung anzeigen
> a) Obwohl die natürliche Geburtenrate weit unter dem Bestandserhaltungsniveau ($2{,}1$) liegt, hat die Schweiz einen stark positiven **Wanderungssaldo** (Zuwanderung > Auswanderung, v. a. Arbeitsmigration aus der EU/EFTA dank Personenfreizügigkeit) sowie eine stetig steigende Lebenserwartung.
> b) **Chancen:** Deckung des akuten Fachkräftemangels (*Brain Gain*), Stabilisierung der AHV-Einnahmen durch junge Erwerbstätige, Wirtschaftswachstum.
> **Herausforderungen:** Hoher Druck auf Wohnungsmarkt (steigende Mieten) und Verkehrsinfrastruktur (Pendlerstaus, Zersiedelung), Integrationsbedarf und politische Spannungen (Dichtestress-Debatte).

> [!question] Aufgabe 4: Remittances und Brain Drain
> Diskutieren Sie anhand von zwei Pro- und zwei Kontra-Argumenten, ob Arbeitsmigration aus Entwicklungs- und Schwellenländern nach Europa dem Herkunftsland insgesamt eher nützt oder schadet.

> [!success]- Lösung anzeigen
> **Pro (Nutzen für Herkunftsland):**
> 1. **Remittances (Rücküberweisungen):** Direkte finanzielle Unterstützung der Familien $\rightarrow$ Armutsminderung, Investitionen in Bildung und Gesundheit.
> 2. **Entlastung des Arbeitsmarkts & Brain Circulation:** Geringere Jugendarbeitslosigkeit; bei späterer Rückkehr bringen Migrant*innen Know-how, Kapital und Netzwerke mit zurück.
> **Kontra (Schaden für Herkunftsland):**
> 1. **Brain Drain:** Verlust genau der am besten ausgebildeten, dynamischsten jungen Menschen (Ärzte, Ingenieure), deren Ausbildung das arme Land finanziert hat $\rightarrow$ Entwicklungshemmnis.
> 2. **Soziale Folgen & Abhängigkeit:** Zerbrechen von Familienstrukturen, Überalterung ländlicher Regionen und Abhängigkeit von Geldüberweisungen statt eigenem wirtschaftlichem Aufbau.

---

## 🧠 Active Recall (Selbsttest)

#flashcards

**Warum liegt das Bestandserhaltungsniveau bei $\text{TFR} \approx 2{,}1$ Kindern pro Frau und nicht bei $2{,}0$?** :: Weil statistisch etwas mehr Knaben als Mädchen geboren werden und ein kleiner Teil der Kinder das gebärfähige Alter nicht erreicht.
**In welcher Phase des demografischen Übergangs wächst die Bevölkerung am schnellsten?** :: Am Übergang von Phase 2 zu Phase 3 (wenn die Schere zwischen hoher Geburtenrate und stark gesunkener Sterberate am weitesten geöffnet ist).
**Welche Form hat die Bevölkerungspyramide eines Landes in Phase 5?** :: Urnen- oder Pilzform (sehr schmale Basis, breite ältere Jahrgänge).
**Was versteht man unter der «demografischen Dividende»?** :: Eine vorübergehende Phase nach raschem Geburtenrückgang, in der der Anteil der Menschen im erwerbsfähigen Alter besonders hoch ist (wenig Kinder, noch wenig Rentner) $\rightarrow$ grosses Wachstumspotenzial.
**Nenne die drei Dimensionen des HDI.** :: Gesundheit (Lebenserwartung), Bildung (Schuljahre) und Lebensstandard (BNE pro Kopf in KKP).
**Was bedeutet ein Gini-Koeffizient von $0{,}60$ im Vergleich zu $0{,}28$?** :: $0{,}60$ zeigt eine sehr starke Einkommensungleichheit an (z. B. Südafrika), $0{,}28$ eine relativ gleiche Verteilung (z. B. Skandinavien).
**Was sind Remittances?** :: Geldüberweisungen von Migrant*innen im Ausland an ihre Familien in den Herkunftsländern.
**Wie rechnet man die Verdopplungszeit aus einer jährlichen Wachstumsrate $w$ (in %) schnell aus?** :: Mit der 70er-Regel: $T_2 \approx 70 / w$.

---

## 🔗 Vernetzungen

- **Innerhalb Geografie:** [[05_Urbanisierung_Siedlungs_und_Raumplanung]] (Land-Stadt-Migration, Megacities), [[07_Geografie_der_Schweiz]] (Bevölkerung, Zuwanderung & Agglomerationen), [[08_Regionalgeografie_China_2027_und_USA]] (Chinas Ein-Kind-Politik, Hukou-System & rapide Überalterung; Migration in den USA)
- **Interdisziplinär:** [[08_Folgen_Reihen_und_Wachstum]] (Exponentielles Wachstum & Verdopplungszeit in der Mathematik), [[03_Industrialisierung_und_Soziale_Frage]] (Historischer demografischer Übergang in Europa)
