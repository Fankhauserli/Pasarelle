---
title: "02 Arbeit, Energie, Impuls, Drehbewegung und Hydrostatik"
subject: "Physik"
chapter: 2
tags:
  - passerelle2027
  - physik
  - mechanik
  - energie
  - impuls
  - rotation
  - hydrostatik
bm_gap: "mittel"
status: "offen"
estimated_hours: 6
---

# 02 Arbeit, Energie, Impuls, Drehbewegung und Hydrostatik

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP10_Physik_Mechanik_Thermo_und_Elektrizitaet|EP10: Mechanik, Thermodynamik & Induktion]]
> ![[EP10_Physik_Mechanik_Thermo_und_Elektrizitaet.mp3]]

> [!abstract] 🖼️ Energieerhaltung (E_pot + E_kin = konstant) & Wurfbewegung
> ![[Grafik_Physik_Wurf_Energie.png]]

> **Navigation:** [[01_Kinematik_und_Dynamik_Mechanik|⬅️ Kapitel 01]] | [[00_MOC_Physik|📚 MOC Physik]] | [[03_Thermodynamik_und_Waermelehre|Nächstes Kapitel ➡️]] | [[00_HOME_Passerelle_2027|🏠 Home]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Was du bereits beherrschst:** Mechanische Arbeit, Leistung, Wirkungsgrad, Energieerhaltung (kinetisch/potentiell), Drehmoment, Hebelgesetz und hydrostatischer Druck sind klassische Stärken der TALS.
> **Was neu oder tiefer ist:** Die saubere Anwendung von **Impuls- und Energieerhaltung bei elastischen vs. inelastischen Stössen** (inkl. ballistischem Pendel), die **Rotationsdynamik** (Trägheitsmoment $J$, Rotationsenergie $E_{\text{rot}}$, rollender Körper auf der schiefen Ebene) sowie das **Archimedische Prinzip** bei schwimmenden/schwebenden Körpern und Kraftwirkungen auf Staumauern.

---

## Lernziele (SMK-Richtlinien)

- [ ] Mechanische Arbeit als Skalarprodukt $W = \vec{F}\cdot\vec{s}$ sowie als Fläche unter dem $F(s)$-Diagramm berechnen; Leistung $P$ und Wirkungsgrad $\eta$ sicher anwenden.
- [ ] Den Energieerhaltungssatz mit potentieller, kinetischer, Spann- und Reibungsenergie auf komplexe Bewegungsabläufe anwenden.
- [ ] Impuls $\vec{p}$ und Kraftstoss $\vec{F}\Delta t = \Delta\vec{p}$ definieren sowie elastische und vollständig inelastische Stösse berechnen.
- [ ] Drehmoment $M$, Schwerpunkt und die beiden statischen Gleichgewichtsbedingungen ($\sum \vec{F} = 0$, $\sum M = 0$) auf Hebel, Leitern und Balken anwenden.
- [ ] Trägheitsmoment $J$, Rotationsenergie $E_{\text{rot}}$ und das Grundgesetz der Rotation ($M = J\alpha$) auf rollende Körper und Schwungräder anwenden.
- [ ] Druck, Schweredruck in Flüssigkeiten, hydraulische Presse und Auftriebskraft (Archimedes) berechnen.

---

## 1. Arbeit, Energie, Leistung und Wirkungsgrad

### Mechanische Arbeit
Wirkt eine konstante Kraft $\vec{F}$ längs einer geradlinigen Verschiebung $\vec{s}$ unter dem Winkel $\alpha$, so leistet sie die **Arbeit** $W$ (Skalar, Einheit Joule: $1\text{ J} = 1\text{ N}\cdot\text{m}$):

> [!info] Definition der mechanischen Arbeit
> $$W = \vec{F} \cdot \vec{s} = F \cdot s \cdot \cos\alpha$$
> Für eine ortsabhängige Kraft $F(s)$ (z. B. Dehnung einer Feder) ist die Arbeit das Integral (Fläche im $F$-$s$-Diagramm, vgl. [[04_Integralrechnung_und_Flaechen]]):
> $$W = \int_{s_1}^{s_2} F(s)\,\mathrm{d}s$$

**Vorzeichen:**
- $0^\circ \le \alpha < 90^\circ \implies W > 0$ (Energie wird dem Körper *zugeführt*, z. B. Beschleunigungs- oder Hubarbeit).
- $\alpha = 90^\circ \implies W = 0$ (z. B. Zentripetalkraft oder waagrechtes Tragen: keine mechanische Arbeit!).
- $90^\circ < \alpha \le 180^\circ \implies W < 0$ (Energie wird *entzogen*, z. B. Brems- oder Reibungsarbeit $W_R = -F_R \cdot s$).

### Mechanische Energieformen & Energieerhaltung

| Energieform | Formel | Bedeutung |
| :--- | :--- | :--- |
| **Potentielle Energie (Lageenergie)** | $E_{\text{pot}} = m \cdot g \cdot h$ | Energie im homogenen Schwerefeld bezüglich frei wählbarem Nullniveau $h=0$. |
| **Kinetische Energie (Translation)** | $E_{\text{kin}} = \frac{1}{2} m v^2$ | Bewegungsenergie einer Masse $m$ mit Geschwindigkeit $v$. |
| **Spannenergie (Feder)** | $E_{\text{Spann}} = \frac{1}{2} D s^2$ | Gespeicherte Energie in einer um $s$ gedehnten/gestauchten Feder ($W = \int_0^s D x\,\mathrm{d}x$). |
| **Rotationsenergie** | $E_{\text{rot}} = \frac{1}{2} J \omega^2$ | Bewegungsenergie eines rotierenden starren Körpers (Trägheitsmoment $J$). |

> [!info] Energieerhaltungssatz der Mechanik
> In einem **abgeschlossenen System ohne Reibung** bleibt die Summe aller mechanischen Energien konstant:
> $$E_{\text{ges}} = E_{\text{pot}} + E_{\text{kin}} + E_{\text{Spann}} + E_{\text{rot}} = \text{konst.}$$
> Wirkt Reibung, wird ein Teil der mechanischen Energie in thermische Energie $Q = F_R \cdot s$ umgewandelt:
> $$E_{\text{Anfang}} = E_{\text{Ende}} + W_{\text{Reibung}}$$

### Leistung und Wirkungsgrad
- **Leistung $P$** [Watt, $1\text{ W} = 1\text{ J/s}$]: Arbeit pro Zeit.
  $$P = \frac{\Delta W}{\Delta t} = \frac{\mathrm{d}W}{\mathrm{d}t} = F \cdot v \quad (\text{für } \vec{F} \parallel \vec{v})$$
  *Wichtige Alltagseinheit:* $1\text{ kWh} = 1000\text{ W} \cdot 3600\text{ s} = 3.6\text{ MJ}$ (Energie, *nicht* Leistung!).
- **Wirkungsgrad $\eta$** (dimensionslos, $0 \le \eta \le 1$):
  $$\eta = \frac{E_{\text{nutz}}}{E_{\text{auf}}} = \frac{P_{\text{nutz}}}{P_{\text{auf}}}$$
  Bei in Serie geschalteten Wandlern (z. B. Kraftwerk $\to$ Netz $\to$ Motor) multiplizieren sich die Wirkungsgrade: $\eta_{\text{ges}} = \eta_1 \cdot \eta_2 \cdot \dots$

---

## 2. Impuls, Kraftstoss und Stossprozesse

Der **Impuls** $\vec{p}$ beschreibt die «Wucht» einer Bewegung und ist im Gegensatz zur Energie eine **Vektorgrösse**:
$$\vec{p} = m \cdot \vec{v} \qquad \text{Einheit: } 1\text{ kg}\cdot\text{m/s} = 1\text{ N}\cdot\text{s}$$

Aus Newton II ($\vec{F} = m\vec{a} = \frac{\mathrm{d}\vec{p}}{\mathrm{d}t}$) folgt der **Kraftstoss**:
$$\Delta \vec{p} = \vec{F}_{\text{mittel}} \cdot \Delta t = \int_{t_1}^{t_2} \vec{F}(t)\,\mathrm{d}t$$
*Anwendung (Knautschzone/Airbag):* Bei einem Aufprall ist $\Delta p$ vorgegeben. Vergrössert man die Bremszeit $\Delta t$, sinkt die mittlere Kraft $F = \Delta p / \Delta t$ drastisch!

> [!info] Impulserhaltungssatz
> In einem abgeschlossenen System ($\sum \vec{F}_{\text{aussen}} = \vec{0}$) bleibt der Gesamtimpuls **immer** erhalten – unabhängig davon, ob Energie in Wärme umgewandelt wird oder nicht:
> $$\sum \vec{p}_{\text{vorher}} = \sum \vec{p}_{\text{nachher}}$$

```mermaid
flowchart TD
    S["Stoss zweier Körper (abgeschlossenes System)"] --> I["Impulserhaltung gilt IMMER: m1*v1 + m2*v2 = m1*u1 + m2*u2"]
    I --> EL["Elastischer Stoss"]
    I --> INEL["Vollständig inelastischer Stoss"]
    EL --> EL1["Kinetische Energie bleibt erhalten (ΔE_kin = 0)"]
    EL --> EL2["Körper prallen voneinander ab (Billardkugeln)"]
    INEL --> INEL1["Maximaler Verlust an E_kin (Umwandlung in Wärme/Verformung)"]
    INEL --> INEL2["Körper bewegen sich gemeinsam weiter: u = (m1*v1 + m2*v2)/(m1 + m2)"]
```

### Formeln für zentrale gerade Stösse (1D, Vorzeichen von $v$ beachten!)
- **Vollständig inelastischer Stoss** (Körper verbinden sich zu einem Körper $m_1 + m_2$):
  $$u = \frac{m_1 v_1 + m_2 v_2}{m_1 + m_2} \qquad \text{Verlorene kinetische Energie: } \Delta E_{\text{kin}} = E_{\text{kin,vor}} - E_{\text{kin,nach}}$$
- **Vollständig elastischer Stoss** (Impuls- *und* Energieerhaltung):
  $$u_1 = \frac{(m_1 - m_2) v_1 + 2 m_2 v_2}{m_1 + m_2} \qquad u_2 = \frac{(m_2 - m_1) v_2 + 2 m_1 v_1}{m_1 + m_2}$$
  *Spezialfälle:*
  - $m_1 = m_2$: Die Körper **tauschen ihre Geschwindigkeiten** ($u_1 = v_2$, $u_2 = v_1$).
  - $m_1 \ll m_2$ und $v_2 = 0$ (Ball gegen Wand): $u_1 \approx -v_1$, $u_2 \approx 0$.

---

## 3. Statik und Rotationsdynamik

### Drehmoment und Gleichgewicht
Das **Drehmoment** $M$ [$\text{N}\cdot\text{m}$] misst die Drehwirkung einer Kraft bezüglich einer Drehachse:
$$M = r \cdot F_\perp = r \cdot F \cdot \sin\varphi$$
wobei $r$ der Abstand vom Drehpunkt zum Angriffspunkt der Kraft (Hebelarm $r_\perp = r\sin\varphi$) ist. (Achtung: Obwohl $1\text{ N}\cdot\text{m}$ formal wie Joule aussieht, wird für Drehmoment *nie* Joule geschrieben!)

> [!info] Statische Gleichgewichtsbedingungen (starrer Körper in Ruhe)
> 1. **Kräftegleichgewicht** (keine Translation): $\sum F_x = 0$ und $\sum F_y = 0$
> 2. **Drehmomentengleichgewicht** (keine Rotation): $\sum M_{\text{links}} = \sum M_{\text{rechts}}$ (bezüglich **jedes beliebigen** Drehpunkts – wähle ihn schlau dort, wo eine unbekannte Kraft angreift!).

Der **Schwerpunkt** $S$ ist der Punkt, an dem man sich die gesamte Gewichtskraft angreifend denken darf: $x_S = \frac{\sum m_i x_i}{\sum m_i}$.

### Trägheitsmoment und Rotationsdynamik
In der Rotation übernimmt das **Trägheitsmoment** $J$ [$\text{kg}\cdot\text{m}^2$] die Rolle der Masse $m$. Es hängt nicht nur von der Gesamtmasse ab, sondern davon, *wie weit aussen* die Masse verteilt ist ($J = \sum m_i r_i^2 = \int r^2\,\mathrm{d}m$):

| Körper (Rotation um Symmetrieachse) | Trägheitsmoment $J$ |
| :--- | :--- |
| Punktmasse / dünner Hohlzylinder (Ring) | $J = m r^2$ |
| Vollzylinder / homogene Scheibe | $J = \frac{1}{2} m r^2$ |
| Vollkugel | $J = \frac{2}{5} m r^2$ |
| Dünner Stab (Achse durch Mitte / Ende) | $J = \frac{1}{12} m L^2$ / $J = \frac{1}{3} m L^2$ |

### Analogie Translation $\leftrightarrow$ Rotation

| Translation | Rotation |
| :--- | :--- |
| Ort $s$, Geschwindigkeit $v$, Beschleunigung $a$ | Winkel $\varphi$, Winkelgeschw. $\omega$, Winkelbeschl. $\alpha = \dot{\omega}$ |
| Masse $m$ | Trägheitsmoment $J$ |
| Kraft $F = m \cdot a$ | Drehmoment $M = J \cdot \alpha$ |
| Kinetische Energie $E_{\text{kin}} = \frac{1}{2} m v^2$ | Rotationsenergie $E_{\text{rot}} = \frac{1}{2} J \omega^2$ |
| Impuls $p = m v$ | Drehimpuls $L = J \omega$ (bleibt erhalten bei $M_{\text{aussen}} = 0$, z. B. Pirouetteneffekt!) |

**Rollbewegung ohne Gleiten:** Es gilt die Rollbedingung $v = \omega \cdot r$. Die gesamte kinetische Energie ist $E_{\text{ges}} = E_{\text{trans}} + E_{\text{rot}} = \frac{1}{2} m v^2 + \frac{1}{2} J \omega^2$.
*Berühmtes Ergebnis:* Rollt eine Vollkugel ($J=\frac{2}{5}mr^2$) gegen einen Hohlzylinder ($J=mr^2$) eine Rampe hinunter, gewinnt die **Vollkugel** (unabhängig von Masse und Radius!), weil sie weniger Energie in die Rotation stecken muss.

---

## 4. Hydrostatik (Druck und Auftrieb)

Der **Druck** $p$ ist eine skalare Grösse (wirkt in Flüssigkeiten/Gasen allseitig senkrecht auf jede Begrenzungsfläche):
$$p = \frac{F_\perp}{A} \qquad \text{Einheit: } 1\text{ Pa} = 1\text{ N/m}^2, \quad 1\text{ bar} = 10^5\text{ Pa}$$

- **Pascalsches Prinzip (Hydraulische Presse):** Druck breitet sich in einer inkompressiblen Flüssigkeit allseitig gleichmässig aus: $\frac{F_1}{A_1} = \frac{F_2}{A_2}$ (bei Energieerhaltung $F_1 s_1 = F_2 s_2$).
- **Hydrostatischer Druck (Schweredruck):** In einer Flüssigkeit der Dichte $\rho$ in der Tiefe $h$ beträgt der Druck (unabhängig von der Gefässform – *hydrostatisches Paradoxon*):
  $$p(h) = p_0 + \rho \cdot g \cdot h$$
  wobei $p_0 \approx 1.013\text{ bar}$ der äussere Luftdruck ist.

> [!info] Archimedisches Prinzip (Auftrieb)
> Die **Auftriebskraft** $F_A$ auf einen eingetauchten Körper ist gleich der Gewichtskraft der von ihm **verdrängten** Flüssigkeit (oder des Gases):
> $$F_A = \rho_{\text{Flüssigkeit}} \cdot V_{\text{verdrängt}} \cdot g$$
> - **Sinken:** $\rho_K > \rho_{\text{Fl}} \implies F_G > F_A$ (bei vollständigem Eintauchen).
> - **Schweben:** $\rho_K = \rho_{\text{Fl}} \implies F_G = F_A$.
> - **Schwimmen:** $\rho_K < \rho_{\text{Fl}}$. Der Körper taucht nur so tief ein, bis $F_A = F_G$, also $\frac{V_{\text{eingetaucht}}}{V_{\text{gesamt}}} = \frac{\rho_K}{\rho_{\text{Fl}}}$.

> [!warning] Häufige Prüfungsfehler
> 1. **Energieerhaltung beim inelastischen Stoss anwenden:** Bei einem inelastischen Stoss (z. B. Kugel bleibt im Holzklotz stecken) geht *immer* kinetische Energie in Wärme verloren! Nutze für den Stossmoment **nur Impulserhaltung**, und erst *danach* (z. B. beim Hochschwingen des Pendels) die Energieerhaltung.
> 2. **Vorzeichen bei Impuls vergessen:** Prallt ein Ball mit $v$ auf eine Wand und mit $-v$ zurück, ist $|\Delta p| = |m(-v) - mv| = 2mv$ (nicht $0$!).
> 3. **Dichte beim Auftrieb verwechseln:** In $F_A = \rho_{\text{Fl}} V_{\text{verdr}} g$ steht **immer** die Dichte des umgebenden Mediums, niemals die des Körpers!

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Ballistisches Pendel (Stoss + Energieerhaltung)
> Ein Projektil ($m_1 = 10\text{ g}$) trifft waagrecht auf einen ruhenden Holzklotz ($m_2 = 1.99\text{ kg}$), der an Seilen hängt, und bleibt darin stecken. Der Klotz schwingt danach um $\Delta h = 12\text{ cm}$ nach oben. Berechne die Geschwindigkeit $v_1$ des Projektils vor dem Aufprall und den prozentualen Verlust an kinetischer Energie beim Stoss.
>
> **Lösung:**
> **Phase 2 rückwärts (Hochschwingen nach dem Stoss $\to$ Energieerhaltung):**
> $$\frac{1}{2}(m_1 + m_2) u^2 = (m_1 + m_2) g \Delta h \implies u = \sqrt{2 g \Delta h} = \sqrt{2 \cdot 9.81 \cdot 0.12} \approx 1.534\text{ m/s}$$
> **Phase 1 (Vollständig inelastischer Stoss $\to$ Impulserhaltung):**
> $$m_1 v_1 = (m_1 + m_2) u \implies v_1 = \frac{m_1 + m_2}{m_1} u = \frac{0.010 + 1.99}{0.010} \cdot 1.534 = 200 \cdot 1.534 \approx \underline{\underline{307\text{ m/s}}}$$
> **Energieverlust:**
> $E_{\text{vor}} = \frac{1}{2} (0.010) (306.9)^2 \approx 471\text{ J}$, $E_{\text{nach}} = \frac{1}{2} (2.00) (1.534)^2 \approx 2.35\text{ J}$.
> Relativer Verlust: $\frac{471 - 2.35}{471} = 99.5\%$! Fast die gesamte Energie wird in Wärme und Verformung umgewandelt.

> [!example] Musterbeispiel 2: Rollender Vollzylinder auf schiefer Ebene
> Ein homogener Vollzylinder ($J = \frac{1}{2}mr^2$) rollt aus der Ruhe ohne zu gleiten eine Rampe der Höhe $h = 2.5\text{ m}$ hinab. Berechne seine Endgeschwindigkeit $v$ am Fuss der Rampe.
>
> **Lösung:**
> Energieerhaltung ($E_{\text{pot}} = E_{\text{trans}} + E_{\text{rot}}$) mit $\omega = v/r$:
> $$m g h = \frac{1}{2} m v^2 + \frac{1}{2} \left(\frac{1}{2} m r^2\right) \left(\frac{v}{r}\right)^2 = \frac{1}{2} m v^2 + \frac{1}{4} m v^2 = \frac{3}{4} m v^2$$
> $m$ und $r$ kürzen sich weg!
> $$v = \sqrt{\frac{4}{3} g h} = \sqrt{\frac{4}{3} \cdot 9.81 \cdot 2.5} = \sqrt{32.7} \approx \underline{\underline{5.72\text{ m/s}}}$$
> *(Vergleich ohne Rotation: $v = \sqrt{2gh} \approx 7.00\text{ m/s}$ – der Zylinder ist langsamer, da ein Drittel der Energie in der Rotation steckt.)*

> [!example] Musterbeispiel 3: Statik eines einseitig eingespannten Balkens (Kragarm)
> Ein homogener Balken (Länge $L = 4.0\text{ m}$, Masse $m_B = 60\text{ kg}$) liegt auf zwei Stützen A (bei $x=0$) und B (bei $x=3.0\text{ m}$). Am äussersten rechten Ende ($x=4.0\text{ m}$) hängt eine Last $m_L = 50\text{ kg}$. Berechne die beiden Auflagerkräfte $F_A$ und $F_B$.
>
> **Lösung:**
> Schwerpunkt des Balkens bei $x_S = 2.0\text{ m}$. $F_{GB} = 60 \cdot 9.81 = 588.6\text{ N}$, $F_{GL} = 50 \cdot 9.81 = 490.5\text{ N}$.
> **Drehmomentengleichgewicht um Stütze A** ($F_A$ hat Hebelarm $0$):
> $$F_B \cdot 3.0\text{ m} = F_{GB} \cdot 2.0\text{ m} + F_{GL} \cdot 4.0\text{ m}$$
> $$F_B = \frac{588.6 \cdot 2.0 + 490.5 \cdot 4.0}{3.0} = \frac{1177.2 + 1962.0}{3.0} = \underline{\underline{1046\text{ N}}}$$
> **Kräftegleichgewicht vertikal:**
> $$F_A + F_B = F_{GB} + F_{GL} \implies F_A = 588.6 + 490.5 - 1046.4 = \underline{\underline{32.7\text{ N}}}$$

---

## Übungsaufgaben

> [!question] Aufgabe 1: Looping mit Federkatapult
> Eine Feder ($D = 800\text{ N/m}$) wird um $s = 0.25\text{ m}$ zusammengedrückt und schiesst eine Kugel ($m = 0.20\text{ kg}$) reibungsfrei in einen vertikalen Looping mit Radius $R = 0.80\text{ m}$.
> a) Mit welcher Geschwindigkeit $v_{\text{oben}}$ erreicht die Kugel den höchsten Punkt des Loopings ($h = 2R$)?
> b) Fällt die Kugel heraus oder bleibt sie auf der Bahn? (Begründe rechnerisch!)

