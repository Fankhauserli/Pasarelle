---
title: "01 Kinematik und Dynamik (Mechanik)"
subject: "Physik"
chapter: 1
tags:
  - passerelle2027
  - physik
  - mechanik
  - kinematik
  - dynamik
  - gravitation
bm_gap: "niedrig"
status: "offen"
estimated_hours: 6
---

# 01 Kinematik und Dynamik (Mechanik)

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP10_Physik_Mechanik_Thermo_und_Elektrizitaet|EP10: Mechanik, Thermodynamik & Induktion]]
> ![[EP10_Physik_Mechanik_Thermo_und_Elektrizitaet.mp3]]

> [!abstract] 🖼️ Schiefer Wurf (Wurfparabeln) & Energieerhaltung
> ![[Grafik_Physik_Wurf_Energie.png]]

> **Navigation:** [[00_MOC_Physik|⬅️ MOC Physik]] | [[02_Arbeit_Energie_Impuls_und_Drehbewegung|Nächstes Kapitel ➡️]] | [[00_HOME_Passerelle_2027|🏠 Home]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Was du bereits beherrschst:** SI-Einheiten, gleichförmige und gleichmässig beschleunigte Bewegungen, freier Fall, Kräftezerlegung auf der schiefen Ebene sowie Haft- und Gleitreibung sind dir aus der technischen BM vertraut.
> **Was neu oder tiefer ist:** Die Passerelle verlangt souveräne **Vektorzerlegung** beim schiefen Wurf (inkl. Bahnkurve $y(x)$), die formale Verknüpfung von Kinematik mit **Ableitung und Integral**, die präzise Unterscheidung von **Zentripetalkraft** (Inertialsystem) vs. Scheinkraft sowie das **Newtonsche Gravitationsgesetz** in Kombination mit den **Keplerschen Gesetzen** (Satellitenbahnen, Fluchtgeschwindigkeit).

---

## Lernziele (SMK-Richtlinien)

- [ ] SI-Basiseinheiten sicher anwenden, Vorsätze umrechnen, Dimensionsanalysen durchführen und Messfehler (absolut/relativ, signifikante Stellen) korrekt angeben.
- [ ] Bewegungen in $t$-$s$-, $t$-$v$- und $t$-$a$-Diagrammen qualitativ und quantitativ interpretieren (Steigung = Ableitung, Fläche = Integral).
- [ ] Gleichförmige und gleichmässig beschleunigte Bewegungen inkl. Bremsweg, Begegnungsaufgaben und freiem Fall sicher berechnen.
- [ ] Den waagrechten und schiefen Wurf durch das Superpositionsprinzip in $x$- und $y$-Komponenten zerlegen und Wurfweite, Wurfhöhe sowie Aufprallgeschwindigkeit bestimmen.
- [ ] Die gleichförmige Kreisbewegung mit Winkelgeschwindigkeit, Bahngeschwindigkeit und Zentripetalbeschleunigung beschreiben.
- [ ] Die drei Newtonschen Axiome formulieren, Freikörperbilder zeichnen und gekoppelte Systeme (schiefe Ebene, Seilzüge, Reibung, Hookesche Feder) lösen.
- [ ] Das Newtonsche Gravitationsgesetz und die drei Keplerschen Gesetze auf Planeten- und Satellitenbewegungen anwenden.

---

## 1. Physikalische Grössen, SI-System und Messfehler

Jede physikalische Grösse besteht aus dem Produkt von **Zahlenwert** und **Einheit** (z. B. $v = 12.5\text{ m/s}$). Das internationale Einheitensystem (**SI**) basiert auf sieben Basiseinheiten, von denen in der Mechanik vor allem drei zentral sind:

| Grösse | Formelzeichen | SI-Basiseinheit | Beispiel einer abgeleiteten Einheit |
| :--- | :---: | :--- | :--- |
| Länge | $l, s, x$ | Meter ($\text{m}$) | Geschwindigkeit: $\text{m/s}$ |
| Masse | $m$ | Kilogramm ($\text{kg}$) | Kraft: $1\text{ N} = 1\text{ kg}\cdot\text{m/s}^2$ |
| Zeit | $t$ | Sekunde ($\text{s}$) | Energie: $1\text{ J} = 1\text{ N}\cdot\text{m} = 1\text{ kg}\cdot\text{m}^2/\text{s}^2$ |

### Messfehler und signifikante Stellen
Kein Messinstrument misst unendlich genau. Man unterscheidet:
- **Systematische Fehler:** reproduzierbare Abweichungen in eine Richtung (z. B. falsch kalibrierte Waage, Nullpunktfehler). Sie mindern die *Richtigkeit*.
- **Zufällige (statistische) Fehler:** unvorhersehbare Schwankungen (z. B. Reaktionszeit beim Stoppen). Sie werden durch Mehrfachmessung und Mittelwertbildung reduziert.

> [!info] Absoluter und relativer Fehler
> Ist $x_0$ der Messwert (oder Mittelwert) und $\Delta x$ die Messunsicherheit (absoluter Fehler), schreibt man $x = x_0 \pm \Delta x$. Der **relative Fehler** ist dimensionslos (oft in %):
> $$\delta x = \frac{\Delta x}{|x_0|}$$
> Bei Multiplikation/Division von Messgrössen **addieren sich die relativen Fehler** (Grösstfehlerabschätzung): $\frac{\Delta z}{z} = \frac{\Delta x}{x} + \frac{\Delta y}{y}$.

**Signifikante Stellen:** Führende Nullen zählen *nicht* ($0.00450\text{ m}$ hat 3 signifikante Stellen: 4, 5, 0). Das Endergebnis einer Rechnung darf nicht mehr signifikante Stellen enthalten als die ungenaueste Eingangsgrösse.

---

## 2. Kinematik: Beschreibung von Bewegungen

Die Kinematik beschreibt den zeitlichen Verlauf von Ort $\vec{s}(t)$, Geschwindigkeit $\vec{v}(t)$ und Beschleunigung $\vec{a}(t)$, ohne nach den Ursachen (Kräften) zu fragen.

> [!info] Differential- und Integralzusammenhang der Kinematik
> Momentangeschwindigkeit und Momentanbeschleunigung sind die zeitlichen Ableitungen des Ortes bzw. der Geschwindigkeit (siehe [[03_Differentialrechnung_und_Kurvendiskussion]] und [[04_Integralrechnung_und_Flaechen]]):
> $$v(t) = \frac{\mathrm{d}s}{\mathrm{d}t} = \dot{s}(t) \qquad \text{und} \qquad a(t) = \frac{\mathrm{d}v}{\mathrm{d}t} = \dot{v}(t) = \ddot{s}(t)$$
> Umgekehrt gilt durch Integration:
> $$\Delta s = \int_{t_1}^{t_2} v(t)\,\mathrm{d}t \quad \text{(Fläche unter } v\text{-}t\text{-Kurve)} \qquad \Delta v = \int_{t_1}^{t_2} a(t)\,\mathrm{d}t \quad \text{(Fläche unter } a\text{-}t\text{-Kurve)}$$

```mermaid
flowchart LR
    S["Ort s(t) [m]"] -->|"Ableitung ds/dt (Steigung)"| V["Geschwindigkeit v(t) [m/s]"]
    V -->|"Ableitung dv/dt (Steigung)"| A["Beschleunigung a(t) [m/s²]"]
    A -->|"Integral ∫ a dt (Fläche)"| V
    V -->|"Integral ∫ v dt (Fläche)"| S
```

### Grundtypen geradliniger Bewegungen

| Bewegungsart | Beschleunigung $a(t)$ | Geschwindigkeit $v(t)$ | Ort $s(t)$ | Weg-Geschwindigkeits-Relation |
| :--- | :--- | :--- | :--- | :--- |
| **Gleichförmig** | $a = 0$ | $v(t) = v_0 = \text{konst.}$ | $s(t) = s_0 + v_0 \cdot t$ | — |
| **Gleichmässig beschleunigt** | $a(t) = a = \text{konst.}$ | $v(t) = v_0 + a \cdot t$ | $s(t) = s_0 + v_0 t + \frac{1}{2}a t^2$ | $v^2 - v_0^2 = 2a(s - s_0)$ |
| **Freier Fall** (ohne Luftwiderstand) | $a = -g \approx -9.81\text{ m/s}^2$ (nach oben $+$) | $v(t) = v_0 - g t$ | $y(t) = y_0 + v_0 t - \frac{1}{2}g t^2$ | $v^2 - v_0^2 = -2g(y - y_0)$ |

### Waagrechter und schiefer Wurf (Superpositionsprinzip)
Nach dem **Unabhängigkeitsprinzip (Superpositionsprinzip)** überlagern sich horizontale ($x$) und vertikale ($y$) Bewegung vollkommen unabhängig voneinander (bei Vernachlässigung des Luftwiderstands):
- **$x$-Richtung:** gleichförmig ($a_x = 0$), da keine horizontale Kraft wirkt.
- **$y$-Richtung:** gleichmässig beschleunigt ($a_y = -g$), da die Gewichtskraft senkrecht nach unten wirkt.

Wird ein Körper vom Punkt $(0, y_0)$ mit Anfangsgeschwindigkeit $v_0$ unter dem Abwurfwinkel $\alpha$ zur Horizontalen abgeworfen, so gilt $v_{0x} = v_0 \cos\alpha$ und $v_{0y} = v_0 \sin\alpha$:
$$x(t) = (v_0 \cos\alpha)\cdot t \qquad \text{und} \qquad y(t) = y_0 + (v_0 \sin\alpha)\cdot t - \frac{1}{2}g t^2$$

Eliminiert man die Zeit $t = \frac{x}{v_0 \cos\alpha}$, erhält man die **Wurfparabel (Bahnkurve)**:
$$y(x) = y_0 + x \tan\alpha - \frac{g}{2 v_0^2 \cos^2\alpha} x^2$$

Für den Spezialfall $y_0 = 0$ (Abwurf und Aufprall auf gleicher Höhe) ergeben sich:
- **Steigzeit** ($v_y = 0$): $t_{\text{steig}} = \frac{v_0 \sin\alpha}{g}$, gesamte **Flugdauer**: $t_{\text{ges}} = \frac{2 v_0 \sin\alpha}{g}$.
- **Maximale Wurfhöhe:** $h_{\max} = \frac{v_0^2 \sin^2\alpha}{2g}$.
- **Wurfweite:** $w = \frac{v_0^2 \sin(2\alpha)}{g}$ (maximal bei $\alpha = 45^\circ$, da $\sin(90^\circ) = 1$).
- **Waagrechter Wurf** ($\alpha = 0^\circ$ aus Höhe $h$): $t_{\text{fall}} = \sqrt{\frac{2h}{g}}$, Weite $w = v_0 \sqrt{\frac{2h}{g}}$, Aufprallgeschwindigkeit $v = \sqrt{v_0^2 + (gt_{\text{fall}})^2} = \sqrt{v_0^2 + 2gh}$.

### Gleichförmige Kreisbewegung
Ein Körper bewegt sich mit konstantem Betrag der Bahngeschwindigkeit $v$ auf einer Kreisbahn mit Radius $r$. Weil sich die **Richtung** des Geschwindigkeitsvektors ständig ändert, liegt eine ständige Beschleunigung zum Kreismittelpunkt vor (**Zentripetalbeschleunigung** $\vec{a}_z$).

> [!info] Grössen der gleichförmigen Kreisbewegung
> - **Umlaufdauer** $T$ [$\text{s}$] und **Frequenz** $f = \frac{1}{T}$ [$\text{Hz} = \text{s}^{-1}$]
> - **Winkelgeschwindigkeit:** $\omega = \frac{\Delta \varphi}{\Delta t} = \frac{2\pi}{T} = 2\pi f$ [$\text{rad/s}$]
> - **Bahngeschwindigkeit:** $v = \frac{2\pi r}{T} = \omega \cdot r$ [$\text{m/s}$]
> - **Zentripetalbeschleunigung:** $a_z = \frac{v^2}{r} = \omega^2 \cdot r$ [$\text{m/s}^2$] (stets radial nach innen gerichtet!)

---

## 3. Dynamik: Newtonsche Axiome und Kraftarten

Die Dynamik verknüpft die Bewegung mit ihrer Ursache, der **Kraft** $\vec{F}$ (Vektorgrösse, Einheit $\text{N}$).

### Die drei Newtonschen Axiome
1. **Trägheitsgesetz (Newton I):** Wirkt auf einen Körper keine resultierende Kraft ($\sum \vec{F} = \vec{0}$), so verharrt er im Zustand der Ruhe oder der gleichförmigen geradlinigen Bewegung. Ein Bezugssystem, in dem dies gilt, heisst **Inertialsystem**.
2. **Aktionsprinzip / Grundgleichung (Newton II):** Die resultierende Kraft ist gleich dem Produkt aus Masse und Beschleunigung (allgemeiner: zeitliche Änderung des Impulses):
   $$\vec{F}_{\text{res}} = \sum \vec{F}_i = m \cdot \vec{a} = \frac{\mathrm{d}\vec{p}}{\mathrm{d}t}$$
3. **Wechselwirkungsprinzip (Newton III – actio = reactio):** Übt Körper A auf Körper B eine Kraft $\vec{F}_{A \to B}$ aus, so übt Körper B auf Körper A eine gleich grosse, entgegengesetzt gerichtete Kraft aus:
   $$\vec{F}_{A \to B} = -\vec{F}_{B \to A}$$
   *Wichtig:* Aktions- und Reaktionskraft greifen **immer an zwei verschiedenen Körpern** an und heben sich daher am einzelnen Körper *nicht* auf!

### Wichtige Kraftarten der Mechanik

| Kraftart | Formel | Richtung & physikalische Bedeutung |
| :--- | :--- | :--- |
| **Gewichtskraft** | $F_G = m \cdot g$ | Zum Erdmittelpunkt; $g \approx 9.81\text{ m/s}^2$ (Ortsfaktor). |
| **Normalkraft** | $F_N$ (aus Kräftegleichgewicht $\perp$ Unterlage) | Senkrecht von der Unterlage weg; verhindert das Einsinken. Auf der schiefen Ebene (Neigung $\alpha$): $F_N = m g \cos\alpha$. |
| **Hangabtriebskraft** | $F_H = m g \sin\alpha$ | Parallel zur schiefen Ebene nach unten (Komponente von $F_G$). |
| **Haftreibungskraft** | $F_R \le F_{R,\max} = \mu_H \cdot F_N$ | Verhindert das Anfahren; passt sich der äusseren Kraft bis zum Maximum $\mu_H F_N$ an. |
| **Gleitreibungskraft** | $F_{R,G} = \mu_G \cdot F_N$ | Wirkt stets entgegen der aktuellen Bewegungsrichtung; es gilt fast immer $\mu_G < \mu_H$. |
| **Federkraft (Hooke)** | $F_{\text{Feder}} = -D \cdot \Delta s$ | Rückstellkraft proportional zur Auslenkung $\Delta s$; $D$ = Federkonstante [$\text{N/m}$]. |
| **Zentripetalkraft** | $F_z = m \cdot a_z = \frac{m v^2}{r} = m \omega^2 r$ | **Keine eigenständige Kraftart!** Sie ist die resultierende Kraft zum Kreismittelpunkt, aufgebracht durch Seil-, Haftreibungs-, Normal- oder Gravitationskraft. |

> [!warning] Häufige Prüfungsfehler in der Mechanik
> 1. **Zentripetalkraft doppelt einzeichnen:** Im Freikörperbild (Inertialsystem) wird $F_z$ *nicht* als zusätzliche Kraft eingezeichnet, sondern ist die Summe der realen Kräfte in radialer Richtung ($\sum F_{\text{radial}} = m v^2 / r$).
> 2. **Haftreibung einfach gleich $\mu_H F_N$ setzen:** Wenn ein Klotz auf einer schiefen Ebene ruht, ist $F_R = F_H = mg\sin\alpha$ (nicht automatisch $\mu_H F_N$!). $\mu_H F_N$ ist nur der *Grenzwert* beim gerade noch nicht Rutschen ($\tan\alpha_{\text{krit}} = \mu_H$).
> 3. **Sinus und Cosinus an der schiefen Ebene verwechseln:** Prüfe den Grenzfall $\alpha \to 0^\circ$ (Ebene flach): Dann muss $F_H = 0$ ($\sin 0^\circ = 0$) und $F_N = mg$ ($\cos 0^\circ = 1$) sein!
> 4. **Masse vs. Gewicht:** Masse $m$ [$\text{kg}$] ist ortsunabhängig (Trägheit), Gewichtskraft $F_G = mg$ [$\text{N}$] hängt vom Himmelskörper ab.

---

## 4. Gravitation und Keplersche Gesetze

Zwei punktförmige (oder kugelsymmetrische) Massen $m_1$ und $m_2$ im Abstand $r$ ihrer Mittelpunkte ziehen sich gegenseitig an:

> [!info] Newtonsches Gravitationsgesetz
> $$F_G = G \cdot \frac{m_1 \cdot m_2}{r^2}$$
> mit der universellen Gravitationskonstanten $G = 6.674 \cdot 10^{-11}\text{ m}^3/(\text{kg}\cdot\text{s}^2)$ (oder $\text{N}\cdot\text{m}^2/\text{kg}^2$).

**Ortsfaktor an der Oberfläche eines Planeten** (Radius $R$, Masse $M$):
Aus $m \cdot g = G \frac{M \cdot m}{R^2}$ folgt $g = G \frac{M}{R^2}$. In der Höhe $h$ über der Oberfläche beträgt der Abstand $r = R + h$.

**Kreisförmige Satellitenbahn:** Hier liefert die Gravitationskraft die Zentripetalkraft:
$$F_{\text{Grav}} = F_z \implies G \frac{M \cdot m}{r^2} = \frac{m v^2}{r} \implies v_{\text{Kreis}} = \sqrt{\frac{G M}{r}}$$
Dies ist die **1. kosmische Geschwindigkeit** (für $r \approx R_{\text{Erde}}$ gilt $v_1 \approx 7.9\text{ km/s}$). Je weiter ein Satellit entfernt ist, desto *langsamer* umkreist er den Planeten!

### Die drei Keplerschen Gesetze
1. **Ellipsengesetz:** Planeten bewegen sich auf elliptischen Bahnen, in deren einem Brennpunkt die Sonne steht.
2. **Flächengesetz:** Der Fahrstrahl (Verbindungslinie Sonne–Planet) überstreicht in gleichen Zeiten gleiche Flächen. *Folge:* Im Perihel (sonnennächster Punkt) ist der Planet schneller als im Aphel (sonnenfernster Punkt) – physikalisch eine Folge der Drehimpulserhaltung.
3. **Harmonisches Gesetz:** Die Quadrate der Umlaufzeiten $T_1, T_2$ zweier Planeten (oder Satelliten) um denselben Zentralkörper verhalten sich wie die Kuben der grossen Halbachsen $a_1, a_2$ (bei Kreisbahnen: Radien $r_1, r_2$):
   $$\frac{T_1^2}{T_2^2} = \frac{a_1^3}{a_2^3} \qquad \text{bzw.} \qquad \frac{T^2}{r^3} = \frac{4\pi^2}{G \cdot M} = \text{konst.}$$
   *Beweis für Kreisbahnen:* Setzt man $v = \frac{2\pi r}{T}$ in $G\frac{Mm}{r^2} = \frac{mv^2}{r}$ ein, folgt sofort $\frac{T^2}{r^3} = \frac{4\pi^2}{GM}$. Damit lässt sich die Masse $M$ eines Zentralgestirns allein aus Bahnradius und Umlaufzeit eines Begleiters bestimmen!

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Schiefer Wurf über ein Hindernis
> Ein Kugelstösser stösst eine Kugel aus der Höhe $y_0 = 2.0\text{ m}$ mit $v_0 = 13.5\text{ m/s}$ unter dem Winkel $\alpha = 40^\circ$ ab.
> a) Nach welcher Zeit und in welcher horizontalen Entfernung trifft die Kugel auf den Boden ($y = 0$)?
> b) Mit welchem Geschwindigkeitsbetrag schlägt sie auf?
>
> **Lösung:**
> **a) Komponentenzerlegung:**
> $v_{0x} = 13.5 \cdot \cos(40^\circ) \approx 10.34\text{ m/s}$, $v_{0y} = 13.5 \cdot \sin(40^\circ) \approx 8.68\text{ m/s}$.
> Bodenkontakt bedeutet $y(t) = 0$:
> $$0 = 2.0 + 8.68 t - \frac{1}{2}(9.81) t^2 \implies 4.905 t^2 - 8.68 t - 2.0 = 0$$
> Mit der Mitternachtsformel:
> $$t = \frac{8.68 \pm \sqrt{8.68^2 - 4(4.905)(-2.0)}}{2 \cdot 4.905} = \frac{8.68 \pm \sqrt{75.34 + 39.24}}{9.81} = \frac{8.68 \pm 10.70}{9.81}$$
> Da $t > 0$ sein muss, folgt $t_{\text{Flug}} = \frac{19.38}{9.81} \approx \underline{\underline{1.98\text{ s}}}$.
> Wurfweite: $x(1.98) = v_{0x} \cdot t_{\text{Flug}} = 10.34 \cdot 1.976 \approx \underline{\underline{20.4\text{ m}}}$.
>
> **b) Aufprallgeschwindigkeit:**
> $v_x = v_{0x} = 10.34\text{ m/s}$ (konstant).
> $v_y = v_{0y} - g t = 8.68 - 9.81 \cdot 1.976 \approx -10.70\text{ m/s}$.
> Betrag: $v = \sqrt{v_x^2 + v_y^2} = \sqrt{10.34^2 + (-10.70)^2} = \sqrt{106.9 + 114.5} \approx \underline{\underline{14.9\text{ m/s}}}$.
> *(Kontrolle über Energieerhaltung: $v = \sqrt{v_0^2 + 2 g y_0} = \sqrt{13.5^2 + 2 \cdot 9.81 \cdot 2.0} = \sqrt{221.49} \approx 14.9\text{ m/s}$. Passt exakt!)*

