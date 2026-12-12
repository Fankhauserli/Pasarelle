---
title: "06 Nervensystem, Sinnesorgane und Hormonsystem"
subject: "Biologie"
chapter: 6
tags:
  - passerelle2027
  - biologie
  - neurobiologie
  - nervensystem
  - sinnesorgane
  - hormonsystem
bm_gap: "hoch"
status: "offen"
estimated_hours: 14
---

[[05_Humanbiologie_Kreislauf_Atmung_Verdauung|⬅️ Kapitel 5]] | [[00_MOC_Biologie|🧬 MOC Biologie]] | [[07_Immunsystem_und_Gesundheit|Kapitel 7 ➡️]] | [[00_HOME_Passerelle_2027|🏠 Home]]

# ⚡ 06 Nervensystem, Sinnesorgane und Hormonsystem

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP03_Biologie_Mensch_Nerven_Hormone_Immunsystem|EP03: Mensch, Nerven, Hormone & Immunsystem]]
> ![[EP03_Biologie_Mensch_Nerven_Hormone_Immunsystem.mp3]]

> [!abstract] 🖼️ Visuelle Übersicht: Aktionspotential & Chemische Synapse
> ![[Grafik_Bio_Aktionspotential_Synapse.jpg]]

> [!tip] GIBB Technische BM (TALS) Kontext
> Hier kannst du dein **Elektrotechnik-, Physik- und Regelungstechnik-Wissen** voll ausspielen! Das Nervensystem ist ein **digital-elektrisches Datennetzwerk**: Aktionspotentiale sind normierte Spannungspulse ("Alles-oder-Nichts"-Bits, codiert über Pulsfrequenz!), Synapsen sind chemisch geschaltete Relais mit Signalverarbeitung (Summation von + und - Eingängen), das Auge ist eine Kamera mit variabler Linsenbrechkraft ([[07_Geometrische_und_Wellenoptik]]), und das Hormonsystem arbeitet mit klassischen **Regelkreisen und negativer Rückkopplung**!

---

## 🎯 Lernziele (SMK-Richtlinien)

- [ ] Den Aufbau eines **Neurons** (Dendriten, Soma, Axonhügel, Axon, Myelinscheide, Ranviersche Schnürringe, Endknöpfchen) beschreiben können.
- [ ] Entstehung des **Ruhepotentials** ($-70\,\text{mV}$) und alle Phasen des **Aktionspotentials** (Depolarisation, Repolarisation, Hyperpolarisation, Refraktärzeit) über Ionenkanäle ($\text{Na}^+, \text{K}^+$) exakt erklären können.
- [ ] **Kontinuierliche** und **saltatorische Erregungsleitung** vergleichen können.
- [ ] Die Signalübertragung an einer **chemischen Synapse** (inkl. $\text{Ca}^{2+}$, Exozytose, Neurotransmitter, Abbau), **EPSP/IPSP**, **räumliche/zeitliche Summation** und die Wirkung von **Synapsengiften** analysieren können.
- [ ] Gliederung des Nervensystems (**ZNS/PNS**, **Sympathikus vs. Parasympathikus**) und den **Reflexbogen** erklären können.
- [ ] Bau und Funktion von **Auge** (Akkommodation, Stäbchen/Zapfen, Phototransduktion) und **Ohr** (Schallleitung, Cochlea/Haarzellen) beschreiben können.
- [ ] Das **Hormonsystem** (Peptid- vs. Steroidhormone, Hypothalamus-Hypophysen-Achse, negative Rückkopplung, **Blutzuckerregulation** Insulin/Glucagon, Stressreaktion, **Menstruationszyklus**) beherrschen.

---

## 1. Aufbau eines Neurons und Neurophysiologie

### Bau einer Nervenzelle (Neuron)
- **Dendriten:** Verzweigte Fortsätze → empfangen Signale von anderen Neuronen.
- **Zellkörper (Soma):** Enthält Zellkern und Organellen → Stoffwechselzentrale.
- **Axonhügel:** Ursprung des Axons → hier werden eingehende Signale verrechnet und **Aktionspotentiale ausgelöst**.
- **Axon (Neurit):** Langes "Kabel" (bis $> 1\,\text{m}$ lang!) → leitet elektrische Impulse zu den **synaptischen Endknöpfchen**.
- **Myelinscheide (Markscheide):** Isolierschicht aus Gliazellen (Schwannsche Zellen), die das Axon umwickelt; unterbrochen von blanken **Ranvierschen Schnürringen**.