> [!success]- Lösung anzeigen
> **a) Energieerhaltung:**
> $E_{\text{Spann}} = \frac{1}{2} D s^2 = \frac{1}{2} \cdot 800 \cdot 0.25^2 = 25.0\text{ J}$.
> Im höchsten Punkt ($h = 2R = 1.60\text{ m}$): $E_{\text{pot}} = m g (2R) = 0.20 \cdot 9.81 \cdot 1.60 = 3.139\text{ J}$.
> $E_{\text{kin,oben}} = 25.0 - 3.139 = 21.86\text{ J} \implies v_{\text{oben}} = \sqrt{\frac{2 \cdot 21.86}{0.20}} \approx \underline{\underline{14.8\text{ m/s}}}$.
> **b) Bedingung für Bahnkontakt:**
> Im höchsten Punkt muss $F_z \ge F_G$, also $\frac{m v^2}{R} \ge mg \implies v_{\min} = \sqrt{g R} = \sqrt{9.81 \cdot 0.80} \approx 2.80\text{ m/s}$.
> Da $14.8\text{ m/s} \gg 2.80\text{ m/s}$, bleibt die Kugel sicher auf der Bahn.

> [!question] Aufgabe 2: Elastischer Stoss zweier Kugeln
> Eine Stahlkugel ($m_1 = 0.40\text{ kg}$) rollt mit $v_1 = 5.0\text{ m/s}$ zentral und vollkommen elastisch auf eine ruhende Kugel ($m_2 = 1.20\text{ kg}$). Berechne die Geschwindigkeiten $u_1$ und $u_2$ nach dem Stoss.