> [!example] Musterbeispiel 2: Gekoppeltes System an der schiefen Ebene mit Reibung
> Eine Kiste $m_1 = 10\text{ kg}$ liegt auf einer um $\alpha = 30^\circ$ geneigten Ebene (Gleitreibungszahl $\mu_G = 0.20$). Sie ist über ein masseloses Seil und eine reibungsfreie Umlenkrolle am oberen Ende mit einer frei hängenden Masse $m_2 = 8.0\text{ kg}$ verbunden. Berechne die Beschleunigung $a$ des Systems und die Seilkraft $F_S$.
>
> **Lösung:**
> **1. Bewegungsrichtung prüfen:**
> $F_{G2} = m_2 g = 8.0 \cdot 9.81 = 78.48\text{ N}$.
> Hangabtriebskraft von $m_1$: $F_{H1} = m_1 g \sin(30^\circ) = 10 \cdot 9.81 \cdot 0.5 = 49.05\text{ N}$.
> Normalkraft von $m_1$: $F_{N1} = m_1 g \cos(30^\circ) = 10 \cdot 9.81 \cdot 0.866 = 84.96\text{ N}$.
> Gleitreibung: $F_{R,G} = \mu_G F_{N1} = 0.20 \cdot 84.96 = 16.99\text{ N}$.
> Da $F_{G2} = 78.48\text{ N} > F_{H1} + F_{R,G} = 66.04\text{ N}$, wird $m_1$ **nach oben** gezogen und $m_2$ sinkt nach unten.
>
> **2. Newton II für beide Körper (positiv in Bewegungsrichtung):**
> - Für $m_2$: $F_{G2} - F_S = m_2 \cdot a$
> - Für $m_1$: $F_S - F_{H1} - F_{R,G} = m_1 \cdot a$
>
> **3. Addition der Gleichungen** (eliminiert die innere Kraft $F_S$):
> $$F_{G2} - F_{H1} - F_{R,G} = (m_1 + m_2) \cdot a$$
> $$a = \frac{78.48 - 49.05 - 16.99}{10 + 8.0} = \frac{12.44}{18.0} \approx \underline{\underline{0.69\text{ m/s}^2}}$$
>
> **4. Seilkraft aus Gleichung für $m_2$:**
> $$F_S = m_2 (g - a) = 8.0 \cdot (9.81 - 0.691) \approx \underline{\underline{73.0\text{ N}}}$$

