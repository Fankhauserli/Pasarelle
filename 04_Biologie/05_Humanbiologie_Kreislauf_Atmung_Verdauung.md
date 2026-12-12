---
title: "05 Humanbiologie: Kreislauf, Atmung, Verdauung und Niere"
subject: "Biologie"
chapter: 5
tags:
  - passerelle2027
  - biologie
  - humanbiologie
  - herz-kreislauf
  - atmung
  - verdauung
  - niere
bm_gap: "sehr hoch"
status: "offen"
estimated_hours: 12
---

[[04_Klassische_Genetik_Meiose_und_Gentechnik|⬅️ Kapitel 4]] | [[00_MOC_Biologie|🧬 MOC Biologie]] | [[06_Nervensystem_Sinnesorgane_und_Hormonsystem|Kapitel 6 ➡️]] | [[00_HOME_Passerelle_2027|🏠 Home]]

# ❤️ 05 Humanbiologie: Kreislauf, Atmung, Verdauung und Niere

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP03_Biologie_Mensch_Nerven_Hormone_Immunsystem|EP03: Mensch, Nerven, Hormone & Immunsystem]]
> ![[EP03_Biologie_Mensch_Nerven_Hormone_Immunsystem.mp3]]

> [!abstract] 🖼️ Anatomie des menschlichen Herzens (Wikimedia Commons)
> ![[Foto_Bio_Herz_Anatomie.png]]

> [!tip] GIBB Technische BM (TALS) Kontext
> In der Humanbiologie verbinden sich alle zellulären Grundlagen zu einem grossen technischen Gesamtsystem (**Gap: sehr hoch**): Das **Herz** ist eine zweistufige Verdrängerpumpe mit Rückschlagventilen (Klappen), die **Lunge** ein riesiger Gegenstrom-/Diffusions-Wärmetauscher für Gase, der **Verdauungstrakt** ein chemischer Bioreaktor mit verschiedenen pH-Zonen, und die **Niere** eine Ultrafiltrations- und Rückgewinnungsanlage. Wenn du diese vier Organsysteme als *Ver- und Entsorgungsnetzwerk der Zellen* denkst, greift alles logisch ineinander!

---

## 🎯 Lernziele (SMK-Richtlinien)

- [ ] Aufbau des **Herzens** (Vorhöfe, Kammern, Segel- & Taschenklappen), **Herzzyklus** (Systole/Diastole), **Erregungsleitungssystem** sowie **Lungen- und Körperkreislauf** exakt beschreiben können.
- [ ] **Arterien, Venen und Kapillaren** im Bau-Funktions-Zusammenhang vergleichen und die Entstehung des **Blutdrucks** erklären können.
- [ ] **Blutzusammensetzung**, **Blutgerinnung** sowie das **AB0- und Rhesus-Blutgruppensystem** (inkl. Transfusionsregeln und Rhesus-Inkompatibilität) beherrschen.
- [ ] Aufbau der **Atemwege**, **Atemmechanik**, **Gasaustausch** in den Alveolen, **$\text{O}_2$-Bindungskurve des Hämoglobins** (inkl. Bohr-Effekt) und **Atemregulation** erklären können.
- [ ] Mechanische und enzymatische **Verdauung** von Kohlenhydraten, Proteinen und Fetten in Mund, Magen, Dünndarm (inkl. Leber/Galle & Pankreas) und Dickdarm sowie die **Resorption** darstellen können.
- [ ] Aufbau eines **Nephrons** in der Niere sowie die Prozesse **Ultrafiltration (Primärharn)**, **Rückresorption (Sekundärharn)** und **Osmoregulation (ADH)** erklären können.

---

## 1. Herz-Kreislauf-System und Blut

### 1.1 Doppelter Blutkreislauf und Aufbau des Herzens
Das menschliche Herz ist ein faustgrosser Hohlmuskel, der durch die **Herzscheidewand (Septum)** vollständig in eine **rechte** und eine **linke** Hälfte getrennt ist (kein Mischblut!). Jede Hälfte besteht aus einem **Vorhof (Atrium)** und einer **Herzkammer (Ventrikel)**.