### 1.1 Das Ruhepotential (ca. $-70\,\text{mV}$)
An der Membran eines ruhenden Neurons herrscht eine elektrische Spannung: Das Zellinnere ist gegenüber aussen **negativ geladen** ($-70\,\text{mV}$). **Ursachen:**
1. **Ungleiche Ionenverteilung:** Aussen herrscht viel **$\text{Na}^+$** und $\text{Cl}^-$, innen viel **$\text{K}^+$** und grosse, negativ geladene **organische Anionen ($A^-$, Proteine)**.
2. **Selektive Permeabilität:** Im Ruhezustand sind fast nur **$\text{K}^+$-Leckkanäle** geöffnet ($\text{Na}^+$-Kanäle sind geschlossen!). $\text{K}^+$-Ionen diffundieren entlang ihres Konzentrationsgefälles nach aussen; die grossen $A^-$-Anionen können nicht folgen → innen wird es negativ, aussen positiv. Die entstehende elektrische Anziehung bremst den weiteren $\text{K}^+$-Ausstrom, bis sich ein Gleichgewicht bei ca. $-70\,\text{mV}$ einstellt.
3. **$\text{Na}^+/\text{K}^+$-Pumpe:** Da doch ganz wenige $\text{Na}^+$-Ionen einsickern, pumpt die $\text{Na}^+/\text{K}^+$-ATPase unter ATP-Verbrauch laufend **$3\,\text{Na}^+$ hinaus und $2\,\text{K}^+$ hinein** und hält die Gradienten langfristig stabil.

### 1.2 Das Aktionspotential (AP) – "Alles-oder-Nichts-Prinzip"
Wird das Membranpotential am Axonhügel über den **Schwellenwert** (ca. **$-50\,\text{mV}$**) angehoben (depolarisiert), läuft eine standardisierte Spannungsspitze von ca. $1 - 2\,\text{ms}$ Dauer ab:

1. **Depolarisation (Aufstrich, $-50\,\text{mV} \rightarrow +30\,\text{mV}$):** Spannungsgesteuerte **$\text{Na}^+$-Kanäle** öffnen sich schlagartig → massiver **$\text{Na}^+$-Einstrom** in die Zelle (positive Rückkopplung!) → Ladungsumkehr (**Overshoot** bis $+30\,\text{mV}$).
2. **Repolarisation ($+30\,\text{mV} \rightarrow -70\,\text{mV}$):** Nach ca. $1\,\text{ms}$ **inaktivieren** die $\text{Na}^+$-Kanäle automatisch (sie blockieren sich selbst!). Gleichzeitig öffnen sich zeitverzögert spannungsgesteuerte **$\text{K}^+$-Kanäle** → massiver **$\text{K}^+$-Ausstrom** → das Zellinnere wird rasch wieder negativ.
3. **Hyperpolarisation (Unterschwingen, bis ca. $-85\,\text{mV}$):** Die $\text{K}^+$-Kanäle schliessen etwas träge → kurzzeitig noch negativer als $-70\,\text{mV}$, danach Rückkehr zum Ruhepotential.
4. **Refraktärzeit:** Solange die $\text{Na}^+$-Kanäle inaktiviert sind (ca. $1 - 2\,\text{ms}$), kann **kein neues Aktionspotential** ausgelöst werden. **Biologischer Sinn:** (a) Verhindert das Zurücklaufen der Erregung (Einbahnstrasse!), (b) begrenzt die maximale Frequenz (auf ca. $500\,\text{Hz}$).