> [!success]- Lösung anzeigen
> Mit $v_2 = 0$:
> $$u_1 = \frac{m_1 - m_2}{m_1 + m_2} v_1 = \frac{0.40 - 1.20}{0.40 + 1.20} \cdot 5.0 = \frac{-0.80}{1.60} \cdot 5.0 = \underline{\underline{-2.5\text{ m/s}}}$$
> (Kugel 1 prallt rückwärts ab.)
> $$u_2 = \frac{2 m_1}{m_1 + m_2} v_1 = \frac{2 \cdot 0.40}{1.60} \cdot 5.0 = \underline{\underline{+2.5\text{ m/s}}}$$
> *Kontrolle:* $p_{\text{vor}} = 2.0\text{ Ns}$, $p_{\text{nach}} = 0.4(-2.5) + 1.2(2.5) = 2.0\text{ Ns}$. $E_{\text{vor}} = 5.0\text{ J}$, $E_{\text{nach}} = 1.25 + 3.75 = 5.0\text{ J}$. Exakt!

> [!question] Aufgabe 3: Pirouetteneffekt (Drehimpulserhaltung)
> Eine Eiskunstläuferin dreht sich mit ausgestreckten Armen ($J_1 = 4.2\text{ kg}\cdot\text{m}^2$) mit der Frequenz $f_1 = 1.2\text{ Hz}$. Durch Anziehen der Arme verringert sie ihr Trägheitsmoment auf $J_2 = 1.5\text{ kg}\cdot\text{m}^2$.
> a) Berechne die neue Drehfrequenz $f_2$.
> b) Um wie viel Joule nimmt ihre Rotationsenergie zu – und woher kommt diese Energie?