> [!info] Goldene Gefässregel (IMMER merken!)
> - **Arterien** führen Blut **VOM Herzen WEG** (unabhängig vom Sauerstoffgehalt!).
> - **Venen** führen Blut **ZUM Herzen HIN** (unabhängig vom Sauerstoffgehalt!).
> *(Ausnahme beim $\text{O}_2$-Gehalt: Die **Lungenarterie** transportiert $\text{O}_2$-armes Blut zur Lunge; die **Lungenvene** transportiert $\text{O}_2$-reiches Blut zum Herzen!)*

```mermaid
flowchart LR
    K["Körperkapillaren (O2-Abgabe, CO2-Aufnahme)"] -->|"Hohlvenen (O2-arm)"| RV["Rechter Vorhof"]
    RV -->|"Trikuspidalklappe"| RK["Rechte Kammer"]
    RK -->|"Lungenarterie (O2-arm)"| L["Lungenkapillaren (O2-Aufnahme, CO2-Abgabe)"]
    L -->|"Lungenvenen (O2-reich)"| LV["Linker Vorhof"]
    LV -->|"Mitralklappe"| LK["Linke Kammer (dicke Muskelwand!)"]
    LK -->|"Aorta (O2-reich)"| K
```

- **Herzklappen (Rückschlagventile):**
  - **Segelklappen** (zwischen Vorhof und Kammer: rechts Trikuspidal-, links Mitral-/Bikuspidalklappe) verhindern den Rückfluss in die Vorhöfe.
  - **Taschenklappen** (Ausgang der Kammern: Pulmonal- und Aortenklappe) verhindern den Rückfluss aus Lungenarterie/Aorta in die Kammern.
- **Struktur-Funktion:** Die Muskelwand der **linken Herzkammer** ist etwa dreimal so dick wie die der rechten, weil sie das Blut mit hohem Druck ($\approx 120\,\text{mmHg}$) durch den gesamten **Körperkreislauf** pumpen muss (rechte Kammer nur durch den nahen Lungenkreislauf, $\approx 25\,\text{mmHg}$).

### 1.2 Herzzyklus und Erregungsleitung
- **Systole (Kontraktions- / Austreibungsphase):** Kammern ziehen sich zusammen → Segelklappen schliessen sich (*1. Herzton*), Druck steigt, Taschenklappen öffnen sich → Blut wird in Aorta und Lungenarterie ausgeworfen (ca. $70\,\text{mL}$ Schlagvolumen in Ruhe).
- **Diastole (Entspannungs- / Füllungsphase):** Kammern erschlaffen → Taschenklappen schliessen sich (*2. Herzton*), Segelklappen öffnen sich → Blut strömt aus den Vorhöfen in die Kammern.
- **Autonomie des Herzens:** Das Herz schlägt **myogen** (ohne Nervenbefehl von aussen!). Der **Sinusknoten** im rechten Vorhof ist der natürliche Schrittmacher (ca. $60 - 80/\text{min}$). Die Erregung läuft über den **AV-Knoten** (kurze Verzögerung, damit Vorhöfe sich zuerst entleeren!) über das **His-Bündel**, die Tawara-Schenkel und **Purkinje-Fasern** in die Kammermuskulatur (messbar im **EKG**). Sympathikus/Parasympathikus passen lediglich die Frequenz an!

### 1.3 Blutgefässe und Blutdruck

| Gefässtyp | Wandaufbau | Druck & Strömung | Besonderheiten / Funktion |
| :--- | :--- | :--- | :--- |
| **Arterien** | Dicke, elastische Muskelwand | Hoch (Aorta: $120/80\,\text{mmHg}$), pulsatil | **Windkesselfunktion** der Aorta glättet den Blutstrom |
| **Kapillaren** | Nur **1 dünne Endothelzellschicht**! | Niedrig, sehr langsam | Riesige Gesamtfläche → **Stoffaustausch** ($\text{O}_2$, $\text{CO}_2$, Glucose, Abfall) per Diffusion |
| **Venen** | Dünnere, dehnbare Wand, grosses Lumen | Sehr niedrig ($< 10\,\text{mmHg}$) | **Venenklappen** + **Muskelpumpe** (Beinmuskeln drücken Venen zusammen) sichern Rücktransport zum Herzen |