> [!example] Musterbeispiel 3: Geostationärer Satellit
> In welcher Höhe $h$ über der Erdoberfläche ($R_E = 6.371 \cdot 10^6\text{ m}$, $M_E = 5.972 \cdot 10^{24}\text{ kg}$) muss ein geostationärer Satellit kreisen? (Umlaufzeit $T = 23\text{ h } 56\text{ min} \approx 86164\text{ s}$, siderischer Tag).
>
> **Lösung:**
> Aus dem 3. Keplerschen Gesetz (bzw. $F_{\text{Grav}} = F_z$) folgt:
> $$\frac{T^2}{r^3} = \frac{4\pi^2}{G M_E} \implies r = \sqrt[3]{\frac{G M_E T^2}{4\pi^2}}$$
> Einsetzen:
> $$r = \sqrt[3]{\frac{6.674 \cdot 10^{-11} \cdot 5.972 \cdot 10^{24} \cdot (86164)^2}{4\pi^2}} = \sqrt[3]{\frac{2.959 \cdot 10^{24}}{39.478}} = \sqrt[3]{7.495 \cdot 10^{22}} \approx 4.216 \cdot 10^7\text{ m}$$
> Höhe über Erdoberfläche:
> $$h = r - R_E = 42\,160\text{ km} - 6\,371\text{ km} \approx \underline{\underline{35\,790\text{ km}}}$$

