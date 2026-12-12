---
title: "04 Elektrostatik und Elektrischer Strom"
subject: "Physik"
chapter: 4
tags:
  - passerelle2027
  - physik
  - elektrizitaet
  - elektrostatik
  - kondensator
  - stromkreis
bm_gap: "niedrig"
status: "offen"
estimated_hours: 5
---

# 04 Elektrostatik und Elektrischer Strom

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP10_Physik_Mechanik_Thermo_und_Elektrizitaet|EP10: Mechanik, Thermodynamik & Induktion]]
> ![[EP10_Physik_Mechanik_Thermo_und_Elektrizitaet.mp3]]

> [!abstract] 🖼️ Kondensator Lade- & Entladekurve (Zeitkonstante τ = R·C)
> ![[Grafik_Physik_Thermo_Kondensator.png]]

> **Navigation:** [[03_Thermodynamik_und_Waermelehre|⬅️ Kapitel 03]] | [[00_MOC_Physik|📚 MOC Physik]] | [[05_Magnetismus_und_Elektromagnetische_Induktion|Nächstes Kapitel ➡️]] | [[00_HOME_Passerelle_2027|🏠 Home]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Was du bereits beherrschst:** Ohmsches Gesetz, spezifischer Widerstand, Serien- und Parallelschaltungen, Kirchhoffsche Regeln, elektrische Leistung und Arbeit sind Kernkompetenzen deiner TALS-Ausbildung.
> **Was neu oder tiefer ist:** Die **Feldphysik der Elektrostatik** (Coulomb-Gesetz, elektrisches Feld $\vec{E}$, Potential $\varphi$, Bewegung geladener Teilchen im homogenen E-Feld ähnlich dem waagrechten Wurf) sowie der **Kondensator** mit Dielektrikum, gespeicherter Feldenergie und exponentieller **Lade-/Entladekurve** ($\tau = R \cdot C$).

---

## Lernziele (SMK-Richtlinien)

- [ ] Das Coulomb-Gesetz anwenden und mit dem Gravitationsgesetz vergleichen.
- [ ] Das elektrische Feld $\vec{E}$ definieren, Feldlinienbilder deuten sowie Arbeit, Spannung und Potential im homogenen elektrischen Feld berechnen (inkl. Teilchenbeschleunigung und -ablenkung).
- [ ] Kapazität, Ladung, Feldstärke und gespeicherte Energie eines Plattenkondensators (mit und ohne Dielektrikum) sowie die Zeitkonstante $\tau = RC$ beim Laden/Entladen berechnen.
- [ ] Elektrischen Strom, Ohmsches Gesetz und Temperatur-/Geometrieabhängigkeit des Widerstands sicher anwenden.
- [ ] Gemischte Netzwerke mit den Kirchhoffschen Regeln (Knoten- und Maschenregel) sowie reale Spannungsquellen (Quellenspannung, Innenwiderstand, Klemmenspannung, Leistungsanpassung) berechnen.

---

## 1. Elektrostatik: Ladung, Coulomb-Gesetz und elektrisches Feld

### Elektrische Ladung
Elektrische Ladung $Q$ [Coulomb, $1\text{ C} = 1\text{ A}\cdot\text{s}$] ist **gequantelt** (Vielfache der Elementarladung $e = 1.602 \cdot 10^{-19}\text{ C}$) und in einem abgeschlossenen System **erhalten**. Gleichnamige Ladungen stossen sich ab, ungleichnamige ziehen sich an.

> [!info] Coulombsches Gesetz
> Die elektrostatische Kraft zwischen zwei Punktladungen $Q_1$ und $Q_2$ im Abstand $r$ im Vakuum beträgt:
> $$F_C = \frac{1}{4\pi \varepsilon_0} \cdot \frac{|Q_1 \cdot Q_2|}{r^2}$$
> mit der elektrischen Feldkonstanten $\varepsilon_0 = 8.854 \cdot 10^{-12}\text{ C}^2/(\text{N}\cdot\text{m}^2)$ (oder $\text{F/m}$); $\frac{1}{4\pi\varepsilon_0} \approx 8.988 \cdot 10^9\text{ N}\cdot\text{m}^2/\text{C}^2$.

### Elektrisches Feld $\vec{E}$ und Spannung $U$
Statt einer unvermittelten Fernwirkung beschreibt die Physik die Wechselwirkung über das **elektrische Feld** $\vec{E}$: Eine Ladung erzeugt im Raum um sich ein Feld, und dieses Feld übt auf eine Probeladung $q$ eine Kraft aus.

> [!info] Elektrische Feldstärke und Spannung
> - **Feldstärke:** $\vec{E} = \frac{\vec{F}_{\text{el}}}{q}$ [$\text{N/C} = \text{V/m}$]. Richtung: stets in Richtung der Kraft auf eine **positive** Probeladung (Feldlinien verlaufen von $+$ nach $-$).
> - **Radialfeld einer Punktladung $Q$:** $E(r) = \frac{1}{4\pi\varepsilon_0} \frac{|Q|}{r^2}$.
> - **Homogenes Feld (Plattenkondensator, Abstand $d$, Spannung $U$):**
>   $$E = \frac{U}{d} = \text{konst.}$$
> - **Elektrische Spannung $U$** [Volt, $1\text{ V} = 1\text{ J/C}$] ist die Potentialdifferenz $\Delta\varphi$ bzw. die Arbeit pro Ladungseinheit:
>   $$U = \frac{W_{\text{el}}}{q} \implies W_{\text{el}} = q \cdot U$$

**Elektronenvolt ($\text{eV}$):** In der Atom- und Kernphysik (vgl. [[08_Atom_Kernphysik_und_Radioaktivitaet]]) ist $1\text{ eV}$ die kinetische Energie, die ein Elektron ($q=e$) beim Durchlaufen der Spannung $U = 1\text{ V}$ gewinnt:
$$1\text{ eV} = 1.602 \cdot 10^{-19}\text{ J}$$
Beschleunigt man ein geladenes Teilchen (Masse $m$, Ladung $q$) aus der Ruhe durch eine Spannung $U_B$, gilt:
$$\frac{1}{2} m v^2 = q \cdot U_B \implies v = \sqrt{\frac{2 q U_B}{m}}$$
Tritt ein Teilchen senkrecht in ein homogenes Querfeld (Plattenkondensator) ein, beschreibt es eine **Parabelbahn** (exakt analog zum waagrechten Wurf mit $a_y = \frac{q E}{m}$ statt $g$!).

---

## 2. Der Kondensator

Ein Kondensator speichert elektrische Ladung und elektrische Feldenergie. Die **Kapazität** $C$ [Farad, $1\text{ F} = 1\text{ C/V}$] gibt an, wie viel Ladung pro Volt gespeichert wird:
$$C = \frac{Q}{U}$$

> [!info] Plattenkondensator (Fläche $A$, Abstand $d$, Dielektrikum $\varepsilon_r$)
> - **Kapazität:** $C = \varepsilon_0 \cdot \varepsilon_r \cdot \frac{A}{d}$ ($\varepsilon_r \ge 1$: relative Permittivität; Luft/Vakuum $\varepsilon_r \approx 1$, Papier $\approx 3$, Wasser $\approx 80$).
> - **Gespeicherte Energie:** Weil die Spannung während des Ladens linear von $0$ auf $U$ steigt ($W = \int_0^Q U(q)\,\mathrm{d}q$), gilt:
>   $$E_{\text{el}} = \frac{1}{2} Q U = \frac{1}{2} C U^2 = \frac{Q^2}{2C}$$
> - **Schaltungen (genau umgekehrt zu Widerständen!):**
>   - Parallelschaltung: $C_{\text{ges}} = C_1 + C_2 + \dots$
>   - Serieschaltung: $\frac{1}{C_{\text{ges}}} = \frac{1}{C_1} + \frac{1}{C_2} + \dots$

### Auf- und Entladen über einen Widerstand $R$ (RC-Glied)
Beim Entladen eines auf $U_0$ geladenen Kondensators über einen Widerstand $R$ nehmen Spannung $U(t)$, Ladung $Q(t)$ und Strom $I(t)$ **exponentiell** ab (vgl. [[08_Folgen_Reihen_und_Wachstum]]):
$$U_{\text{Entladen}}(t) = U_0 \cdot e^{-t/\tau} \qquad \text{und} \qquad U_{\text{Laden}}(t) = U_0 \cdot \left(1 - e^{-t/\tau}\right)$$
mit der **Zeitkonstanten** $\tau = R \cdot C$ [$\text{s}$]. Nach $t = \tau$ ist der Kondensator beim Entladen auf $1/e \approx 36.8\%$ abgefallen (bzw. beim Laden auf $63.2\%$ aufgeladen); nach $5\tau$ gilt der Vorgang praktisch als abgeschlossen ($> 99\%$).

---

## 3. Elektrischer Strom, Widerstand und Stromkreise

### Grundgrössen
- **Elektrische Stromstärke $I$** [Ampere, $1\text{ A} = 1\text{ C/s}$]: Ladung pro Zeit, die durch einen Leiterquerschnitt fliesst: $I = \frac{\Delta Q}{\Delta t}$.
  *Richtung:* **Technische Stromrichtung** von $+$ nach $-$ (ausserhalb der Quelle); Elektronen fliessen physikalisch von $-$ nach $+$.
- **Elektrischer Widerstand $R$** [Ohm, $1\ \Omega = 1\text{ V/A}$]: $R = \frac{U}{I}$.
  Das **Ohmsche Gesetz** besagt, dass bei metallischen Leitern bei konstanter Temperatur $I \propto U$ gilt ($R = \text{konst.}$).
- **Spezifischer Widerstand $\rho$** [$\Omega\cdot\text{m}$ oder $\Omega\cdot\text{mm}^2/\text{m}$]:
  $$R = \rho \cdot \frac{l}{A}$$
  ($l$: Leiterlänge, $A$: Querschnittsfläche). Bei Metallen steigt $R$ mit der Temperatur (stärkere Gitterschwingungen behindern Elektronen); bei Halbleitern sinkt $R$ (Heissleiter/NTC).
- **Elektrische Leistung & Arbeit:**
  $$P = U \cdot I = I^2 R = \frac{U^2}{R} \qquad \text{und} \qquad W_{\text{el}} = P \cdot t = U \cdot I \cdot t$$

### Kirchhoffsche Regeln & Schaltungen

```mermaid
flowchart TD
    K["Kirchhoffsche Gesetze"] --> K1["1. Knotenregel (Ladungserhaltung)"]
    K --> K2["2. Maschenregel (Energieerhaltung)"]
    K1 --> K1D["Summe aller zufliessenden Ströme = Summe aller abfliessenden Ströme"]
    K2 --> K2D["Summe aller Spannungen in einer geschlossenen Masche = 0"]
```

| Schaltungsart | Stromstärke $I$ | Spannung $U$ | Gesamtwiderstand $R_{\text{ges}}$ |
| :--- | :--- | :--- | :--- |
| **Serieschaltung** | $I_{\text{ges}} = I_1 = I_2 = \dots$ | $U_{\text{ges}} = U_1 + U_2 + \dots$ | $R_{\text{ges}} = R_1 + R_2 + \dots$ |
| **Parallelschaltung** | $I_{\text{ges}} = I_1 + I_2 + \dots$ | $U_{\text{ges}} = U_1 = U_2 = \dots$ | $\frac{1}{R_{\text{ges}}} = \frac{1}{R_1} + \frac{1}{R_2} + \dots$ |

### Reale Spannungsquelle (Innenwiderstand)
Jede reale Batterie oder jedes Netzteil besitzt neben der idealen **Quellenspannung (Leerlaufspannung)** $U_0$ einen **Innenwiderstand** $R_i$. Fliesst ein Strom $I$ durch einen äusseren Lastwiderstand $R_a$, fällt am Innenwiderstand die Spannung $I \cdot R_i$ ab. Die messbare **Klemmenspannung** $U_{\text{Kl}}$ sinkt:
$$U_{\text{Kl}} = U_0 - I \cdot R_i \qquad \text{mit } I = \frac{U_0}{R_i + R_a}$$
- **Kurzschlussstrom** ($R_a = 0 \implies U_{\text{Kl}} = 0$): $I_K = \frac{U_0}{R_i}$.
- **Leistungsanpassung:** Die maximale Leistung am Verbraucher $R_a$ wird erreicht, wenn **$R_a = R_i$** gilt (Beweis über Ableitung $\frac{\mathrm{d}P_a}{\mathrm{d}R_a} = 0$, vgl. [[03_Differentialrechnung_und_Kurvendiskussion]]!). Der Wirkungsgrad beträgt dann allerdings nur $\eta = 50\%$.

> [!warning] Häufige Prüfungsfehler in der Elektrizitätslehre
> 1. **Kondensator bei konstanter Ladung vs. konstanter Spannung:** Wird der Plattenabstand $d$ vergrössert, sinkt $C$.
>    - *Mit angeschlossener Batterie* ($U = \text{konst.}$): $Q = CU$ sinkt, $E = U/d$ sinkt, $E_{\text{el}} = \frac{1}{2}CU^2$ sinkt.
>    - *Abgeklemmt/isoliert* ($Q = \text{konst.}$): $U = Q/C$ **steigt**, $E$ bleibt konstant, $E_{\text{el}} = \frac{Q^2}{2C}$ **steigt** (du leistest mechanische Trennarbeit!).
> 2. **Serien- und Parallelschaltung bei Kondensatoren mit Widerständen verwechseln:** Bei Kondensatoren addieren sich die Kapazitäten in der *Parallelschaltung*!
> 3. **Amperemeter vs. Voltmeter:** Amperemeter immer **in Serie** (möglichst kleiner Innenwiderstand), Voltmeter immer **parallel** (möglichst grosser Innenwiderstand).

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Elektronenstrahl im Plattenkondensator (Kathodenstrahlröhre)
> Elektronen ($m_e = 9.109 \cdot 10^{-31}\text{ kg}$, $e = 1.602 \cdot 10^{-19}\text{ C}$) werden aus der Ruhe durch $U_B = 1000\text{ V}$ beschleunigt und treten anschliessend mittig und parallel zu den Platten in einen Ablenkkondensator ein (Plattenlänge $l = 6.0\text{ cm}$, Plattenabstand $d = 2.0\text{ cm}$, Ablenkspannung $U_A = 150\text{ V}$).
> a) Mit welcher Geschwindigkeit $v_x$ treten sie in den Kondensator ein?
> b) Um welche Strecke $y$ werden sie bis zum Verlassen der Platten abgelenkt?
>
> **Lösung:**
> **a) Beschleunigung:**
> $$v_x = \sqrt{\frac{2 e U_B}{m_e}} = \sqrt{\frac{2 \cdot 1.602 \cdot 10^{-19} \cdot 1000}{9.109 \cdot 10^{-31}}} \approx \underline{\underline{1.875 \cdot 10^7\text{ m/s}}}$$
> *(ca. $6.3\%$ der Lichtgeschwindigkeit $\to$ klassische Rechnung noch gut zulässig.)*
>
> **b) Ablenkung (analog zum waagrechten Wurf):**
> Durchflugzeit: $t = \frac{l}{v_x}$.
> Querbeschleunigung: $a_y = \frac{F_{\text{el}}}{m_e} = \frac{e E}{m_e} = \frac{e U_A}{m_e d}$.
> Ablenkung $y = \frac{1}{2} a_y t^2$:
> $$y = \frac{1}{2} \cdot \frac{e U_A}{m_e d} \cdot \frac{l^2}{v_x^2}$$
> Setzt man $v_x^2 = \frac{2 e U_B}{m_e}$ ein, kürzen sich $e$ und $m_e$ vollständig heraus!
> $$y = \frac{U_A \cdot l^2}{4 \cdot U_B \cdot d} = \frac{150 \cdot (0.060)^2}{4 \cdot 1000 \cdot 0.020} = \frac{0.54}{80} = 0.00675\text{ m} = \underline{\underline{6.75\text{ mm}}}$$
> *(Da $6.75\text{ mm} < d/2 = 10\text{ mm}$, stossen die Elektronen nicht an die Platte!)*