### 1.4 Blut, Blutgerinnung und Blutgruppen
Blut (ca. $5 - 6\,\text{L}$) besteht zu ca. $55\,\%$ aus **Blutplasma** (Wasser, Proteine wie Albumin & Fibrinogen, Ionen, Nährstoffe) und zu ca. $45\,\%$ aus **Blutzellen** (Hämatokrit):
- **Erythrozyten (rote Blutkörperchen):** Kernlos, bikonkave Scheiben, prall gefüllt mit **Hämoglobin** → $\text{O}_2$-Transport. Lebensdauer ca. 120 Tage.
- **Leukozyten (weisse Blutkörperchen):** Immunabwehr (siehe [[07_Immunsystem_und_Gesundheit]]).
- **Thrombozyten (Blutplättchen):** Zellbruchstücke für die **Blutgerinnung**. Bei einer Gefässverletzung verklumpen Thrombozyten und setzen Gerinnungsfaktoren frei → eine Enzymkaskade aktiviert **Thrombin**, welches lösliches **Fibrinogen** in unlösliche **Fibrin-Fäden** umwandelt → ein Fasernetz verschliesst die Wunde (Wundschorf).

#### AB0- und Rhesus-Blutgruppensystem (Landsteiner)
Auf der Membran der Erythrozyten sitzen spezifische Zuckerstrukturen (**Antigene**); im Blutplasma schwimmen **Antikörper** gegen die jeweils *fremden* Antigene. Treffen passende Antigene und Antikörper aufeinander, verklumpen die Erythrozyten (**Agglutination** → lebensgefährliche Gefässverstopfung!).

| Blutgruppe | Genotypen | Antigene auf Erythrozyten | Antikörper im Plasma | Kann Blut **empfangen** von |
| :---: | :---: | :---: | :---: | :---: |
| **A** | $I^A I^A, I^A i$ | Antigen **A** | Anti-B | A, 0 |
| **B** | $I^B I^B, I^B i$ | Antigen **B** | Anti-A | B, 0 |
| **AB** | $I^A I^B$ (kodominant) | Antigen **A und B** | **keine** | A, B, AB, 0 (*Universalempfänger*) |
| **0** | $ii$ (rezessiv) | **keine** | Anti-A und Anti-B | nur 0 (*Universalspender* für Erythrozyten!) |

- **Rhesusfaktor (D):** $\text{Rh}^+$ ($DD$ oder $Dd$) besitzt das Antigen D; $\text{Rh}^-$ ($dd$) hat es nicht. Antikörper (Anti-D) werden erst **nach Erstkontakt** gebildet!
  - **Rhesus-Inkompatibilität in der Schwangerschaft:** Ist eine **$\text{Rh}^-$-Mutter** mit einem **$\text{Rh}^+$-Kind** schwanger, gelangt bei der **ersten Geburt** kindliches Blut in die Mutter → sie bildet Anti-D-Antikörper. Bei einer **zweiten $\text{Rh}^+$-Schwangerschaft** passieren diese Antikörper die Plazenta und zerstören die Erythrozyten des Fötus! *Prophylaxe:* Anti-D-Spritze direkt nach der ersten Geburt (fängt kindliche Erythrozyten ab, bevor die Mutter immunisiert wird).

---

## 2. Atmungssystem und Gasaustausch