---

## Übungsaufgaben

> [!question] Aufgabe 1: Überhol- und Bremsmanöver
> Ein PKW fährt mit $v_0 = 108\text{ km/h}$ auf der Autobahn. Plötzlich erkennt die Fahrerin in $110\text{ m}$ Entfernung ein stehendes Stauende. Ihre Reaktionszeit beträgt $t_R = 0.80\text{ s}$, die maximale Bremsverzögerung $a_B = -6.0\text{ m/s}^2$.
> a) Kommt der PKW rechtzeitig zum Stehen?
> b) Mit welcher Geschwindigkeit würde er aufprallen, falls er nicht rechtzeitig stoppt?

> [!success]- Lösung anzeigen
> **a) Anhalteweg berechnen:**
> Umrechnung: $v_0 = \frac{108}{3.6} = 30.0\text{ m/s}$.
> Reaktionsweg: $s_R = v_0 \cdot t_R = 30.0 \cdot 0.80 = 24.0\text{ m}$.
> Bremsweg aus $0^2 - v_0^2 = 2 a_B s_B$:
> $$s_B = \frac{-v_0^2}{2 a_B} = \frac{-30.0^2}{2 \cdot (-6.0)} = \frac{900}{12.0} = 75.0\text{ m}$$
> Gesamter Anhalteweg: $s_{\text{ges}} = s_R + s_B = 24.0 + 75.0 = \underline{\underline{99.0\text{ m}}} < 110\text{ m}$.
> **Antwort:** Ja, der PKW kommt $11.0\text{ m}$ vor dem Stauende zum Stehen.
> **b)** Entfällt, da $s_{\text{ges}} < 110\text{ m}$ ($v_{\text{Aufprall}} = 0\text{ m/s}$).