> [!info] Informationscodierung im Nervensystem
> Nach dem **Alles-oder-Nichts-Prinzip** hat jedes Aktionspotential exakt dieselbe Höhe ($+30\,\text{mV}$) – egal ob ein Reiz schwach (knapp über Schwelle) oder extrem stark ist! Die **Reizstärke** wird daher ausschliesslich über die **Frequenz der Aktionspotentiale** (Anzahl AP pro Sekunde) codiert (**Frequenzcodierung**).

### 1.3 Erregungsleitung entlang des Axons
- **Kontinuierliche Erregungsleitung (unmyelinisierte Axone, z. B. Wirbellose, Schmerzfasern):** Das AP muss Punkt für Punkt an jedem Membranabschnitt neu ausgelöst werden → **langsam** (ca. $1 - 5\,\text{m/s}$) und hoher ATP-Verbrauch.
- **Saltatorische ("sprunghafte") Erregungsleitung (myelinisierte Axone bei Wirbeltieren):** Die isolierende Myelinscheide verhindert Ionenströme; APs entstehen nur an den **Ranvierschen Schnürringen** (ca. alle $1\,\text{mm}$). Das elektrische Feld springt extrem schnell von Schnürring zu Schnürring → **sehr schnell** (bis **$120\,\text{m/s}$**) und extrem energiesparend! *(Bei Multipler Sklerose wird die Myelinscheide zerstört → Lähmungen!)*

---

## 2. Chemische Synapse und Informationsverarbeitung

An der **chemischen Synapse** wird das elektrische Signal in ein **chemisches Signal** (Neurotransmitter) übersetzt, über den ca. $20\,\text{nm}$ breiten **synaptischen Spalt** geschickt und an der Folgezelle wieder in ein elektrisches Signal gewandelt.

```mermaid
flowchart LR
    A["1. AP erreicht Endknöpfchen"] --> B["2. Spannungsgesteuerte Ca2+-Kanäle öffnen -> Ca2+-Einstrom"]
    B --> C["3. Vesikel verschmelzen mit Membran (Exozytose von Neurotransmitter)"]
    C --> D["4. Diffusion über Spalt -> Bindung an Rezeptor-Ionenkanäle"]
    D --> E["5a. Na+-Einstrom -> EPSP (erregend) ODER 5b. Cl--Einstrom / K+-Ausstrom -> IPSP (hemmend)"]
    E --> F["6. Enzymatischer Abbau / Wiederaufnahme des Transmitters"]
```

### Erregende vs. hemmende Synapsen & Verrechnung (Summation)
- **Erregende Synapse (z. B. Acetylcholin, Glutamat):** Öffnet $\text{Na}^+$-Kanäle → Depolarisation = **EPSP** (*Exzitatorisches Postsynaptisches Potential*) → bringt das Neuron *näher* an den Schwellenwert.
- **Hemmende Synapse (z. B. GABA, Glycin):** Öffnet $\text{Cl}^-$-Kanäle (Einstrom) oder $\text{K}^+$-Kanäle (Ausstrom) → Hyperpolarisation = **IPSP** (*Inhibitorisches Postsynaptisches Potential*) → entfernt das Neuron *weiter* vom Schwellenwert.
- **Verrechnung am Axonhügel:** Ein einzelnes EPSP reicht meist nicht für den Schwellenwert! Das Neuron verrechnet alle Signale durch:
  - **Zeitliche Summation:** Mehrere EPSPs treffen kurz hintereinander an *derselben* Synapse ein und addieren sich.
  - **Räumliche Summation:** EPSPs und IPSPs treffen gleichzeitig an *verschiedenen* Synapsen ein und werden algebraisch summiert (EPSP + IPSP können sich gegenseitig aufheben!). Nur wenn die Summe am Axonhügel $\ge -50\,\text{mV}$ erreicht, feuert ein AP!

### Synapsengifte (häufige Transferaufgabe!)
- **Botulinumtoxin (Botox):** Hemmt die Exozytose von Acetylcholin an der motorischen Endplatte → **schlaffe Lähmung** (keine Muskelkontraktion).
- **Curare (Pfeilgift):** Blockiert kompetitiv die Acetylcholin-Rezeptoren auf dem Muskel → **schlaffe Lähmung** (Atemstillstand).
- **Alkylphosphate / E605 / Sarin:** Hemmen das Abbauenzym **Acetylcholinesterase** → Acetylcholin bleibt dauerhaft im Spalt → Dauererregung → **krampfartige Lähmung (Krampf)**.
- **Nikotin:** Bindet wie Acetylcholin an Rezeptoren (Agonist), wird aber nicht von der Esterase abgebaut → Dauererregung.