### Atemwege und Atemmechanik
Luftweg: Nase/Mund → Rachen → Kehlkopf → **Luftröhre (Trachea**, mit Knorpelspangen & Flimmerepithel) → Bronchien → Bronchiolen → ca. 300 Millionen **Lungenbläschen (Alveolen)** (Gesamtoberfläche $\approx 70 - 100\,\text{m}^2$, entspricht einem halben Tennisplatz!).
- **Einatmung (aktiv):** **Zwerchfell** zieht sich zusammen und senkt sich ab + Zwischenrippenmuskeln heben den Brustkorb → Brustraum vergrössert sich → Unterdruck entsteht → Luft strömt passiv ein.
- **Ausatmung (in Ruhe passiv):** Muskeln entspannen sich, elastische Lunge zieht sich zusammen → Luft strömt aus.

### Gasaustausch, Hämoglobin und Bohr-Effekt
In den Alveolen trennt eine nur ca. $0{,}5\,\mu\text{m}$ dünne Schicht Luft und Blut. Der Austausch erfolgt rein durch **Diffusion** entlang der **Partialdruckgefälle**:
- Alveolarluft: $p(\text{O}_2) \approx 13{,}3\,\text{kPa}$, $p(\text{CO}_2) \approx 5{,}3\,\text{kPa}$.
- Ankommendes venöses Blut: $p(\text{O}_2) \approx 5{,}3\,\text{kPa}$, $p(\text{CO}_2) \approx 6{,}1\,\text{kPa}$.
→ $\text{O}_2$ diffundiert ins Blut, $\text{CO}_2$ in die Alveolen!

**Transport im Blut:**
- **$\text{O}_2$:** Zu $98{,}5\,\%$ reversibel gebunden an **Hämoglobin** (4 Untereinheiten mit je einem $\text{Fe}^{2+}$-Ion). Die **$\text{O}_2$-Bindungskurve** ist **sigmoidal (S-förmig)** aufgrund kooperativer Bindung: In der Lunge (hoher $p(\text{O}_2)$) ist Hämoglobin fast zu $100\,\%$ gesättigt; im Gewebe (mittlerer bis niedriger $p(\text{O}_2)$) fällt die Kurve steil ab → viel $\text{O}_2$ wird leicht abgegeben!
  - **Bohr-Effekt (Rechtsverschiebung):** In aktivem Muskelgewebe herrscht ein **tieferer pH-Wert** (durch $\text{CO}_2$ / Milchsäure) und eine **höhere Temperatur**. Das senkt die $\text{O}_2$-Affinität des Hämoglobins (Kurve verschiebt sich nach rechts) → **genau dort, wo Muskeln hart arbeiten, gibt Hämoglobin noch mehr $\text{O}_2$ ab!**
  - *(Fötales Hämoglobin HbF hat eine linksverschobene Kurve = höhere $\text{O}_2$-Affinität, um der Mutter in der Plazenta $\text{O}_2$ zu entreissen!)*
- **$\text{CO}_2$:** Wird zu ca. $80\,\%$ als gelöstes **Hydrogencarbonat ($\text{HCO}_3^-$)** im Blutplasma transportiert ($\text{CO}_2 + \text{H}_2\text{O} \rightleftharpoons \text{H}_2\text{CO}_3 \rightleftharpoons \text{H}^+ + \text{HCO}_3^-$, katalysiert durch Carboanhydrase).
- **Atemregulation:** Das Atemzentrum im verlängerten Rückenmark (Medulla oblongata) misst primär den **$\text{CO}_2$-Gehalt bzw. pH-Wert** des Blutes (nicht den $\text{O}_2$-Mangel!). Steigt $\text{CO}_2$ → pH sinkt → Atemfrequenz und -tiefe steigen sofort.

---

## 3. Verdauungssystem (Aufschluss und Resorption)

Makromoleküle aus der Nahrung (Stärke, Proteine, Fette) sind viel zu gross, um die Darmwand zu passieren. Durch **mechanische** (Zerkleinerung) und **enzymatische Verdauung** (Hydrolyse) werden sie in kleine, resorbierbare Bausteine zerlegt:

| Organ | Milieu (pH) | Wichtige Verdauungssekrete & Enzyme | Abbau / Funktion |
| :--- | :---: | :--- | :--- |
| **Mundhöhle** | neutral ($\approx 7$) | Speichel: **Speichel-Amylase** | Mechanisches Kauen; erste Spaltung von **Stärke** zu Maltose (Zweifachzucker) |
| **Magen** | stark sauer ($\text{pH } 1{,}5 - 2$) | **Salzsäure ($\text{HCl}$)** + **Pepsin** (aus inaktivem Pepsinogen) + Schutzschleim | $\text{HCl}$ tötet Bakterien ab, denaturiert Proteine, aktiviert Pepsin. **Pepsin** spaltet **Proteine** in kürzere Polypeptide. |
| **Zwölffingerdarm** (1. Teil Dünndarm) | leicht basisch ($\text{pH } 7{,}5 - 8$) | **Galle** (aus Leber/Gallenblase, *keine Enzyme!*); **Pankreassaft** ($\text{HCO}_3^-$ neutralisiert Magensäure + **Amylase, Trypsin, Lipasen**) | **Gallensalze emulgieren Fette** in winzige Tröpfchen (Oberflächenvergrösserung!). **Lipasen** spalten Fette in Glycerin + Fettsäuren; Amylase spaltet Stärke; Trypsin spaltet Proteine. |
| **Dünndarm** (Rest) | leicht basisch | Bürstensaum-Enzyme (Maltase, Laktase, Peptidasen) | Endspaltung zu **Monosacchariden (Glucose)**, **Aminosäuren**, **Fettsäuren/Glycerin**. **Resorption** ins Blut/Lymphe über **Darmfalten, Zotten und Mikrovilli** ($\approx 200\,\text{m}^2$ Oberfläche!). |
| **Dickdarm** | neutral | Darmflora (symbiotische Bakterien, produzieren Vitamin K & $\text{B}_{12}$) | **Rückresorption von Wasser** und Elektrolyten → Eindickung zum Kot. |

> [!info] Wichtige Rolle der Leber
> Alles nährstoffreiche Blut aus dem Darm fliesst zuerst über die **Pfortader** in die **Leber** (Stoffwechselzentrale!): Sie speichert überschüssige Glucose als **Glykogen**, entgiftet Schadstoffe (z. B. Alkohol, Ammoniak → **Harnstoff**), bildet Galle und reguliert den Blutzuckerspiegel.

---

## 4. Niere und Ausscheidung (Osmoregulation)

Die beiden Nieren filtern täglich ca. **$1500 - 1800\,\text{L}$ Blut** und regulieren den Wasser-, Salz- und Säure-Basen-Haushalt sowie die Ausscheidung von **Harnstoff** (Abbauprodukt des Proteinstoffwechsels).

### Das Nephron (Funktionseinheit – ca. 1 Million pro Niere)
1. **Ultrafiltration im Nierenkörperchen (Glomerulus & Bowman-Kapsel):**
   - Im Kapillarknäuel (**Glomerulus**) herrscht hoher Blutdruck → Wasser und alle **kleinen gelösten Moleküle** (Glucose, Aminosäuren, Ionen, Harnstoff) werden wie durch ein Sieb in die Bowman-Kapsel abgepresst. **Blutzellen und grosse Plasmaproteine bleiben im Blut zurück!**
   - Es entstehen täglich rund **$180\,\text{L}$ Primärharn**!
2. **Rückresorption im Nierenkanälchen (Tubulussystem & Henle-Schleife):**
   - Würden wir $180\,\text{L}$ ausscheiden, wären wir in Minuten verdurstet! Deshalb werden im Tubulussystem **$99\,\%$ des Wassers** (osmotisch) sowie **$100\,\%$ der Glucose und Aminosäuren** (aktiv!) und der Grossteil der Salze zurück ins Blut transportiert.
   - **Harnstoff** bleibt zum Grossteil im Kanälchen und wird stark aufkonzentriert → es bleiben nur ca. **$1{,}5\,\text{L}$ Endharn (Sekundärharn)** pro Tag!
