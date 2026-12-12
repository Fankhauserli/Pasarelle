---
title: "05 Magnetismus und Elektromagnetische Induktion"
subject: "Physik"
chapter: 5
tags:
  - passerelle2027
  - physik
  - magnetismus
  - lorentzkraft
  - induktion
  - wechselstrom
  - transformator
bm_gap: "hoch"
status: "offen"
estimated_hours: 6
---

# 05 Magnetismus und Elektromagnetische Induktion

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP10_Physik_Mechanik_Thermo_und_Elektrizitaet|EP10: Mechanik, Thermodynamik & Induktion]]
> ![[EP10_Physik_Mechanik_Thermo_und_Elektrizitaet.mp3]]

> [!abstract] 🖼️ Visuelle Übersicht: Induktion, Sammellinse & Doppelspalt
> ![[Grafik_Physik_Induktion_Optik_Kern.jpg]]

> **Navigation:** [[04_Elektrostatik_und_Elektrischer_Strom|⬅️ Kapitel 04]] | [[00_MOC_Physik|📚 MOC Physik]] | [[06_Schwingungen_Wellen_und_Akustik|Nächstes Kapitel ➡️]] | [[00_HOME_Passerelle_2027|🏠 Home]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Was du bereits beherrschst:** Grundbegriffe von Permanentmagneten, Magnetfeld einer Spule und qualitative Transformator-Formeln hast du eventuell gestreift.
> **Was neu oder tiefer ist (wichtige TALS-Lücke!):** Die **Lorentzkraft** in 3D (Drei-Finger-Regel / Kreuzprodukt), Kreisbahnen geladener Teilchen im Magnetfeld (**Wien-Filter, Massenspektrometer, Hall-Effekt**), der **magnetische Fluss $\Phi$**, das **Faradaysche Induktionsgesetz** als zeitliche Ableitung, die **Lenzsche Regel**, **Selbstinduktion** sowie **Wechselstrom-Effektivwerte** und Hochspannungs-Energieübertragung.

---

## Lernziele (SMK-Richtlinien)

- [ ] Magnetische Feldlinien von Permanentmagneten, geraden Leitern und Spulen skizzieren und die magnetische Flussdichte $B$ von geradem Leiter und langer Spule berechnen.
- [ ] Die Lorentzkraft auf stromdurchflossene Leiter und frei bewegte Ladungen dem Betrag und der Richtung nach (Rechte-/Linke-Hand-Regel) bestimmen.
- [ ] Die Funktionsweise von Wien-Filter, Massenspektrometer und Hall-Effekt erklären und quantitativ berechnen.
- [ ] Den magnetischen Fluss $\Phi$ definieren und das Faradaysche Induktionsgesetz sowie die Lenzsche Regel auf bewegte Leiter, drehende Leiterschleifen (Generator) und veränderliche Magnetfelder anwenden.
- [ ] Selbstinduktion und die Energie des Magnetfelds einer Spule berechnen.
- [ ] Wechselspannung mit Scheitel- und Effektivwerten beschreiben sowie den idealen und realen Transformator inkl. Leitungsverlusten in Stromnetzen berechnen.

---

## 1. Magnetisches Feld und magnetische Flussdichte $\vec{B}$

Jeder Magnet besitzt zwei untrennbare Pole (Nord- und Südpol; es gibt keine magnetischen Monopole). Magnetische Feldlinien sind stets **geschlossene Linien**; ausserhalb eines Magneten verlaufen sie vom **Nordpol zum Südpol**.

Die Stärke eines Magnetfelds wird durch die **magnetische Flussdichte** $\vec{B}$ [Tesla, $1\text{ T} = 1\text{ N/(A}\cdot\text{m)} = 1\text{ V}\cdot\text{s/m}^2$] beschrieben. Magnetfelder entstehen immer durch **bewegte elektrische Ladungen (Ströme)**:

| Stromanordnung | Magnetfeld $\vec{B}$ | Richtungsregel |
| :--- | :--- | :--- |
| **Langer gerader Leiter** (Abstand $r$, Strom $I$) | $B = \mu_0 \cdot \frac{I}{2\pi r}$ | **Rechte-Faust-Regel:** Daumen = technischer Strom $I$ ($+ \to -$), gekrümmte Finger = Feldlinienrichtung. |
| **Lange Zylinderspule** ($N$ Windungen, Länge $l$, Kern $\mu_r$) | $B = \mu_0 \cdot \mu_r \cdot \frac{N \cdot I}{l}$ | Finger = technischer Strom in den Windungen, Daumen = Nordpol (Feldrichtung im Inneren). |

Dabei ist $\mu_0 = 4\pi \cdot 10^{-7}\text{ T}\cdot\text{m/A}$ die magnetische Feldkonstante und $\mu_r$ die relative Permeabilität (Vakuum/Luft $\approx 1$; ferromagnetisches Eisen $\mu_r \sim 10^2$ bis $10^4$).

---

## 2. Lorentzkraft und Anwendungen

Auf bewegte Ladungen (und damit auch auf stromdurchflossene Leiter) in einem Magnetfeld wirkt die **Lorentzkraft** $\vec{F}_L$. Sie steht immer **senkrecht** auf der Bewegungsrichtung $\vec{v}$ *und* senkrecht auf dem Magnetfeld $\vec{B}$ (vgl. Kreuzprodukt in [[05_Vektorgeometrie_im_Raum]]).

> [!info] Lorentzkraft (Betrag und Vektorform)
> - **Auf eine bewegte Ladung $q$:**
>   $$\vec{F}_L = q \cdot (\vec{v} \times \vec{B}) \implies F_L = |q| \cdot v \cdot B \cdot \sin\alpha$$
> - **Auf einen stromdurchflossenen Leiter** (Länge $l$, Strom $I$):
>   $$F_L = I \cdot l \cdot B \cdot \sin\alpha$$
> **Drei-Finger-Regel (U-V-W-Regel):**
> - **Linke Hand** für **Elektronen** ($q < 0$, Bewegungsrichtung $\vec{v}$) bzw. **Rechte Hand** für **positive Ladungen / technischen Strom $I$**:
> - **Daumen** = Ursache ($\vec{v}$ bzw. $I$), **Zeigefinger** = Vermittlung ($\vec{B}$, Nord $\to$ Süd), **Mittelfinger** = Wirkung ($\vec{F}_L$).

*Konsequenz:* Da $\vec{F}_L \perp \vec{v}$ gilt, verrichtet die Lorentzkraft **keine mechanische Arbeit** ($W = 0$)! Sie ändert niemals den *Betrag* der Geschwindigkeit, sondern lenkt das Teilchen nur ab.

### Wichtige Anwendungen der Lorentzkraft

1. **Kreisbahn im homogenen B-Feld ($\vec{v} \perp \vec{B}$):**
   Die Lorentzkraft wirkt als Zentripetalkraft:
   $$F_L = F_z \implies q v B = \frac{m v^2}{r} \implies r = \frac{m \cdot v}{q \cdot B}$$
   *(Umlaufzeit $T = \frac{2\pi r}{v} = \frac{2\pi m}{q B}$ ist unabhängig von der Geschwindigkeit – Prinzip des Zyklotrons!)*

2. **Wien-Filter (Geschwindigkeitsfilter):**
   Gekreuzte E- und B-Felder ($\vec{E} \perp \vec{B} \perp \vec{v}$). Nur Teilchen, bei denen sich elektrische Kraft und Lorentzkraft exakt aufheben, fliegen geradeaus:
   $$F_{\text{el}} = F_L \implies q E = q v B \implies v = \frac{E}{B}$$
   *(Unabhängig von Masse und Ladung!)*

3. **Massenspektrometer:**
   Kombination aus Beschleunigung (oder Wien-Filter) und anschliessender Ablenkung im reinen Magnetfeld. Aus dem gemessenen Bahnradius $r = \frac{m v}{q B}$ lässt sich das Masse-Ladungs-Verhältnis $m/q$ (und damit Isotope!) hochpräzise bestimmen.

4. **Hall-Effekt:**
   In einem stromdurchflossenen Leiterplättchen (Dicke $d$, Breite $b$) im senkrechten B-Feld drängt die Lorentzkraft die Ladungsträger an einen Rand. Dadurch entsteht quer zum Strom die **Hall-Spannung** $U_H$:
   $$F_{\text{el}} = F_L \implies q \frac{U_H}{b} = q v_D B \implies U_H = v_D \cdot B \cdot b = R_H \cdot \frac{I \cdot B}{d}$$
   Anwendung: Messung von Magnetfeldern (Hall-Sonde) und Bestimmung des Vorzeichens der Ladungsträger in Halbleitern.

---

## 3. Elektromagnetische Induktion

Während Ströme Magnetfelder erzeugen, entdeckte Michael Faraday 1831 die Umkehrung: **Sich ändernde Magnetfelder erzeugen elektrische Spannungen (Induktion).**

### Magnetischer Fluss $\Phi$
Der magnetische Fluss $\Phi$ [Weber, $1\text{ Wb} = 1\text{ T}\cdot\text{m}^2 = 1\text{ V}\cdot\text{s}$] ist ein Mass für die «Anzahl der Feldlinien», die eine Fläche $A$ senkrecht durchsetzen:
$$\Phi = \vec{B} \cdot \vec{A} = B \cdot A \cdot \cos\varphi$$
wobei $\varphi$ der Winkel zwischen $\vec{B}$ und der Flächennormalen $\vec{n}$ ist ($\varphi = 0^\circ$ bei senkrechtem Durchtritt).

> [!info] Faradaysches Induktionsgesetz & Lenzsche Regel
> Ändert sich der magnetische Fluss $\Phi(t)$ durch eine Spule mit $N$ Windungen, so wird eine Spannung $U_{\text{ind}}$ induziert:
> $$U_{\text{ind}} = -N \cdot \frac{\mathrm{d}\Phi}{\mathrm{d}t} = -N \cdot \dot{\Phi}(t) \qquad \left(\text{für gleichmässige Änderung: } U_{\text{ind}} = -N \frac{\Delta\Phi}{\Delta t}\right)$$
> Das **Minuszeichen** drückt die **Lenzsche Regel** (Energieerhaltung!) aus: *Der Induktionsstrom ist stets so gerichtet, dass sein eigenes Magnetfeld der Ursache seiner Entstehung entgegenwirkt.* (Würde es die Ursache verstärken, entstünde Energie aus dem Nichts!)

```mermaid
flowchart TD
    PHI["Magnetischer Fluss Φ = B · A · cos(φ)"] -->|"Änderung dΦ/dt ≠ 0"| IND["Induktionsspannung U_ind = -N · dΦ/dt"]
    IND --> M1["1. Flussdichte B(t) ändert sich (Transformator, Selbstinduktion)"]
    IND --> M2["2. Fläche A(t) ändert sich (Leiter im B-Feld: U = B · l · v)"]
    IND --> M3["3. Winkel φ(t) = ωt ändert sich (Generator: U(t) = N·B·A·ω·sin(ωt))"]
```

### Spezialfälle der Induktion
1. **Bewegter Leiter im homogenen B-Feld** (Länge $l$, Geschwindigkeit $v \perp B$):
   $$U_{\text{ind}} = B \cdot l \cdot v$$
2. **Selbstinduktion einer Spule:** Ändert sich der Strom $I(t)$ durch eine Spule, ändert sich ihr eigenes Magnetfeld und induziert eine Gegenspannung:
   $$U_{\text{ind}} = -L \cdot \frac{\mathrm{d}I}{\mathrm{d}t}$$
   mit der **Induktivität** $L$ [Henry, $1\text{ H} = 1\text{ V}\cdot\text{s/A}$]; für eine lange Spule gilt $L = \mu_0 \mu_r \frac{N^2 A}{l}$.
   Gespeicherte magnetische Feldenergie: $E_{\text{mag}} = \frac{1}{2} L I^2$ (analog zu $\frac{1}{2} C U^2$ beim Kondensator!).
3. **Wechselstromgenerator:** Eine Spule ($N$ Windungen, Fläche $A$) rotiert mit Winkelgeschwindigkeit $\omega = 2\pi f$ im homogenen Feld $B$:
   $$\Phi(t) = B A \cos(\omega t) \implies U_{\text{ind}}(t) = -N \dot{\Phi}(t) = \hat{U} \cdot \sin(\omega t) \quad \text{mit Scheitelwert } \hat{U} = N B A \omega$$

---

## 4. Wechselstrom und Transformator

### Effektivwerte von sinusförmigem Wechselstrom
In der Schweiz beträgt die Netzfrequenz $f = 50\text{ Hz}$ und die **Effektivspannung** $U_{\text{eff}} = 230\text{ V}$. Der Effektivwert entspricht jener Gleichspannung, die an einem ohmschen Widerstand dieselbe mittlere Leistung erzeugt:
$$U_{\text{eff}} = \frac{\hat{U}}{\sqrt{2}} \qquad \text{und} \qquad I_{\text{eff}} = \frac{\hat{I}}{\sqrt{2}} \qquad \implies \text{Netz-Scheitelwert: } \hat{U} = 230\text{ V} \cdot \sqrt{2} \approx 325\text{ V}$$
Mittlere Leistung an einem rein ohmschen Verbraucher: $\bar{P} = U_{\text{eff}} \cdot I_{\text{eff}}$.

### Transformator und Energieübertragung
Ein Transformator besteht aus zwei Spulen (Primärspule $N_1$, Sekundärspule $N_2$) auf einem gemeinsamen geschlossenen Eisenkern. Er funktioniert **nur mit Wechselspannung** (da bei Gleichspannung $\dot{\Phi} = 0$!).

> [!info] Idealer Transformator (ohne Verluste, $P_1 = P_2$)
> $$\frac{U_2}{U_1} = \frac{N_2}{N_1} \qquad \text{und} \qquad \frac{I_1}{I_2} = \frac{N_2}{N_1}$$
> Wird die Spannung hochtransformiert ($U_2 > U_1$), sinkt die Stromstärke im gleichen Verhältnis ($I_2 < I_1$).

**Warum nutzt das Stromnetz Hochspannung ($220\text{ kV} / 380\text{ kV}$)?**
Eine Überlandleitung hat einen ohmschen Widerstand $R_L$. Die thermische Verlustleistung beträgt:
$$P_{\text{Verlust}} = I^2 \cdot R_L = \left(\frac{P_{\text{ges}}}{U}\right)^2 \cdot R_L$$
Verzehnfacht man die Übertragungsspannung $U$, sinkt der Strom $I$ auf $1/10$ und die **Leitungsverluste sinken auf $1/100$**!

> [!warning] Häufige Prüfungsfehler bei Magnetismus & Induktion
> 1. **Gleichstrom am Transformator:** Ein Trafo transformiert *keine* Gleichspannung! Nur im Ein- und Ausschaltmoment gibt es einen kurzen Spannungsimpuls.
> 2. **Rechte vs. Linke Hand bei Lorentzkraft:** Elektronen haben *negative* Ladung! Entweder nutzt du für Elektronen konsequent die **linke Hand** (Daumen = Elektronenbewegung $\vec{v}$), oder du nimmst immer die rechte Hand und drehst die Kraftrichtung bei $q < 0$ am Schluss um. Entscheide dich für *eine* Methode!
> 3. **Konstantes starkes Magnetfeld induziert nichts:** Induktion entsteht nur durch **Änderung** des Flusses ($\dot{\Phi} \ne 0$). Eine ruhende Spule in einem noch so starken konstanten $B$-Feld hat $U_{\text{ind}} = 0$.

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Massenspektrometer zur Isotopentrennung
> Einfach positiv geladene Neon-Ionen $^{20}\text{Ne}^+$ ($m_1 = 20\text{ u}$) und $^{22}\text{Ne}^+$ ($m_2 = 22\text{ u}$, mit $1\text{ u} = 1.6605 \cdot 10^{-27}\text{ kg}$) werden durch $U_B = 2000\text{ V}$ beschleunigt und treten senkrecht in ein homogenes Magnetfeld $B = 0.25\text{ T}$ ein. Wie weit liegen die Auftreffpunkte der beiden Isotope nach einem Halbkreis auseinander?
>
> **Lösung:**
> Beschleunigung: $v = \sqrt{\frac{2 e U_B}{m}}$.
> Einsetzen in den Kreisbahnradius $r = \frac{m v}{e B}$:
> $$r = \frac{m}{e B} \sqrt{\frac{2 e U_B}{m}} = \frac{1}{B} \sqrt{\frac{2 m U_B}{e}}$$
> Für $^{20}\text{Ne}^+$ ($m_1 = 20 \cdot 1.6605 \cdot 10^{-27} = 3.321 \cdot 10^{-26}\text{ kg}$):
> $$r_1 = \frac{1}{0.25} \sqrt{\frac{2 \cdot 3.321 \cdot 10^{-26} \cdot 2000}{1.602 \cdot 10^{-19}}} = 4 \cdot \sqrt{8.292 \cdot 10^{-4}} \approx 0.1152\text{ m}$$
> Für $^{22}\text{Ne}^+$ gilt $r_2 = r_1 \sqrt{\frac{22}{20}} = 0.1152 \cdot 1.0488 \approx 0.1208\text{ m}$.
> Nach einem Halbkreis beträgt der Durchmesser $2r$, also ist der Abstand der Auftreffpunkte:
> $$\Delta d = 2(r_2 - r_1) = 2(0.1208 - 0.1152) = 0.0112\text{ m} = \underline{\underline{1.12\text{ cm}}}$$

> [!example] Musterbeispiel 2: Hochspannungs-Übertragung
> Ein Kraftwerk liefert $P = 50\text{ MW}$ über eine Leitung mit $R_L = 8.0\ \Omega$. Vergleiche die Verlustleistung bei Übertragung mit $U_1 = 20\text{ kV}$ gegenüber $U_2 = 200\text{ kV}$.
>
> **Lösung:**
> - Bei $U_1 = 20\text{ kV}$: $I_1 = \frac{50 \cdot 10^6}{20 \cdot 10^3} = 2500\text{ A} \implies P_{V1} = I_1^2 R_L = (2500)^2 \cdot 8.0 = \underline{\underline{50\text{ MW}}}$ ($100\%$ Verlust – unmöglich!).
> - Bei $U_2 = 200\text{ kV}$: $I_2 = \frac{50 \cdot 10^6}{200 \cdot 10^3} = 250\text{ A} \implies P_{V2} = (250)^2 \cdot 8.0 = \underline{\underline{0.50\text{ MW}}}$ (nur $1\%$ Verlust!).

---

## Übungsaufgaben

> [!question] Aufgabe 1: Magnetfeld einer Zylinderspule
> Eine Luftspule ($\mu_r = 1$) der Länge $l = 40\text{ cm}$ hat $N = 800$ Windungen und wird von $I = 2.5\text{ A}$ durchflossen. Berechne die magnetische Flussdichte $B$ im Inneren der Spule.

> [!success]- Lösung anzeigen
> $$B = \mu_0 \frac{N \cdot I}{l} = 4\pi \cdot 10^{-7} \cdot \frac{800 \cdot 2.5}{0.40} = 4\pi \cdot 10^{-7} \cdot 5000 \approx \underline{\underline{6.28 \cdot 10^{-3}\text{ T} = 6.28\text{ mT}}}$$

> [!question] Aufgabe 2: Flugzeugflügel im Erdmagnetfeld
> Ein Passagierflugzeug mit der Spannweite $l = 60\text{ m}$ fliegt horizontal mit $v = 900\text{ km/h}$ durch das Erdmagnetfeld, dessen Vertikalkomponente $B_\perp = 4.5 \cdot 10^{-5}\text{ T}$ beträgt. Welche Induktionsspannung entsteht zwischen den beiden Flügelspitzen?

> [!success]- Lösung anzeigen
> $v = \frac{900}{3.6} = 250\text{ m/s}$.
> $$U_{\text{ind}} = B_\perp \cdot l \cdot v = 4.5 \cdot 10^{-5} \cdot 60 \cdot 250 = \underline{\underline{0.675\text{ V}}}$$

> [!question] Aufgabe 3: Fahrraddynamo (Wechselstromgenerator)
> Eine Generatorspule ($N = 400$ Windungen, Querschnittsfläche $A = 12\text{ cm}^2$) dreht sich im Magnetfeld $B = 0.15\text{ T}$ mit $f = 25\text{ Hz}$. Berechne den Scheitelwert $\hat{U}$ und den Effektivwert $U_{\text{eff}}$ der induzierten Wechselspannung.

> [!success]- Lösung anzeigen
> $A = 12 \cdot 10^{-4}\text{ m}^2$, $\omega = 2\pi f = 2\pi(25) = 157.1\text{ rad/s}$.
> $$\hat{U} = N \cdot B \cdot A \cdot \omega = 400 \cdot 0.15 \cdot 12 \cdot 10^{-4} \cdot 157.1 \approx \underline{\underline{11.3\text{ V}}}$$
> $$U_{\text{eff}} = \frac{\hat{U}}{\sqrt{2}} = \frac{11.31}{\sqrt{2}} \approx \underline{\underline{8.00\text{ V}}}$$

> [!question] Aufgabe 4: Reale Transformation & Wirkungsgrad
> Ein Transformator ($N_1 = 1000$, $N_2 = 50$, Wirkungsgrad $\eta = 92\%$) wird primärseitig an $U_1 = 230\text{ V}$ angeschlossen. Sekundärseitig betreibt er eine Halogenlampe mit $I_2 = 4.0\text{ A}$.
> a) Berechne die Sekundärspannung $U_2$ (unter Annahme idealen Spannungsverhältnisses).
> b) Berechne die sekundäre Nutzleistung $P_2$ und den primärseitigen Strom $I_1$.