---

## 3. Gliederung des Nervensystems & Reflexbogen

- **Zentrales Nervensystem (ZNS):** Gehirn + Rückenmark (Verarbeitung & Steuerung).
- **Peripheres Nervensystem (PNS):** Alle Nerven ausserhalb von ZNS.
  - **Somatisches NS:** Bewusst steuerbar (Skelettmuskulatur, Sinnesorgane).
  - **Vegetatives (autonomes) NS:** Unbewusste Steuerung der inneren Organe durch zwei Gegenspieler:
    - **Sympathikus ("Fight or Flight" – Leistung & Stress):** Herzschlag ↑, Bronchien weit, Pupillen weit, Blutzucker ↑, **Verdauung ↓**.
    - **Parasympathikus ("Rest and Digest" – Ruhe & Erholung):** Herzschlag ↓, Bronchien eng, Pupillen eng, **Verdauung ↑**.
- **Reflexbogen (z. B. Kniesehnenreflex):** Unwillkürliche, blitzschnelle Schutzreaktion **ohne Beteiligung des Gehirns** (nur über das Rückenmark!):
  *Reiz → Rezeptor (Muskelspindel) → sensorisches (afferentes) Neuron → Rückenmark (Synapse) → motorisches (efferentes) Neuron → Effektor (Muskelkontraktion).*

---

## 4. Sinnesorgane: Auge und Ohr

### Das menschliche Auge
- **Optischer Apparat:** Licht tritt durch **Hornhaut** → Pupille (Lichtmenge reguliert durch **Iris**) → **Linse** → Glaskörper auf die **Netzhaut (Retina)**.
- **Akkommodation (Scharfstellen):**
  - *Fernsicht:* Ziliarmuskel entspannt → Zonulafasern gespannt → Linse wird **flach** gezogen (geringe Brechkraft).
  - *Nahsicht:* Ziliarmuskel zieht sich zusammen → Fasern erschlaffen → Linse kugelt sich elastisch **rund** ab (hohe Brechkraft).
- **Netzhaut (Retina):**
  - **Stäbchen ($\approx 120\,\text{Mio.}$):** Extrem lichtempfindlich, aber nur **Hell-Dunkel-Sehen** (Dämmerung/Nacht).
  - **Zapfen ($\approx 6\,\text{Mio.}$):** Brauchen viel Licht, ermöglichen **Farbsehen** (3 Typen: Rot-, Grün-, Blau-Zapfen) und scharfes Sehen (konzentriert im **Gelben Fleck / Fovea**).
  - **Blinder Fleck:** Austrittsstelle des Sehnervs → keine Photorezeptoren!
  - **Phototransduktion:** Licht spaltet das Sehpigment **Rhodopsin** (Retinal ändert seine Form) → schliesst $\text{Na}^+$-Kanäle → Hyperpolarisation der Sinneszelle → Signal über Bipolar- und Ganglienzellen ans Sehzentrum im Gehirn.

### Das menschliche Ohr
1. **Aussenohr:** Ohrmuschel & Gehörgang leiten Schallwellen zum **Trommelfell**.
2. **Mittelohr:** Die 3 **Gehörknöchelchen (Hammer, Amboss, Steigbügel)** verstärken den Schalldruck (Impedanzanpassung von Luft auf Flüssigkeit!) und übertragen ihn aufs ovale Fenster.
3. **Innenohr (Hörschnecke / Cochlea):** Flüssigkeitsgefüllte Gänge mit der **Basilarmembran** (Ort des Corti-Organs mit **Haarsinneszellen**). Verschiedene Tonhöhen bringen unterschiedliche Stellen der Basilarmembran zum Schwingen (**Ortstheorie:** hohe Töne am Anfang/Schneckenbasis, tiefe Töne an der Spitze) → Haarzellen biegen sich um → Ionenkanäle öffnen sich → Hörnerv. *(Im Innenohr sitzen auch die 3 Bogengänge = Gleichgewichtsorgan!)*