3. **Hormonelle Feinregulation im Sammelrohr (ADH = Antidiuretisches Hormon):**
   - Bei **Wassermangel** (hohe Salzkonzentration im Blut) schüttet die Hypophyse **ADH** aus.
   - ADH bewirkt den Einbau von **Wasserkanälen (Aquaporinen)** in die Wand des Sammelrohrs → noch mehr Wasser strömt osmotisch zurück ins Blut → wenig, dunkelgelber, stark konzentrierter Urin!
   - *(Alkohol hemmt die ADH-Ausschüttung → man muss häufig aufs WC und verliert viel Wasser → "Kater"!)*

> [!warning] Häufige Prüfungsfehler
> 1. **Galle enthält KEINE Verdauungsenzyme!** Sie wirkt rein physikalisch als Emulgator (wie Spülmittel), damit die Lipasen der Bauchspeicheldrüse (Pankreas) eine grössere Angriffsfläche haben.
> 2. **Atemantrieb:** Nicht $\text{O}_2$-Mangel, sondern ein **erhöhter $\text{CO}_2$-Partialdruck** (bzw. sinkender pH-Wert) ist der stärkste Atemreiz!
> 3. **Glucose im Urin:** Bei gesunden Menschen ist der Endharn **100 % glucosefrei** (komplette Rückresorption). Tritt Glucose im Urin auf, ist die Rückresorptionskapazität überschritten → klassisches Zeichen für **Diabetes mellitus**!

---

## 💡 Musterbeispiele

> [!example] Musterbeispiel 1: Bohr-Effekt und Kohlenmonoxid-Vergiftung
> **Aufgabe:** a) Warum ist die Rechtsverschiebung der $\text{O}_2$-Bindungskurve (Bohr-Effekt) beim Joggen physiologisch extrem sinnvoll?
> b) Warum führt das Einatmen von Kohlenmonoxid ($\text{CO}$, z. B. bei einem defekten Kamin) trotz völlig normaler Lungenfunktion rasch zum Ersticken?
>
> **Lösung:**
> a) Beim Joggen produzieren die Beinmuskeln durch intensive Zellatmung (und ggf. Milchsäuregärung) viel $\text{CO}_2$, $\text{H}^+$-Ionen (pH sinkt) und Wärme. Durch den **Bohr-Effekt** sinkt genau in den Muskelkapillaren die $\text{O}_2$-Affinität des Hämoglobins (Rechtsverschiebung), sodass bei gleichem $p(\text{O}_2)$ deutlich mehr Sauerstoff vom Hämoglobin freigesetzt wird und in die arbeitenden Muskeln diffundieren kann.
> b) Kohlenmonoxid ($\text{CO}$) bindet an dieselbe $\text{Fe}^{2+}$-Bindungsstelle des Hämoglobins wie $\text{O}_2$, jedoch mit einer **ca. 200- bis 300-fach höheren Affinität** (kompetitive Blockade). Dadurch wird die $\text{O}_2$-Bindung blockiert und das Hämoglobin gibt zudem den restlichen gebundenen Sauerstoff nicht mehr an das Gewebe ab → inneres Ersticken trotz intakter Lunge.

> [!example] Musterbeispiel 2: Warum verdaut sich der Magen nicht selbst?
> **Aufgabe:** Im Magen herrscht ein pH-Wert von $1{,}5 - 2$ und das stark eiweissspaltende Enzym Pepsin ist aktiv. Nenne drei Schutzmechanismen, die verhindern, dass die eigene Magenwand (die selbst aus Proteinen besteht!) verdaut wird.
>
> **Lösung:**
> 1. **Schleimschicht:** Spezielle Zellen der Magenschleimhaut sondern einen zähen, basischen ($\text{HCO}_3^-$-haltigen) Schleim ab, der die Magenwand wie eine Barriere überzieht und eindringende $\text{HCl}$ direkt an der Wand neutralisiert.
> 2. **Inaktive Vorstufe (Proenzym):** Pepsin wird von den Drüsenzellen als inaktives **Pepsinogen** abgegeben und erst im Magenlumen durch die Salzsäure (Abspaltung eines Peptidstücks) zum aktiven Pepsin umgewandelt.
> 3. **Schnelle Zellerneuerung:** Die Epithelzellen der Magenschleimhaut erneuern sich alle paar Tage vollständig durch Mitose.