> [!success]- Lösung anzeigen
> **a) Drehimpulserhaltung** ($L_1 = L_2 \implies J_1 \omega_1 = J_2 \omega_2 \implies J_1 f_1 = J_2 f_2$):
> $$f_2 = f_1 \cdot \frac{J_1}{J_2} = 1.2 \cdot \frac{4.2}{1.5} = \underline{\underline{3.36\text{ Hz}}}$$
> **b) Zunahme der Rotationsenergie:**
> $\omega_1 = 2\pi(1.2) = 7.54\text{ rad/s}$, $\omega_2 = 2\pi(3.36) = 21.11\text{ rad/s}$.
> $E_1 = \frac{1}{2} (4.2) (7.54)^2 = 119.4\text{ J}$, $E_2 = \frac{1}{2} (1.5) (21.11)^2 = 334.2\text{ J}$.
> $\Delta E = E_2 - E_1 \approx \underline{\underline{+215\text{ J}}}$.
> **Herkunft:** Die Läuferin leistet innere Muskelarbeit, indem sie ihre Arme gegen die Zentrifugalkraft nach innen zieht.

> [!question] Aufgabe 4: Eisberg im Meerwasser
> Ein Eisberg ($\rho_{\text{Eis}} = 917\text{ kg/m}^3$) schwimmt im Meerwasser ($\rho_{\text{Meer}} = 1025\text{ kg/m}^3$).
> a) Welcher prozentuale Anteil des Eisbergvolumens ragt über die Wasseroberfläche hinaus?
> b) Was geschieht mit dem Meeresspiegel, wenn ein schwimmender Eisberg vollständig schmilzt? (Qualitativ begründen, Dichteunterschied Süss-/Salzwasser vernachlässigt.)