---

## 5. Hormonsystem (Endokrines System)

Während das Nervensystem **schnell, elektrisch und punktgenau** über Kabel kommuniziert, arbeitet das **Hormonsystem langsam, chemisch und breitflächig** über das **Blut**. **Hormone** sind chemische Botenstoffe, die in **endokrinen Drüsen** gebildet und ins Blut abgegeben werden; sie wirken nur an **Zielzellen mit passenden Rezeptoren** (Schlüssel-Schloss-Prinzip).

| Hormonklasse | Chemische Natur | Rezeptor-Ort | Wirkungsmechanismus | Beispiele |
| :--- | :--- | :--- | :--- | :--- |
| **Peptidhormone** (und Aminosäurederivate) | Wasserlöslich (hydrophil) → können Membran **nicht** passieren! | **Auf der Zellmembran** (aussen) | Aktivieren einen **Second Messenger** im Zellinneren (z. B. **cAMP**) → rasche Enzymaktivierung | Insulin, Glucagon, Adrenalin, ADH |
| **Steroidhormone** | Fettlöslich (lipophil, aus Cholesterin) → **diffundieren durch die Membran**! | **Im Zytoplasma / Zellkern** | Hormon-Rezeptor-Komplex bindet direkt an die **DNA** → schaltet **Gene an/aus** (Transkription, langsamer aber langanhaltend!) | Testosteron, Östrogen, Progesteron, Cortisol |

### 5.1 Hierarchische Steuerung & Negative Rückkopplung
Die oberste Schaltzentrale ist der **Hypothalamus** (Schnittstelle zwischen Nerven- und Hormonsystem im Gehirn). Er steuert über Releasing-Hormone die **Hypophyse** (Hirnanhangsdrüse), welche wiederum untergeordnete Drüsen (z. B. Schilddrüse, Nebennierenrinde, Keimdrüsen) steuert.
- **Negative Rückkopplung:** Steigt die Konzentration des Zielhormons (z. B. Schilddrüsenhormon Thyroxin oder Cortisol) im Blut an, **hemmt** es selbst den Hypothalamus und die Hypophyse → die weitere Produktion wird gedrosselt → der Hormonspiegel bleibt konstant (Homöostase)!

### 5.2 Blutzuckerregulation (Antagonistisches Prinzip – Prüfungsklassiker!)
Der normale Blutzuckerspiegel liegt bei ca. **$80 - 100\,\text{mg/dL}$** ($\approx 4{,}5 - 5{,}5\,\text{mmol/L}$) und wird von der **Bauchspeicheldrüse (Pankreas, Langerhans-Inseln)** durch zwei Gegenspieler (Antagonisten) geregelt:
- **Nach einer Mahlzeit (Blutzucker ↑):** $\beta$-Zellen schütten **Insulin** aus → öffnet Glucosekanäle (GLUT4) in Muskel- und Fettzellen; Leber baut Glucose zu Speicher-**Glykogen** um → **Blutzucker sinkt**.
- **Bei Hunger / Sport (Blutzucker ↓):** $\alpha$-Zellen schütten **Glucagon** aus → Leber spaltet Glykogen wieder in Glucose (und gibt es ins Blut ab) → **Blutzucker steigt**.
- **Diabetes mellitus:**
  - *Typ 1:* Autoimmunerkrankung → $\beta$-Zellen zerstört → **absoluter Insulinmangel** (Therapie: Insulin spritzen).
  - *Typ 2:* **Insulinresistenz** der Zielzellen (oft durch Übergewicht/Bewegungsmangel) → Zellen reagieren nicht mehr auf Insulin.