> [!example] Musterbeispiel 2: Reale Batterie (Quellenspannung & Innenwiderstand)
> Eine Autobatterie liefert bei einem Laststrom von $I_1 = 10\text{ A}$ eine Klemmenspannung von $U_1 = 12.2\text{ V}$. Beim Anlassen des Motors fliessen $I_2 = 150\text{ A}$ und die Klemmenspannung bricht auf $U_2 = 9.4\text{ V}$ ein. Bestimme $U_0$, $R_i$ und den Kurzschlussstrom $I_K$.
>
> **Lösung:**
> Aus $U_{\text{Kl}} = U_0 - I \cdot R_i$ ergeben sich zwei Gleichungen:
> (1) $12.2 = U_0 - 10 R_i$
> (2) $9.4 = U_0 - 150 R_i$
> Subtraktion $(1) - (2)$:
> $$2.8 = 140 R_i \implies R_i = \frac{2.8}{140} = \underline{\underline{0.020\ \Omega = 20\text{ m}\Omega}}$$
> Einsetzen in (1): $U_0 = 12.2 + 10 \cdot 0.020 = \underline{\underline{12.4\text{ V}}}$.
> Kurzschlussstrom: $I_K = \frac{U_0}{R_i} = \frac{12.4}{0.020} = \underline{\underline{620\text{ A}}}$.