> [!question] Aufgabe 2: Waagrechter Wurf von einer Klippe
> Ein Stein wird von einer $h = 45\text{ m}$ hohen Klippe waagrecht ins Meer geworfen und trifft $60\text{ m}$ vom Fuss der Klippe entfernt auf dem Wasser auf.
> a) Berechne die Abwurfgeschwindigkeit $v_0$.
> b) Unter welchem Winkel $\beta$ zur Wasseroberfläche taucht der Stein ein?

> [!success]- Lösung anzeigen
> **a) Fallzeit und $v_0$:**
> $h = \frac{1}{2}g t^2 \implies t = \sqrt{\frac{2h}{g}} = \sqrt{\frac{90}{9.81}} \approx 3.03\text{ s}$.
> Da $x = v_0 \cdot t$: $v_0 = \frac{60}{3.029} \approx \underline{\underline{19.8\text{ m/s}}}$.
> **b) Eintauchwinkel:**
> $v_x = 19.81\text{ m/s}$, $v_y = -g t = -9.81 \cdot 3.029 \approx -29.71\text{ m/s}$.
> $\tan\beta = \frac{|v_y|}{v_x} = \frac{29.71}{19.81} = 1.50 \implies \beta = \arctan(1.50) \approx \underline{\underline{56.3^\circ}}$.