### 5.3 Stressreaktion & Menstruationszyklus
- **Stress:** Akuter Stress (Sekunden): Sympathikus aktiviert das **Nebennierenmark** → **Adrenalin/Noradrenalin** (Herz ↑, Blutzucker ↑). Chronischer Stress (Stunden/Tage): Hypothalamus-Hypophyse aktiviert **Nebennierenrinde** → **Cortisol** (mobilisiert langfristig Energie, dämpft aber das Immunsystem!).
- **Weiblicher Menstruationszyklus (ca. 28 Tage):**
  1. *Follikelphase (Tag 1–14):* Hypophyse schüttet **FSH** aus → Eibläschen (Follikel) reift im Eierstock und bildet **Östrogen** → Gebärmutterschleimhaut baut sich auf.
  2. *Eisprung / Ovulation (ca. Tag 14):* Hoher Östrogenspiegel löst (ausnahmsweise **positive Rückkopplung!**) einen steilen **LH-Peak** der Hypophyse aus → Follikel platzt, Eizelle wird freigesetzt.
  3. *Lutealphase (Tag 15–28):* Aus dem Follikelrest entsteht der **Gelbkörper**, der viel **Progesteron** bildet → Gebärmutterschleimhaut wird für Einnistung vorbereitet und erhalten. Bleibt Befruchtung aus, bildet sich der Gelbkörper zurück → Progesteron fällt stark ab → Schleimhaut wird abgestossen (**Menstruation**, neuer Zyklus beginnt). *(Die "Antibabypille" enthält Östrogen/Progesteron-Derivate → permanente negative Rückkopplung auf die Hypophyse → kein FSH/LH-Peak → kein Eisprung!)*

> [!warning] Häufige Prüfungsfehler
> 1. **Ruhepotential-Verantwortlicher:** Viele glauben, die $\text{Na}^+/\text{K}^+$-Pumpe *erzeuge* allein die $-70\,\text{mV}$. Präziser: Die Spannung entsteht primär durch die **selektive $\text{K}^+$-Diffusion** (offene $\text{K}^+$-Leckkanäle); die Pumpe hält die Ionengradienten lediglich dauerhaft aufrecht!
> 2. **Insulin vs. Glucagon nicht verwechseln:** Merkhilfe: **In**sulin bringt Glucose **in** die Zellen hinein (Blutzucker ↓). **Gluca-gon** = wenn Glucose "gone" (weg) ist (Blutzucker ↑)!
> 3. **Reizstärke im Neuron:** Ein stärkerer Reiz macht Aktionspotentiale **nicht höher**, sondern **häufiger** (höhere Frequenz)!

---

## 💡 Musterbeispiele

> [!example] Musterbeispiel 1: Wirkung von Tetrodotoxin (Kugelfischgift) auf Nervenzellen
> **Aufgabe:** Das hochgiftige *Tetrodotoxin (TTX)* des Kugelfisches blockiert selektiv die **spannungsgesteuerten $\text{Na}^+$-Kanäle** von Neuronen.
> a) Welche Auswirkungen hat TTX auf das Ruhepotential und auf das Aktionspotential?
> b) Warum führt eine TTX-Vergiftung rasch zum Tod?
>
> **Lösung:**
> a) - **Ruhepotential:** Bleibt zunächst **unverändert** bei ca. $-70\,\text{mV}$, da die spannungsgesteuerten $\text{Na}^+$-Kanäle im Ruhezustand ohnehin geschlossen sind (Ruhepotential beruht auf $\text{K}^+$-Leckkanälen und $\text{Na}^+/\text{K}^+$-Pumpe).
>    - **Aktionspotential:** Kann **nicht mehr ausgelöst** werden! Selbst bei starker Depolarisation über den Schwellenwert bleibt der schnelle $\text{Na}^+$-Einstrom (Depolarisationsphase) komplett aus.
> b) Da keine Aktionspotentiale mehr über die motorischen Nerven zu den Muskeln weitergeleitet werden können, kommt es zu einer vollständigen **schlaffen Lähmung** – insbesondere der **Atemmuskulatur (Zwerchfell)** → Tod durch Ersticken (bei vollem Bewusstsein!).