---

## Übungsaufgaben

> [!question] Aufgabe 1: Coulomb-Kraft vs. Gravitationskraft
> Im Wasserstoffatom umkreist ein Elektron ein Proton im Abstand $r = 5.29 \cdot 10^{-11}\text{ m}$. Berechne das Verhältnis $F_C / F_G$ zwischen elektrischer Anziehungskraft und Gravitationskraft. ($m_p = 1.673 \cdot 10^{-27}\text{ kg}$, $m_e = 9.109 \cdot 10^{-31}\text{ kg}$.)

> [!success]- Lösung anzeigen
> Da sich $r^2$ herauskürzt:
> $$\frac{F_C}{F_G} = \frac{\frac{1}{4\pi\varepsilon_0} e^2}{G m_p m_e} = \frac{8.988 \cdot 10^9 \cdot (1.602 \cdot 10^{-19})^2}{6.674 \cdot 10^{-11} \cdot 1.673 \cdot 10^{-27} \cdot 9.109 \cdot 10^{-31}} = \frac{2.307 \cdot 10^{-28}}{1.017 \cdot 10^{-67}} \approx \underline{\underline{2.27 \cdot 10^{39}}}$$
> *Fazit:* Auf atomarer Ebene ist die Gravitation gegenüber der elektrischen Kraft völlig vernachlässigbar!