> [!question] Aufgabe 3: Kurvenfahrt ohne Überhöhung
> Ein Auto ($m = 1400\text{ kg}$) durchfährt eine ebene Kurve mit Radius $r = 80\text{ m}$. Die Haftreibungszahl zwischen Reifen und trockenem Asphalt beträgt $\mu_H = 0.75$.
> a) Welche maximale Geschwindigkeit $v_{\max}$ ist möglich, ohne dass das Auto aus der Kurve trägt?
> b) Wie ändert sich $v_{\max}$, wenn das Auto doppelt so schwer beladen wäre?

> [!success]- Lösung anzeigen
> **a) Kräftegleichgewicht:**
> Die maximale Haftreibungskraft liefert die Zentripetalkraft:
> $$F_{R,\max} = F_z \implies \mu_H \cdot m g = \frac{m v_{\max}^2}{r}$$
> Die Masse $m$ kürzt sich heraus!
> $$v_{\max} = \sqrt{\mu_H g r} = \sqrt{0.75 \cdot 9.81 \cdot 80} = \sqrt{588.6} \approx 24.26\text{ m/s} \approx \underline{\underline{87.3\text{ km/h}}}$$
> **b)** Da sich $m$ herauskürzt, bleibt $v_{\max}$ **unverändert** (solange $\mu_H$ konstant bleibt).