> [!example] Musterbeispiel 2: Analyse einer Hormonstörung (Schilddrüse)
> **Aufgabe:** Die Hypophyse regt mit dem Hormon **TSH** die Schilddrüse zur Produktion von **Thyroxin** an; Thyroxin hemmt per negativer Rückkopplung die TSH-Ausschüttung. Bei einem Patienten misst man im Blut **extrem hohe TSH-Werte**, aber **sehr niedrige Thyroxin-Werte**. Wo liegt der Defekt – in der Hypophyse oder in der Schilddrüse? Begründe!
>
> **Lösung:**
> 1. **Analyse:** Die Hypophyse arbeitet einwandfrei – sie erkennt den niedrigen Thyroxinspiegel (fehlende negative Rückkopplung!) und schüttet deshalb massiv **TSH** aus, um die Schilddrüse anzutreiben.
> 2. **Schlussfolgerung:** Der Defekt liegt in der **Schilddrüse selbst** (primäre Schilddrüsenunterfunktion, z. B. durch Jodmangel oder Entzündung): Sie kann trotz maximalem TSH-Befehl kein Thyroxin mehr herstellen. *(Wäre die Hypophyse defekt, wären sowohl TSH als auch Thyroxin niedrig!)*

---

## ✍️ Übungsaufgaben

> [!question] Aufgabe 1: Verrechnung am Axonhügel
> An einem Neuron liegen drei Synapsen: Synapse A und B sind erregend (erzeugen je ein EPSP von $+12\,\text{mV}$), Synapse C ist hemmend (erzeugt ein IPSP von $-8\,\text{mV}$). Das Ruhepotential beträgt $-70\,\text{mV}$, der Schwellenwert liegt bei $-50\,\text{mV}$.
> Prüfe durch Rechnung, ob ein Aktionspotential ausgelöst wird, wenn:
> a) Synapse A allein einmal feuert.
> b) Synapse A und B gleichzeitig feuern (räumliche Summation).
> c) Synapse A, B und C gleichzeitig feuern.
>
> > [!success]- Lösung anzeigen
> > a) $-70 + 12 = -58\,\text{mV} < -50\,\text{mV}$ → **kein AP**.
> > b) $-70 + 12 + 12 = -46\,\text{mV} \ge -50\,\text{mV}$ → **AP wird ausgelöst!**
> > c) $-70 + 12 + 12 - 8 = -54\,\text{mV} < -50\,\text{mV}$ → **kein AP** (Synapse C hemmt die Auslösung!).

> [!question] Aufgabe 2: Vergleich Nerven- vs. Hormonsystem
> Nenne vier zentrale Unterschiede zwischen der Informationsübertragung durch das Nervensystem und das Hormonsystem (z. B. Übertragungsweg, Geschwindigkeit, Wirkungsdauer, Zielgenauigkeit).
>
> > [!success]- Lösung anzeigen
> > 1. **Weg:** Nervenbahnen (Axone) vs. Blutbahn.
> > 2. **Signalart:** Elektrisch (AP) + lokal chemisch (Synapse) vs. rein chemisch (Hormone).
> > 3. **Geschwindigkeit:** Millisekunden (sehr schnell) vs. Sekunden bis Stunden (langsam).
> > 4. **Wirkungsdauer & Ziel:** Kurzfristig und exakt auf einzelne Zielzellen gerichtet vs. langfristig und auf alle Organe/Zellen mit passenden Rezeptoren wirkend.

> [!question] Aufgabe 3: Peptid- vs. Steroidhormon
> Ein neu entdecktes Hormon X besteht aus einer Kette von 30 Aminosäuren.
> a) Wo befinden sich die Rezeptoren für Hormon X in der Zielzelle?
> b) Warum wirkt Hormon X meist innerhalb von Sekunden bis Minuten, während Steroidhormone oft erst nach Stunden wirken?
>
> > [!success]- Lösung anzeigen
> > a) Da Hormon X ein **Peptidhormon** (hydrophil, gross) ist, kann es die Lipiddoppelschicht nicht durchdringen → seine Rezeptoren sitzen aussen in der **Plasmamembran**.
> > b) Peptidhormone aktivieren über einen **Second Messenger** (z. B. cAMP) bereits *vorhandene* Enzyme in der Zelle (sehr schnell). Steroidhormone müssen erst in den Zellkern gelangen, Gene ablesen (Transkription) und neue Proteine herstellen lassen (Translation) → dauert Stunden.