> [!question] Aufgabe 2: Plattenkondensator mit Dielektrikum
> Ein Luftkondensator ($A = 0.040\text{ m}^2$, $d = 2.0\text{ mm}$) wird an $U = 500\text{ V}$ aufgeladen und anschliessend von der Spannungsquelle **getrennt**. Danach schiebt man eine Glasplatte ($\varepsilon_r = 5.0$) vollständig zwischen die Platten.
> a) Berechne ursprüngliche Kapazität $C_0$, Ladung $Q$ und Energie $E_0$.
> b) Wie gross sind neue Kapazität $C_1$, neue Spannung $U_1$ und neue Energie $E_1$? Woher/wohin geht die Energiedifferenz?

> [!success]- Lösung anzeigen
> **a)** $C_0 = \varepsilon_0 \frac{A}{d} = 8.854 \cdot 10^{-12} \cdot \frac{0.040}{0.002} = \underline{\underline{1.77 \cdot 10^{-10}\text{ F} = 177\text{ pF}}}$.
> $Q = C_0 U = 1.771 \cdot 10^{-10} \cdot 500 = \underline{\underline{8.85 \cdot 10^{-8}\text{ C}}}$.
> $E_0 = \frac{1}{2} C_0 U^2 = 0.5 \cdot 1.771 \cdot 10^{-10} \cdot 500^2 = \underline{\underline{2.21 \cdot 10^{-5}\text{ J}}}$.
> **b)** Da abgeklemmt, bleibt $Q = \text{konst.}$!
> $C_1 = \varepsilon_r C_0 = 5.0 \cdot 177.1\text{ pF} = \underline{\underline{885\text{ pF}}}$.
> $U_1 = \frac{Q}{C_1} = \frac{U}{\varepsilon_r} = \underline{\underline{100\text{ V}}}$.
> $E_1 = \frac{1}{2} Q U_1 = \frac{E_0}{5} = \underline{\underline{4.43 \cdot 10^{-6}\text{ J}}}$.
> **Erklärung:** Die Feldenergie sinkt, weil das elektrische Feld die polarisierbare Glasplatte aktiv *hineinzieht* (das Feld leistet mechanische Arbeit an der Platte).