> [!question] Aufgabe 4: Überhöhte Kurve (Steilkurve)
> Eine Strassenkurve mit Radius $r = 120\text{ m}$ soll so um den Winkel $\alpha$ nach innen geneigt werden, dass Fahrzeuge bei $v = 72\text{ km/h}$ auch bei spiegelglatter Fahrbahn ($\mu_H = 0$) nicht abrutschen. Berechne $\alpha$.

> [!success]- Lösung anzeigen
> Ohne Reibung wirken nur $F_G$ (senkrecht nach unten) und $F_N$ (senkrecht zur geneigten Fahrbahn).
> Vertikal (Gleichgewicht): $F_N \cos\alpha = m g$.
> Horizontal (Zentripetalkraft): $F_N \sin\alpha = \frac{m v^2}{r}$.
> Division der zweiten durch die erste Gleichung:
> $$\tan\alpha = \frac{v^2}{g r}$$
> Mit $v = \frac{72}{3.6} = 20\text{ m/s}$:
> $$\tan\alpha = \frac{20^2}{9.81 \cdot 120} = \frac{400}{1177.2} \approx 0.3398 \implies \alpha = \arctan(0.3398) \approx \underline{\underline{18.8^\circ}}$$

> [!question] Aufgabe 5: Jupitermond Io & Masse des Jupiters
> Der Jupitermond Io umkreist Jupiter in $T = 1.769\text{ Tagen}$ auf einer nahezu kreisförmigen Bahn mit Radius $r = 4.217 \cdot 10^8\text{ m}$. Berechne daraus die Masse $M_J$ des Jupiters.