> [!question] Aufgabe 4: Sehfehler (Kurz- vs. Weitsichtigkeit)
> Erkläre anatomisch die Ursache von **Kurzsichtigkeit (Myopie)** und gib an, mit welcher Art von Brillenglas (Sammel- oder Zerstreuungslinse) sie korrigiert wird.
>
> > [!success]- Lösung anzeigen
> > Bei **Kurzsichtigkeit** ist der Augapfel im Verhältnis zur Brechkraft der Linse **zu lang** → parallel einfallende Lichtstrahlen aus der Ferne werden **vor** der Netzhaut gebündelt (unscharfes Bild). Korrektur erfolgt mit einer **Zerstreuungslinse (Konkavlinse)**, welche die Lichtstrahlen leicht aufweitet, sodass der Brennpunkt exakt nach hinten auf die Netzhaut verschoben wird.

---

## 🧠 Active Recall (Selbsttest)

#flashcards

**Welche Ionenkanäle öffnen sich bei der Depolarisation und welche bei der Repolarisation eines Aktionspotentials?** :: Depolarisation: spannungsgesteuerte **$\text{Na}^+$-Kanäle** ($\text{Na}^+$-Einstrom). Repolarisation: spannungsgesteuerte **$\text{K}^+$-Kanäle** ($\text{K}^+$-Ausstrom), während $\text{Na}^+$-Kanäle inaktivieren.
**Welche zwei Funktionen hat die Refraktärzeit?** :: Verhindert das Zurücklaufen des APs (gerichtete Leitung) und begrenzt die maximale Impulsfrequenz.
**Warum ist die saltatorische Erregungsleitung so viel schneller als die kontinuierliche?** :: Die Myelinscheide isoliert das Axon; das AP muss nur an den weit auseinanderliegenden Ranvierschen Schnürringen neu aufgebaut werden ("springt").
**Welche Rolle spielen $\text{Ca}^{2+}$-Ionen an der chemischen Synapse?** :: Der $\text{Ca}^{2+}$-Einstrom ins Endknöpfchen löst die **Exozytose** der Neurotransmitter-Vesikel in den synaptischen Spalt aus.
**Nenne 3 typische Wirkungen des Sympathikus.** :: Herzfrequenz steigt, Bronchien erweitern sich, Pupillen erweitern sich, Blutzucker steigt, Verdauung wird gehemmt.
**Worin unterscheiden sich Stäbchen und Zapfen in der Netzhaut?** :: **Stäbchen:** sehr lichtempfindlich, Hell-Dunkel-Sehen. **Zapfen:** brauchen viel Licht, Farbsehen und hohe Sehschärfe.
**Wie regulieren Insulin und Glucagon den Blutzuckerspiegel?** :: **Insulin** senkt ihn (Glucose-Aufnahme in Zellen & Glykogenaufbau in der Leber); **Glucagon** erhöht ihn (Glykogenabbau in der Leber).
**Welches Hormon löst direkt den Eisprung (Ovulation) aus?** :: Der steile Anstieg (Peak) von **LH** (Luteinisierendes Hormon) aus der Hypophyse.

---

## 🔗 Vernetzungen

- **Biologie:** [[01_Zellbiologie_und_Biomembranen]] ($\text{Na}^+/\text{K}^+$-Pumpe, Ionenkanäle, Exozytose), [[03_Molekulargenetik_und_Proteinbiosynthese]] (Genregulation durch Steroidhormone), [[05_Humanbiologie_Kreislauf_Atmung_Verdauung]] (Herzsteuerung, Bauchspeicheldrüse, ADH in der Niere), [[07_Immunsystem_und_Gesundheit]] (Typ-1-Diabetes als Autoimmunerkrankung)
- **Physik:** [[07_Geometrische_und_Wellenoptik]] (Linsengesetz, Brechkraft, Korrektur von Sehfehlern)
- **Chemie:** [[02_Chemische_Bindungen_und_Molekuelgeometrie]] (Hydrophilie/Lipophilie bei Peptid- vs. Steroidhormonen)