> [!question] Aufgabe 3: RC-Entladung
> Ein Kondensator ($C = 470\ \mu\text{F}$) ist auf $U_0 = 24\text{ V}$ geladen und wird über $R = 10\text{ k}\Omega$ entladen.
> a) Berechne die Zeitkonstante $\tau$.
> b) Nach welcher Zeit $t$ ist die Spannung auf $U = 3.0\text{ V}$ abgesunken?

> [!success]- Lösung anzeigen
> **a)** $\tau = R \cdot C = 10 \cdot 10^3\ \Omega \cdot 470 \cdot 10^{-6}\text{ F} = \underline{\underline{4.7\text{ s}}}$.
> **b)** Aus $U(t) = U_0 e^{-t/\tau}$ folgt:
> $$\frac{3.0}{24} = e^{-t/4.7} \implies \ln(0.125) = -\frac{t}{4.7} \implies t = -4.7 \cdot (-2.079) \approx \underline{\underline{9.77\text{ s}}}$$

> [!question] Aufgabe 4: Gemischte Widerstandsschaltung
> An einer Spannung $U = 12\text{ V}$ liegt $R_1 = 20\ \Omega$ in Serie mit der Parallelschaltung aus $R_2 = 30\ \Omega$ und $R_3 = 60\ \Omega$. Berechne den Gesamtwiderstand $R_{\text{ges}}$, den Gesamtstrom $I_{\text{ges}}$ sowie den Strom $I_2$ durch $R_2$.