> [!success]- Lösung anzeigen
> Umrechnung: $T = 1.769 \cdot 86400\text{ s} = 1.5284 \cdot 10^5\text{ s}$.
> Aus $\frac{T^2}{r^3} = \frac{4\pi^2}{G M_J}$ folgt:
> $$M_J = \frac{4\pi^2 r^3}{G T^2} = \frac{4\pi^2 \cdot (4.217 \cdot 10^8)^3}{6.674 \cdot 10^{-11} \cdot (1.5284 \cdot 10^5)^2} = \frac{2.960 \cdot 10^{27}}{1.559 \cdot 10^0} \approx \underline{\underline{1.90 \cdot 10^{27}\text{ kg}}}$$
> *(Literaturwert: $1.898 \cdot 10^{27}\text{ kg}$ – passt hervorragend!)*

---

## Active Recall (Selbsttest)

#flashcards

**Was entspricht im $t$-$v$-Diagramm der Steigung und was der Fläche unter der Kurve?** :: Die Steigung entspricht der Momentanbeschleunigung $a(t)$, die vorzeichenbehaftete Fläche entspricht der zurückgelegten Wegänderung $\Delta s$.
**Ein Körper wird senkrecht nach oben geworfen. Wie gross sind Geschwindigkeit und Beschleunigung exakt im höchsten Punkt?** :: $v = 0\text{ m/s}$, aber die Beschleunigung ist **nicht** null, sondern weiterhin $a = -g = -9.81\text{ m/s}^2$ nach unten!
**Warum heben sich Aktionskraft und Reaktionskraft (Newton III) nicht gegenseitig auf?** :: Weil sie stets an *zwei verschiedenen Körpern* angreifen. Für die Beschleunigung eines Körpers zählen nur die Kräfte, die *auf ihn selbst* wirken.
**Wie hängen Haftreibungszahl $\mu_H$ und kritischer Neigungswinkel $\alpha_{\text{krit}}$ auf einer schiefen Ebene zusammen?** :: Im Grenzfall gilt $F_H = F_{R,\max} \implies mg\sin\alpha_{\text{krit}} = \mu_H mg\cos\alpha_{\text{krit}} \implies \mu_H = \tan\alpha_{\text{krit}}$.
**Wie verändert sich die Zentripetalbeschleunigung $a_z$, wenn die Bahngeschwindigkeit verdoppelt und der Radius halbiert wird?** :: Aus $a_z = v^2 / r$ folgt $a_z' = (2v)^2 / (r/2) = 8 \cdot a_z$ (sie verachtfacht sich).
**Warum schweben Astronaut:innen in der ISS (ca. $400\text{ km}$ Höhe), obwohl die Erdanziehung dort noch fast $90\%$ der Oberflächenkraft beträgt?** :: Weil die ISS samt Besatzung sich im permanenten **freien Fall** um die Erde befindet (Gravitationskraft = Zentripetalkraft); es fehlt die stützende Normalkraft.
**Wie lautet das 3. Keplersche Gesetz und welche Voraussetzung gilt für die Konstante $T^2/a^3$?** :: $T_1^2 / T_2^2 = a_1^3 / a_2^3$. Die Konstante $4\pi^2/(GM)$ ist nur für Körper gleich, die **denselben Zentralkörper** (Masse $M$) umkreisen.
**Wovon hängt der relative Fehler eines Produkts $z = x \cdot y$ bei der Grösstfehlerabschätzung ab?** :: Er ist gleich der Summe der relativen Einzelfehler: $\Delta z / z = \Delta x / x + \Delta y / y$.

---

## Vernetzungen

- **Physik intern:** [[02_Arbeit_Energie_Impuls_und_Drehbewegung]] (Energie- und Impulserhaltung als alternative Lösungsmethode zur Dynamik), [[04_Elektrostatik_und_Elektrischer_Strom]] (Analogie Gravitationsgesetz $\leftrightarrow$ Coulomb-Gesetz), [[06_Schwingungen_Wellen_und_Akustik]] (Hookesches Gesetz als Grundlage des Federpendels).
- **Mathematik:** [[03_Differentialrechnung_und_Kurvendiskussion]] (Ableitungen in der Kinematik), [[04_Integralrechnung_und_Flaechen]] (Weg als Integral der Geschwindigkeit), [[05_Vektorgeometrie_im_Raum]] (Kräfteaddition/-zerlegung), [[06_Trigonometrie_und_Geometrie]] (Wurf & schiefe Ebene).
- **Überblick:** [[00_MOC_Physik]] | [[04_Vernetzung_Interdisziplinaer]]