> [!success]- Lösung anzeigen
> **a) Eingetauchter Anteil:**
> $F_A = F_G \implies \rho_{\text{Meer}} V_{\text{ein}} g = \rho_{\text{Eis}} V_{\text{ges}} g \implies \frac{V_{\text{ein}}}{V_{\text{ges}}} = \frac{917}{1025} = 0.8946 = 89.5\%$.
> Über Wasser ragt: $100\% - 89.5\% = \underline{\underline{10.5\%}}$.
> **b)** Der Wasserstand bleibt **unverändert**! Der Eisberg verdrängt im schwimmenden Zustand genau die Wassermasse, die seiner eigenen Masse entspricht. Beim Schmelzen nimmt dieses Schmelzwasser genau das zuvor verdrängte Volumen ein. *(Hinweis: Bei Landeis wie Grönland/Antarktis steigt der Meeresspiegel hingegen stark an!)*

---

## Active Recall (Selbsttest)

#flashcards

**Wann verrichtet eine auf einen Körper wirkende Kraft $F \ne 0$ trotzdem die mechanische Arbeit $W = 0$?** :: Wenn der Weg $s = 0$ ist ODER wenn die Kraft stets senkrecht zur Bewegungsrichtung steht ($\alpha = 90^\circ$, z. B. Zentripetalkraft oder Normalkraft).
**Welcher Erhaltungssatz gilt bei *jedem* Stoss in einem abgeschlossenen System, und welcher gilt *nur* beim elastischen Stoss?** :: Der Impulserhaltungssatz gilt immer; die Erhaltung der kinetischen Energie gilt nur beim elastischen Stoss.
**Wie hängen Kraftstoss, mittlere Kraft und Impulsänderung zusammen?** :: $\vec{F}_{\text{mittel}} \cdot \Delta t = \Delta \vec{p}$.
**Warum dreht sich ein Reifen (Hohlzylinder) beim Herunterrollen langsamer als eine gleich schwere Vollkugel gleichen Radius?** :: Weil beim Hohlzylinder die gesamte Masse aussen liegt ($J = mr^2 > \frac{2}{5}mr^2$), muss ein grösserer Anteil der potentiellen Energie in Rotationsenergie statt in Translationsenergie umgewandelt werden.
**Wie lauten die beiden Gleichgewichtsbedingungen der Statik?** :: $\sum \vec{F} = \vec{0}$ (Kräftegleichgewicht) und $\sum \vec{M} = \vec{0}$ (Drehmomentengleichgewicht bezüglich eines beliebigen Drehpunkts).
**Wovon hängt der hydrostatische Schweredruck am Boden eines Wasserbehälters ab – und wovon *nicht*?** :: Er hängt nur von der Dichte $\rho$, dem Ortsfaktor $g$ und der Füllhöhe $h$ ab ($p = \rho g h$), **nicht** von der Gefässform oder der Wassermenge (hydrostatisches Paradoxon).
**Was besagt das Archimedische Prinzip?** :: Die Auftriebskraft auf einen Körper ist gleich der Gewichtskraft des von ihm verdrängten Flüssigkeits- oder Gasvolumens ($F_A = \rho_{\text{Fl}} V_{\text{verdr}} g$).

---

## Vernetzungen

- **Physik intern:** [[01_Kinematik_und_Dynamik_Mechanik]] (Newtonsche Axiome als Grundlage), [[03_Thermodynamik_und_Waermelehre]] (Reibungswärme, 1. Hauptsatz als erweiterter Energieerhaltungssatz, Gasdruck), [[04_Elektrostatik_und_Elektrischer_Strom]] (elektrische Arbeit, Leistung und Kondensatorenergie), [[06_Schwingungen_Wellen_und_Akustik]] (Energieumwandlung beim Federpendel).
- **Mathematik:** [[04_Integralrechnung_und_Flaechen]] (Arbeit $W = \int F(s)\,\mathrm{d}s$), [[05_Vektorgeometrie_im_Raum]] (Skalarprodukt für Arbeit, Kreuzprodukt für Drehmoment $\vec{M} = \vec{r} \times \vec{F}$).
- **Geografie:** [[02_Atmosphaere_Wetter_und_Klimazonen]] (Luftdruck, Auftrieb in der Atmosphäre).
- **Überblick:** [[00_MOC_Physik]] | [[04_Vernetzung_Interdisziplinaer]]