---

## ✍️ Übungsaufgaben

> [!question] Aufgabe 1: Weg eines roten Blutkörperchens
> Verfolge den exakten Weg eines Erythrozyten von einer Kapillare im rechten grossen Zeh bis zu einer Kapillare im Gehirn. Nenne dabei alle durchlaufenen Herzräume, Herzklappen und grossen Gefässe in der richtigen Reihenfolge.
>
> > [!success]- Lösung anzeigen
> > Fusskapillare → Beinvenen → **untere Hohlvene** → **rechter Vorhof** → **Trikuspidalklappe** (Segelklappe) → **rechte Herzkammer** → **Pulmonalklappe** (Taschenklappe) → **Lungenarterie** → **Lungenkapillaren** ($\text{O}_2$-Aufnahme!) → **Lungenvenen** → **linker Vorhof** → **Mitralklappe** (Segelklappe) → **linke Herzkammer** → **Aortenklappe** (Taschenklappe) → **Aorta** → Halsschlagader (Arterie) → Gehirnkapillare.

> [!question] Aufgabe 2: Blutgruppen-Verträglichkeit
> Ein Unfallopfer hat die Blutgruppe **B negativ ($\text{Rh}^-$)**. Im Notfall stehen Erythrozytenkonzentrate der Gruppen **0 positiv**, **0 negativ**, **AB negativ** und **B negativ** bereit. Welche davon dürfen transfundiert werden, und was würde bei den ungeeigneten passieren?
>
> > [!success]- Lösung anzeigen
> > - **Erlaubt:** **B negativ** und **0 negativ** (tragen weder Antigen A noch Antigen D; werden von den Anti-A-Antikörpern des Patienten nicht angegriffen).
> > - **Verboten:**
> >   - **AB negativ:** Trägt Antigen A → die Anti-A-Antikörper des Empfängers führen zur sofortigen, lebensgefährlichen **Agglutination (Verklumpung)**.
> >   - **0 positiv:** Trägt das Rhesus-Antigen D → der $\text{Rh}^-$-Empfänger wird immunisiert und bildet Anti-D-Antikörper (bei wiederholter Gabe oder Schwangerschaft lebensgefährliche Hämolyse!).

> [!question] Aufgabe 3: Nierenfunktion & Diagnose
> Bei einer Urinuntersuchung zweier Patienten werden folgende Befunde erhoben:
> - Patient A: Hohe Konzentration von **Proteinen (Albumin)** im Endharn.
> - Patient B: Normale Proteinfreiheit, aber sehr hohe Menge an **Glucose** im Endharn.
> Ordne beiden Befunden den jeweils gestörten Teilprozess im Nephron bzw. die wahrscheinliche Ursache zu.
>
> > [!success]- Lösung anzeigen
> > - **Patient A:** Störung der **Ultrafiltration im Glomerulus** (z. B. Nierenentzündung / beschädigter Filter). Normalerweise sind Proteine zu gross, um den Glomerulus-Filter zu passieren.
> > - **Patient B:** Überlastung der **aktiven Rückresorption im Tubulus** (klassisches Zeichen für **Diabetes mellitus**). Der Blutzuckerspiegel ist so extrem hoch, dass die Transportproteine (Carrier) im Tubulus gesättigt sind und nicht mehr alle Glucose aus dem Primärharn zurückholen können.