> [!success]- Lösung anzeigen
> Parallelschaltung: $R_{23} = \frac{R_2 R_3}{R_2 + R_3} = \frac{30 \cdot 60}{30 + 60} = 20\ \Omega$.
> Gesamtwiderstand: $R_{\text{ges}} = R_1 + R_{23} = 20 + 20 = \underline{\underline{40\ \Omega}}$.
> Gesamtstrom: $I_{\text{ges}} = \frac{U}{R_{\text{ges}}} = \frac{12}{40} = \underline{\underline{0.30\text{ A}}}$.
> Spannung über $R_{23}$: $U_{23} = I_{\text{ges}} \cdot R_{23} = 0.30 \cdot 20 = 6.0\text{ V}$.
> Strom durch $R_2$: $I_2 = \frac{U_{23}}{R_2} = \frac{6.0}{30} = \underline{\underline{0.20\text{ A}}}$ (und $I_3 = 0.10\text{ A}$, Probe: $0.20 + 0.10 = 0.30\text{ A}$).

---

## Active Recall (Selbsttest)

#flashcards

**Wie ist die Richtung elektrischer Feldlinien definiert?** :: Stets in Richtung der Kraft auf eine *positive* Probeladung – sie beginnen auf positiven Ladungen und enden auf negativen Ladungen.
**Wie gross ist die Energie $1\text{ eV}$ in Joule?** :: $1\text{ eV} = 1.602 \cdot 10^{-19}\text{ J}$.
**Warum steht in der Formel für die Kondensatorenergie $E = \frac{1}{2} Q U$ der Faktor $\frac{1}{2}$?** :: Weil die Spannung während des Aufladens nicht konstant $U$ ist, sondern linear von $0$ auf $U$ ansteigt (mittlere Spannung ist $\frac{1}{2}U$; Dreiecksfläche im $Q$-$U$-Diagramm).
**Auf welchen physikalischen Erhaltungssätzen beruhen die beiden Kirchhoffschen Regeln?** :: Knotenregel = Ladungserhaltung; Maschenregel = Energieerhaltung.
**Warum sinkt die Klemmenspannung einer Batterie, wenn ein grosser Verbraucher eingeschaltet wird?** :: Weil ein grösserer Strom $I$ einen grösseren inneren Spannungsabfall $I \cdot R_i$ am Innenwiderstand der Batterie verursacht ($U_{\text{Kl}} = U_0 - I R_i$).
**Wie gross ist die Zeitkonstante $\tau$ eines RC-Glieds und welche Bedeutung hat sie?** :: $\tau = R \cdot C$. Nach der Zeit $t = \tau$ ist die Spannung beim Entladen auf $1/e \approx 36.8\%$ des Anfangswerts abgesunken.

---

## Vernetzungen

- **Physik intern:** [[01_Kinematik_und_Dynamik_Mechanik]] (Gravitationsgesetz vs. Coulomb, waagrechter Wurf vs. Teilchenablenkung), [[05_Magnetismus_und_Elektromagnetische_Induktion]] (Lorentzkraft, Wechselstrom, Induktion), [[08_Atom_Kernphysik_und_Radioaktivitaet]] (Energieeinheit $\text{eV}$, Röntgenröhre).
- **Chemie:** [[06_Redoxreaktionen_und_Elektrochemie]] (galvanische Zellen als Spannungsquellen, Elektrolyse).
- **Biologie:** [[06_Nervensystem_Sinnesorgane_und_Hormonsystem]] (Membranpotential als Kondensator, Aktionspotential).
- **Mathematik:** [[08_Folgen_Reihen_und_Wachstum]] (exponentielle RC-Entladung).
- **Überblick:** [[00_MOC_Physik]] | [[04_Vernetzung_Interdisziplinaer]]