> [!success]- Lösung anzeigen
> **a)** $U_2 = U_1 \cdot \frac{N_2}{N_1} = 230 \cdot \frac{50}{1000} = \underline{\underline{11.5\text{ V}}}$.
> **b)** $P_2 = U_2 \cdot I_2 = 11.5 \cdot 4.0 = \underline{\underline{46.0\text{ W}}}$.
> Primärleistung: $P_1 = \frac{P_2}{\eta} = \frac{46.0}{0.92} = 50.0\text{ W}$.
> Primärstrom: $I_1 = \frac{P_1}{U_1} = \frac{50.0}{230} \approx \underline{\underline{0.217\text{ A}}}$.

---

## Active Recall (Selbsttest)

#flashcards

**Warum ändert die Lorentzkraft niemals die kinetische Energie eines geladenen Teilchens im reinen Magnetfeld?** :: Weil $\vec{F}_L$ stets senkrecht auf der Geschwindigkeit $\vec{v}$ steht und somit keine mechanische Arbeit verrichtet ($W = \vec{F}_L \cdot \vec{s} = 0$).
**Welche Bedingung muss im Wien-Filter erfüllt sein, damit ein geladenes Teilchen unabgelenkt passiert?** :: $F_{\text{el}} = F_L \implies qE = qvB \implies v = E/B$ (unabhängig von $q$ und $m$).
**Was besagt die Lenzsche Regel und auf welchem fundamentalen Prinzip beruht sie?** :: Ein Induktionsstrom ist stets so gerichtet, dass sein Magnetfeld der Ursache seiner Entstehung entgegenwirkt. Sie ist eine direkte Folge des **Energieerhaltungssatzes**.
**Auf welche drei Arten kann man den magnetischen Fluss $\Phi = B \cdot A \cdot \cos\varphi$ ändern, um eine Spannung zu induzieren?** :: Änderung der Flussdichte $B(t)$, Änderung der durchsetzten Fläche $A(t)$ oder Änderung des Winkels $\varphi(t)$ (Rotation).
**Wie hängen Scheitelspannung $\hat{U}$ und Effektivspannung $U_{\text{eff}}$ bei sinusförmigem Wechselstrom zusammen?** :: $U_{\text{eff}} = \hat{U} / \sqrt{2}$ (bei $230\text{ V}$ Netzspannung beträgt $\hat{U} \approx 325\text{ V}$).
**Warum wird elektrische Energie über weite Strecken mit sehr hoher Spannung transportiert?** :: Bei gegebener Leistung $P = UI$ sinkt der Strom $I$ proportional zu $1/U$, wodurch die ohmschen Leitungsverluste $P_V = I^2 R_L$ quadratisch ($1/U^2$) abnehmen.

---

## Vernetzungen

- **Physik intern:** [[01_Kinematik_und_Dynamik_Mechanik]] (Zentripetalkraft bei Kreisbahnen im B-Feld), [[04_Elektrostatik_und_Elektrischer_Strom]] (E-Feld im Wien-Filter, ohmsche Verluste), [[07_Geometrische_und_Wellenoptik]] (elektromagnetische Wellen als Kopplung von E- und B-Feld).
- **Mathematik:** [[05_Vektorgeometrie_im_Raum]] (Kreuzprodukt $\vec{v} \times \vec{B}$), [[03_Differentialrechnung_und_Kurvendiskussion]] (Ableitung $\dot{\Phi}(t)$ beim Generator).
- **Geografie:** [[06_Wirtschaftsgeografie_Globalisierung_und_Ressourcen]] (Stromnetze, Energieversorgung).
- **Überblick:** [[00_MOC_Physik]] | [[04_Vernetzung_Interdisziplinaer]]