> [!question] Aufgabe 4: Hyperventilation vor dem Streckentauchen
> Warum ist bewusstes, starkes **Hyperventilieren** (sehr schnelles, tiefes Atmen) direkt vor dem Apnoetauchen lebensgefährlich (Gefahr des "Flachwasser-Blackouts")? Erkläre anhand der Atemregulation!
>
> > [!success]- Lösung anzeigen
> > Durch Hyperventilation wird kaum mehr $\text{O}_2$ ins Blut geladen (Hämoglobin ist ohnehin schon zu $\approx 98\,\%$ gesättigt), aber es wird massiv **$\text{CO}_2$ abgeatmet**! Da der Atemreiz im Gehirn primär über den **$\text{CO}_2$-Anstieg** ausgelöst wird, bleibt das Warnsignal ("Luftnot!") beim Tauchen viel zu lange aus. Der Sauerstoffgehalt im Blut sinkt unterdessen unter die kritische Grenze → plötzliche Bewusstlosigkeit unter Wasser ohne vorherige Atemnot!

---

## 🧠 Active Recall (Selbsttest)

#flashcards

**Welche Arterie im menschlichen Körper führt sauerstoffarmes Blut, und welche Vene führt sauerstoffreiches Blut?** :: **Lungenarterie** ($\text{O}_2$-arm, vom rechten Ventrikel zur Lunge) und **Lungenvene** ($\text{O}_2$-reich, von der Lunge zum linken Vorhof).
**Warum ist die Muskelwand der linken Herzkammer viel dicker als die der rechten?** :: Die linke Kammer muss das Blut mit viel höherem Druck durch den gesamten grossen Körperkreislauf pumpen (rechte Kammer nur durch den kurzen Lungenkreislauf).
**Welche Funktion hat die Galle bei der Fettverdauung, und wo wird sie produziert?** :: Sie wird in der **Leber** produziert (in der Gallenblase gespeichert) und **emulgiert Fette** in winzige Tröpfchen (Oberflächenvergrösserung für Lipasen; enthält keine Enzyme!).
**Welches Enzym spaltet Proteine im Magen, und welches spaltet Stärke im Mund?** :: Magen: **Pepsin** (bei pH 2); Mund: **Speichel-Amylase** (bei pH 7).
**Warum ist die Dünndarmwand mit Falten, Zotten und Mikrovilli ausgestattet?** :: Extreme **Oberflächenvergrösserung** ($\approx 200\,\text{m}^2$) für eine schnelle und vollständige Resorption der Nährstoffe.
**Wie viel Primärharn entsteht pro Tag, und wie viel Endharn wird ausgeschieden?** :: Ca. **$180\,\text{L}$ Primärharn** → durch $99\,\%$ Rückresorption nur ca. **$1{,}5\,\text{L}$ Endharn**.
**Wie wirkt das Hormon ADH auf die Niere?** :: Es baut **Aquaporine** (Wasserkanäle) ins Sammelrohr ein → mehr Wasser wird osmotisch zurückgewonnen → konzentrierter Urin.
**Warum kann eine Person mit Blutgruppe 0 als Universalspender (für Erythrozyten), aber nicht als Universalempfänger dienen?** :: Erythrozyten der Gruppe 0 tragen **keine Antigene (A/B)** (werden von fremden Antikörpern nicht angegriffen). Im eigenen Plasma besitzt Gruppe 0 aber **sowohl Anti-A als auch Anti-B**, sodass fremde Erythrozyten mit A oder B sofort verklumpen würden.

---

## 🔗 Vernetzungen

- **Biologie:** [[01_Zellbiologie_und_Biomembranen]] (Diffusion, Osmose, Aquaporine), [[02_Enzyme_und_Stoffwechsel_Atmung_Photosynthese]] (pH-Optimum von Verdauungsenzymen, Zellatmung), [[04_Klassische_Genetik_Meiose_und_Gentechnik]] (Vererbung der AB0-Blutgruppen), [[06_Nervensystem_Sinnesorgane_und_Hormonsystem]] (Regulation von Herzfrequenz & ADH), [[07_Immunsystem_und_Gesundheit]] (Leukozyten & Antikörper)
- **Chemie:** [[05_Saeuren_Basen_pH_und_Puffer]] (Magensäure, Hydrogencarbonat-Blutpuffer), [[08_Biomolekuele_und_Kunststoffe]] (Kohlenhydrate, Proteine, Fette)
