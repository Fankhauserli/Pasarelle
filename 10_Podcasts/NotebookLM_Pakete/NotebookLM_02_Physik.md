# Physik (Passerelle 2027) – Komplettes NotebookLM-Quellenpaket

> Lade diese einzelne Datei auf `notebooklm.google.com` hoch und klicke auf **Audio Overview (Deutsch)** mit dem Prompt: *«Erkläre den Stoff spannend und locker im Stil von OverSimplified / The Science of Everything mit Fun Facts und Prüfungsfallen für einen Schweizer Passerelle-Kandidaten (Technische BM).»*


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

---

# 03 Thermodynamik und Wärmelehre

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP10_Physik_Mechanik_Thermo_und_Elektrizitaet|EP10: Mechanik, Thermodynamik & Induktion]]
> ![[EP10_Physik_Mechanik_Thermo_und_Elektrizitaet.mp3]]

> [!abstract] 🖼️ p-V-Diagramm (Zustandsänderungen) & Kondensator-Kurven
> ![[Grafik_Physik_Thermo_Kondensator.png]]

> **Navigation:** [[02_Arbeit_Energie_Impuls_und_Drehbewegung|⬅️ Kapitel 02]] | [[00_MOC_Physik|📚 MOC Physik]] | [[04_Elektrostatik_und_Elektrischer_Strom|Nächstes Kapitel ➡️]] | [[00_HOME_Passerelle_2027|🏠 Home]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Was du bereits beherrschst:** Temperaturskalen, Längen- und Volumenausdehnung, spezifische Wärmekapazität, Mischungsregel sowie einfache Anwendungen des idealen Gasgesetzes kennst du aus der TALS.
> **Was neu oder tiefer ist:** Die **kinetische Gastheorie** (mikroskopische Deutung von Druck und Temperatur), das systematische Rechnen mit den vier **Zustandsänderungen im $p$-$V$-Diagramm** (insbesondere **adiabatisch** und **isotherm** inkl. Volumenarbeit), der **1. und 2. Hauptsatz der Thermodynamik**, der Begriff der **Entropie** sowie **Carnot-Wirkungsgrad** und **Wärmepumpen-Leistungszahl**.

---

## Lernziele (SMK-Richtlinien)

- [ ] Celsius- und Kelvin-Skala sicher umrechnen und die thermische Längen- und Volumenausdehnung (inkl. Anomalie des Wassers) berechnen und erklären.
- [ ] Kalorimetrische Aufgaben mit Temperaturänderungen und Phasenübergängen (Schmelz- und Verdampfungswärme) lösen.
- [ ] Die drei Arten des Wärmetransports (Leitung, Konvektion, Strahlung) unterscheiden und quantitativ berechnen (Wärmeleitung, Stefan-Boltzmann-Gesetz).
- [ ] Das ideale Gasgesetz ($pV = nRT = Nk_BT$) und die Grundgleichung der kinetischen Gastheorie anwenden.
- [ ] Isobare, isochore, isotherme und adiabatische Zustandsänderungen im $p$-$V$-Diagramm zeichnen und Wärme $Q$, Arbeit $W$ sowie Änderung der inneren Energie $\Delta U$ bestimmen.
- [ ] Den 1. und 2. Hauptsatz der Thermodynamik formulieren, Entropie qualitativ deuten sowie den Carnot-Wirkungsgrad von Wärmekraftmaschinen und die Leistungszahl von Wärmepumpen berechnen.

---

## 1. Temperatur, Wärmeausdehnung und Kalorimetrie

### Temperaturskalen
Temperatur ist ein Mass für die **mittlere kinetische Energie der ungeordneten Teilchenbewegung** (Brownsche Molekularbewegung). Am **absoluten Nullpunkt** ($0\text{ K} = -273.15^\circ\text{C}$) kommt die klassische thermische Bewegung zum Stillstand.
$$T\text{ [K]} = \vartheta\text{ [}^\circ\text{C]} + 273.15 \qquad \text{und für Temperaturdifferenzen: } \Delta T = \Delta \vartheta$$

### Thermische Ausdehnung
Erwärmt man einen Körper, schwingen seine Atome stärker um ihre Gleichgewichtslage; da das Bindungspotential asymmetrisch ist, nimmt der mittlere Atomabstand zu:
- **Längenausdehnung (Festkörper):** $\Delta l = l_0 \cdot \alpha \cdot \Delta T \implies l = l_0(1 + \alpha \Delta T)$ ($\alpha$ = Längenausdehnungskoeffizient [$\text{K}^{-1}$]).
- **Volumenausdehnung (Festkörper & Flüssigkeiten):** $\Delta V = V_0 \cdot \gamma \cdot \Delta T \implies V = V_0(1 + \gamma \Delta T)$. Für isotrope Festkörper gilt näherungsweise $\gamma \approx 3\alpha$.

**Anomalie des Wassers:** Zwischen $0^\circ\text{C}$ und $4^\circ\text{C}$ zieht sich Wasser beim Erwärmen zusammen; bei **$4^\circ\text{C}$** besitzt es seine **höchste Dichte** ($\rho \approx 1000\text{ kg/m}^3$). Beim Gefrieren vergrössert sich das Volumen sprunghaft um ca. $9\%$ (offene Kristallstruktur durch Wasserstoffbrücken). *Ökologische Folge:* Seen frieren von oben nach unten zu; am Seegrund herrschen im Winter etwa $4^\circ\text{C}$, sodass Fische überleben können.

### Wärmemenge, Mischungsregel und Phasenübergänge
**Wärme $Q$** [$\text{J}$] ist die Prozessgrösse der über eine Systemgrenze transportierten thermischen Energie.

> [!info] Grundgleichungen der Kalorimetrie
> - **Temperaturänderung (ohne Phasenwechsel):**
>   $$Q = m \cdot c \cdot \Delta T$$
>   mit spezifischer Wärmekapazität $c$ [$\text{J/(kg}\cdot\text{K)}$] (Wasser: $c_W = 4186\text{ J/(kg}\cdot\text{K)}$).
> - **Schmelzen / Erstarren** (bei konstanter Schmelztemperatur $T_S$):
>   $$Q_S = m \cdot L_S \quad \text{(Wasser/Eis: } L_S = 334\text{ kJ/kg)}$$
> - **Verdampfen / Kondensieren** (bei konstanter Siedetemperatur $T_V$):
>   $$Q_V = m \cdot L_V \quad \text{(Wasser bei } 100^\circ\text{C: } L_V = 2257\text{ kJ/kg)}$$
> - **Richmannsche Mischungsregel** (abgeschlossenes Kalorimeter):
>   $$Q_{\text{abgegeben}} + Q_{\text{aufgenommen}} = 0 \quad \text{bzw.} \quad |Q_{\text{ab}}| = |Q_{\text{auf}}|$$

*Wichtig:* Während eines Phasenübergangs bleibt die Temperatur trotz weiterer Wärmezufuhr **konstant**, da die gesamte zugeführte Energie zum Aufbrechen zwischenmolekularer Bindungen (potentielle Energie der Teilchen) verbraucht wird!

---

## 2. Wärmetransport (Leitung, Konvektion, Strahlung)

| Mechanismus | Physikalisches Prinzip | Medium nötig? | Formel / Gesetz |
| :--- | :--- | :---: | :--- |
| **Wärmeleitung** | Energieübertrag durch Stösse benachbarter Teilchen / freie Elektronen (Metalle leiten gut!) | Ja (v. a. Festkörper) | Wärmestrom $\dot{Q} = \frac{\Delta Q}{\Delta t} = \lambda \cdot \frac{A}{d} \cdot \Delta T$ ($\lambda$: Wärmeleitfähigkeit [$\text{W/(m}\cdot\text{K)}$]) |
| **Konvektion** | Wärmetransport durch makroskopische Strömung erwärmter Materie (Dichteunterschiede) | Ja (Fluide: Gase, Flüssigkeiten) | Heizkörperluft, Golfstrom, Thermik in der Atmosphäre |
| **Wärmestrahlung** | Emission elektromagnetischer Wellen (v. a. Infrarot); funktioniert im Vakuum! | **Nein** | **Stefan-Boltzmann-Gesetz:** $P = \varepsilon \cdot \sigma \cdot A \cdot T^4$ ($\sigma = 5.67 \cdot 10^{-8}\text{ W/(m}^2\text{K}^4)$) |

---

## 3. Kinetische Gastheorie und ideales Gasgesetz

Ein **ideales Gas** besteht aus punktförmigen Teilchen (kein Eigenvolumen), die keine Anziehungskräfte aufeinander ausüben und vollkommen elastisch miteinander und mit den Gefässwänden stossen. Reale Gase verhalten sich bei **niedrigem Druck** und **hoher Temperatur** (weit weg vom Verflüssigungspunkt) annähernd ideal.

> [!info] Zustandsgleichung des idealen Gases
> $$p \cdot V = n \cdot R \cdot T = N \cdot k_B \cdot T$$
> - $p$: Druck [$\text{Pa}$], $V$: Volumen [$\text{m}^3$], $T$: absolute Temperatur [$\text{K}$] (niemals $^\circ\text{C}$!)
> - $n = \frac{m}{M} = \frac{N}{N_A}$: Stoffmenge [$\text{mol}$], $N$: Teilchenzahl
> - $R = 8.314\text{ J/(mol}\cdot\text{K)}$ (universelle Gaskonstante), $k_B = \frac{R}{N_A} = 1.381 \cdot 10^{-23}\text{ J/K}$ (Boltzmann-Konstante)
> - Für eine konstante Gasmenge ($n = \text{konst.}$) gilt: $\frac{p_1 V_1}{T_1} = \frac{p_2 V_2}{T_2}$

### Kinetische Gastheorie (Verbindung Mikro- $\leftrightarrow$ Makrowelt)
Der Gasdruck entsteht durch unzählige elastische Stösse der Moleküle gegen die Behälterwand:
$$p \cdot V = \frac{1}{3} N m \overline{v^2} \implies \overline{E_{\text{kin,trans}}} = \frac{1}{2} m \overline{v^2} = \frac{3}{2} k_B T$$
Die mittlere quadratische Teilchengeschwindigkeit beträgt somit $v_{\text{rms}} = \sqrt{\overline{v^2}} = \sqrt{\frac{3 k_B T}{m}} = \sqrt{\frac{3 R T}{M}}$. Leichte Gase (wie $\text{H}_2$, $\text{He}$) bewegen sich bei gleicher Temperatur deutlich schneller als schwere Gase (wie $\text{CO}_2$).

**Innere Energie $U$ eines idealen Gases:** Nach dem Gleichverteilungssatz trägt jeder **Freiheitsgrad** $f$ pro Teilchen $\frac{1}{2} k_B T$ bei:
$$U = \frac{f}{2} N k_B T = \frac{f}{2} n R T$$
- Einatomiges Gas (z. B. $\text{He}$, $\text{Ar}$): $f = 3$ (nur Translation).
- Zweiatomiges Gas bei Raumtemperatur (z. B. $\text{N}_2$, $\text{O}_2$): $f = 5$ (3 Translation + 2 Rotation).
- Mehratomiges Gas (z. B. $\text{H}_2\text{O}$, $\text{CO}_2$): $f = 6$.

---

## 4. Hauptsätze der Thermodynamik, Zustandsänderungen und Carnot

> [!info] 1. Hauptsatz der Thermodynamik (Energieerhaltung)
> Die Änderung der inneren Energie $\Delta U$ eines geschlossenen Systems ist gleich der Summe aus zugeführter Wärme $Q$ und am System verrichteter Arbeit $W$:
> $$\Delta U = Q + W$$
> **Vorzeichenkonvention (Ego-Perspektive des Systems):**
> - $Q > 0$: Wärme wird *zugeführt*; $Q < 0$: Wärme wird *abgegeben*.
> - $W > 0$: Arbeit wird *am* Gas verrichtet (Kompression, $\Delta V < 0$); $W < 0$: Gas verrichtet Arbeit (Expansion, $\Delta V > 0$).
> - **Volumenänderungsarbeit:** $W = -\int_{V_1}^{V_2} p(V)\,\mathrm{d}V$ (negative Fläche unter der Kurve im $p$-$V$-Diagramm!).

### Die vier speziellen Zustandsänderungen eines idealen Gases

| Zustandsänderung | Konstant | Gesetzesbeziehung | Innere Energie $\Delta U$ | Volumenarbeit $W$ | Wärme $Q = \Delta U - W$ |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Isochor** | $V = \text{konst.}$ | $\frac{p_1}{T_1} = \frac{p_2}{T_2}$ | $\Delta U = n C_V \Delta T$ | $W = 0$ | $Q = \Delta U = n C_V \Delta T$ |
| **Isobar** | $p = \text{konst.}$ | $\frac{V_1}{T_1} = \frac{V_2}{T_2}$ | $\Delta U = n C_V \Delta T$ | $W = -p \Delta V = -n R \Delta T$ | $Q = n C_p \Delta T$ (mit $C_p = C_V + R$) |
| **Isotherm** | $T = \text{konst.}$ | $p_1 V_1 = p_2 V_2$ (Boyle-Mariotte) | $\Delta U = 0$ | $W = -n R T \ln\left(\frac{V_2}{V_1}\right)$ | $Q = -W = n R T \ln\left(\frac{V_2}{V_1}\right)$ |
| **Adiabatisch** | $Q = 0$ | $p V^\kappa = \text{konst.}$, $T V^{\kappa - 1} = \text{konst.}$ | $\Delta U = W = n C_V \Delta T$ | $W = \Delta U$ | $Q = 0$ |

Dabei ist $\kappa = \frac{C_p}{C_V} = \frac{f+2}{f}$ der **Adiabatenexponent** (einatomig: $\kappa = \frac{5}{3} \approx 1.67$; zweiatomig/Luft: $\kappa = \frac{7}{5} = 1.40$). Im $p$-$V$-Diagramm verläuft eine Adiabate stets **steiler** als eine Isotherme!

### 2. Hauptsatz der Thermodynamik und Entropie
Der 1. Hauptsatz verbietet nicht, dass Wärme von selbst von kalt nach warm fliesst oder dass ein Schiff das Meer abkühlt, um seinen Motor anzutreiben. Dies schliesst erst der **2. Hauptsatz** aus:

> [!info] 2. Hauptsatz der Thermodynamik
> - **Clausius-Formulierung:** Wärme geht von selbst (ohne äussere Arbeitszufuhr) stets nur vom wärmeren zum kälteren Körper über.
> - **Kelvin-Planck-Formulierung:** Es gibt keine periodisch arbeitende Maschine, die Wärme aus einem einzigen Reservoir vollständig in mechanische Arbeit umwandelt (kein *Perpetuum mobile 2. Art*).
> - **Entropie-Formulierung:** In einem abgeschlossenen System nimmt die **Entropie** $S$ [$\text{J/K}$] bei jedem realen (irreversiblen) Prozess zu und bleibt nur bei idealisierten reversiblen Prozessen konstant:
>   $$\Delta S_{\text{ges}} \ge 0 \qquad \text{mit } \Delta S = \frac{Q_{\text{rev}}}{T}$$
>   Mikroskopisch (Boltzmann: $S = k_B \ln \Omega$) ist Entropie ein Mass für die Anzahl realisierbarer Mikrozustände (oft anschaulich als «Unordnung» oder Energieentwertung beschrieben).

### Wärmekraftmaschinen (WKM) und Wärmepumpen (WP)

```mermaid
flowchart LR
    subgraph WKM["Wärmekraftmaschine (z.B. Motor, Kraftwerk)"]
        TH1["Warmes Reservoir (T_H)"] -->|"Q_zu"| M1["Kreisprozess"]
        M1 -->|"Nutzarbeit |W| = Q_zu - |Q_ab|"| NUTZ1["Mechanische Arbeit"]
        M1 -->|"Abwärme |Q_ab|"| TC1["Kaltes Reservoir (T_C)"]
    end
    subgraph WP["Wärmepumpe (z.B. Gebäudeheizung)"]
        TC2["Umgebung (T_C)"] -->|"Q_auf"| M2["Kreisprozess"]
        ARB2["Elektr. Arbeit W_el"] --> M2
        M2 -->|"Heizwärme |Q_ab| = Q_auf + W_el"| TH2["Wohnraum (T_H)"]
    end
```

Der maximal theoretisch erreichbare Wirkungsgrad einer Wärmekraftmaschine zwischen $T_H$ (heiss, in Kelvin!) und $T_C$ (kalt, in Kelvin!) wird vom idealen **Carnot-Kreisprozess** (2 Isothermen + 2 Adiabaten) erreicht:
- **Wärmekraftmaschine (Wirkungsgrad $\eta$):**
  $$\eta = \frac{|W_{\text{nutz}}|}{Q_{\text{zu}}} = 1 - \frac{|Q_{\text{ab}}|}{Q_{\text{zu}}} \le \eta_{\text{Carnot}} = 1 - \frac{T_C}{T_H}$$
- **Wärmepumpe (Leistungszahl $\varepsilon_{\text{WP}}$ oder COP):**
  $$\varepsilon_{\text{WP}} = \frac{|Q_{\text{Heiz}}|}{W_{\text{el}}} \le \varepsilon_{\text{Carnot,WP}} = \frac{T_H}{T_H - T_C}$$
  *(Bemerkenswert: $\varepsilon_{\text{WP}} > 1$ ist kein Widerspruch zum 1. Hauptsatz, da die Wärmepumpe kostenlose Umweltwärme «hochpumpt»!)*

> [!warning] Häufige Prüfungsfehler in der Thermodynamik
> 1. **Celsius statt Kelvin einsetzen:** Im idealen Gasgesetz ($pV=nRT$), bei Stefan-Boltzmann ($T^4$) und beim Carnot-Wirkungsgrad ($1 - T_C/T_H$) **muss** $T$ zwingend in Kelvin stehen! Nur bei Differenzen $\Delta T$ (z. B. $Q=mc\Delta T$) sind $^\circ\text{C}$ und $\text{K}$ identisch.
> 2. **Phasenübergänge vergessen:** Wenn Eis von $-10^\circ\text{C}$ auf Wasser von $+20^\circ\text{C}$ erwärmt wird, braucht es **drei** Terme: Eis erwärmen ($c_{\text{Eis}}$) + Eis schmelzen ($L_S$) + Wasser erwärmen ($c_{\text{Wasser}}$)!
> 3. **Vorzeichen von $W$ im 1. Hauptsatz:** Achte konsequent auf die Definition: Bei $\Delta U = Q + W$ ist $W$ bei *Expansion* negativ ($W < 0$, das Gas leistet Arbeit nach aussen).

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Kalorimetrie mit Phasenübergang
> In ein isoliertes Gefäss mit $m_W = 0.50\text{ kg}$ Wasser von $\vartheta_W = 40^\circ\text{C}$ wird ein Eiswürfel der Masse $m_E = 0.15\text{ kg}$ und der Temperatur $\vartheta_E = -10^\circ\text{C}$ gegeben. Berechne die resultierende Mischtemperatur $\vartheta_M$.
> *(Stoffwerte: $c_W = 4186\text{ J/(kg}\cdot\text{K)}$, $c_E = 2100\text{ J/(kg}\cdot\text{K)}$, $L_S = 334\,000\text{ J/kg}$.)*
>
> **Lösung:**
> **1. Prüfen, ob das gesamte Eis schmilzt:**
> Maximal vom Wasser bis $0^\circ\text{C}$ abgebbare Energie:
> $Q_{W,\max} = m_W c_W (40 - 0) = 0.50 \cdot 4186 \cdot 40 = 83\,720\text{ J}$.
> Benötigte Energie, um das Eis auf $0^\circ\text{C}$ zu erwärmen und komplett zu schmelzen:
> $Q_{E,\text{ges}} = m_E c_E (0 - (-10)) + m_E L_S = 0.15 \cdot 2100 \cdot 10 + 0.15 \cdot 334\,000 = 3\,150 + 50\,100 = 53\,250\text{ J}$.
> Da $83\,720\text{ J} > 53\,250\text{ J}$, schmilzt das Eis vollständig und $\vartheta_M > 0^\circ\text{C}$.
>
> **2. Energiebilanz $|Q_{\text{ab}}| = |Q_{\text{auf}}|$:**
> $$m_W c_W (40 - \vartheta_M) = 53\,250\text{ J} + m_E c_W (\vartheta_M - 0)$$
> $$83\,720 - 2093\,\vartheta_M = 53\,250 + 627.9\,\vartheta_M$$
> $$30\,470 = 2720.9\,\vartheta_M \implies \vartheta_M \approx \underline{\underline{11.2^\circ\text{C}}}$$

> [!example] Musterbeispiel 2: Adiabatische Kompression im Dieselmotor
> Luft ($\kappa = 1.40$) wird im Zylinder eines Dieselmotors von $V_1 = 0.50\text{ L}$ bei $p_1 = 1.0\text{ bar}$ und $\vartheta_1 = 27^\circ\text{C}$ adiabatisch auf $V_2 = 0.025\text{ L}$ (Verdichtungsverhältnis $20:1$) komprimiert. Berechne Endtemperatur $\vartheta_2$ und Enddruck $p_2$.
>
> **Lösung:**
> $T_1 = 27 + 273.15 = 300.15\text{ K}$.
> **Endtemperatur** aus $T_1 V_1^{\kappa - 1} = T_2 V_2^{\kappa - 1}$:
> $$T_2 = T_1 \left(\frac{V_1}{V_2}\right)^{\kappa - 1} = 300.15 \cdot (20)^{0.40} = 300.15 \cdot 3.3145 \approx 994.8\text{ K} \implies \vartheta_2 \approx \underline{\underline{722^\circ\text{C}}}$$
> *(Genau deshalb entzündet sich der eingespritzte Diesel selbstständig ohne Zündkerze!)*
> **Enddruck** aus $p_1 V_1^\kappa = p_2 V_2^\kappa$:
> $$p_2 = p_1 \left(\frac{V_1}{V_2}\right)^\kappa = 1.0\text{ bar} \cdot (20)^{1.40} \approx \underline{\underline{66.3\text{ bar}}}$$

> [!example] Musterbeispiel 3: Carnot-Wärmepumpe für ein Einfamilienhaus
> Eine Wärmepumpe entzieht der Aussenluft ($\vartheta_C = -3^\circ\text{C}$) Wärme und heizt einen Warmwasserspeicher auf $\vartheta_H = 47^\circ\text{C}$. Sie erreicht $50\%$ der idealen Carnot-Leistungszahl. Wie viel elektrische Leistung $P_{\text{el}}$ wird benötigt, um eine Heizleistung von $\dot{Q}_{\text{Heiz}} = 10\text{ kW}$ bereitzustellen?
>
> **Lösung:**
> $T_C = 270.15\text{ K}$, $T_H = 320.15\text{ K}$, $\Delta T = 50\text{ K}$.
> Carnot-Leistungszahl: $\varepsilon_{\text{Carnot}} = \frac{T_H}{T_H - T_C} = \frac{320.15}{50} = 6.403$.
> Reale Leistungszahl: $\varepsilon_{\text{real}} = 0.50 \cdot 6.403 = 3.20$.
> Elektrische Leistung: $P_{\text{el}} = \frac{\dot{Q}_{\text{Heiz}}}{\varepsilon_{\text{real}}} = \frac{10\text{ kW}}{3.20} \approx \underline{\underline{3.12\text{ kW}}}$.

---

## Übungsaufgaben

> [!question] Aufgabe 1: Thermische Ausdehnung einer Eisenbahnschiene
> Eine Stahlschiene ($\alpha = 1.2 \cdot 10^{-5}\text{ K}^{-1}$) ist bei $10^\circ\text{C}$ genau $120\text{ m}$ lang. Um wie viele Zentimeter verlängert sie sich an einem heissen Sommertag bei $45^\circ\text{C}$?

> [!success]- Lösung anzeigen
> $\Delta T = 45 - 10 = 35\text{ K}$.
> $\Delta l = l_0 \cdot \alpha \cdot \Delta T = 120\text{ m} \cdot 1.2 \cdot 10^{-5}\text{ K}^{-1} \cdot 35\text{ K} = 0.0504\text{ m} = \underline{\underline{5.04\text{ cm}}}$.

> [!question] Aufgabe 2: Wärmeleitung durch eine Hauswand
> Eine Backsteinwand ($A = 20\text{ m}^2$, Dicke $d = 0.30\text{ m}$, $\lambda = 0.70\text{ W/(m}\cdot\text{K)}$) trennt einen Innenraum ($20^\circ\text{C}$) von der winterlichen Aussenluft ($-5^\circ\text{C}$).
> a) Wie gross ist der Wärmestrom $\dot{Q}$ durch die Wand?
> b) Wie viel Wärmeenergie (in $\text{kWh}$) geht innerhalb von 24 Stunden verloren?

> [!success]- Lösung anzeigen
> **a)** $\Delta T = 20 - (-5) = 25\text{ K}$.
> $\dot{Q} = \lambda \frac{A}{d} \Delta T = 0.70 \cdot \frac{20}{0.30} \cdot 25 \approx \underline{\underline{1167\text{ W} \approx 1.17\text{ kW}}}$.
> **b)** $Q = \dot{Q} \cdot t = 1.167\text{ kW} \cdot 24\text{ h} = \underline{\underline{28.0\text{ kWh}}}$.

> [!question] Aufgabe 3: Pressluftflasche & ideales Gasgesetz
> Eine Tauchflasche ($V = 12\text{ L}$) enthält Luft bei $p_1 = 200\text{ bar}$ und $\vartheta_1 = 20^\circ\text{C}$.
> a) Wie viele Mol Gas befinden sich in der Flasche?
> b) Welcher Druck herrscht in der Flasche, wenn sie in der Sonne auf $\vartheta_2 = 50^\circ\text{C}$ erwärmt wird?

> [!success]- Lösung anzeigen
> **a)** $p_1 = 200 \cdot 10^5\text{ Pa} = 2.0 \cdot 10^7\text{ Pa}$, $V = 0.012\text{ m}^3$, $T_1 = 293.15\text{ K}$.
> $$n = \frac{p_1 V}{R T_1} = \frac{2.0 \cdot 10^7 \cdot 0.012}{8.314 \cdot 293.15} \approx \underline{\underline{98.5\text{ mol}}}$$
> **b)** Isochore Erwärmung ($V = \text{konst.}$), $T_2 = 323.15\text{ K}$:
> $$p_2 = p_1 \frac{T_2}{T_1} = 200\text{ bar} \cdot \frac{323.15}{293.15} \approx \underline{\underline{220.5\text{ bar}}}$$

> [!question] Aufgabe 4: Isotherme Expansion
> $n = 2.0\text{ mol}$ eines idealen Gases expandieren isotherm bei $T = 300\text{ K}$ von $V_1 = 10\text{ L}$ auf $V_2 = 30\text{ L}$. Berechne $\Delta U$, die Volumenarbeit $W$ und die zugeführte Wärme $Q$.

> [!success]- Lösung anzeigen
> Da $T = \text{konst.}$, gilt für ein ideales Gas $\underline{\underline{\Delta U = 0\text{ J}}}$.
> Volumenarbeit:
> $$W = -n R T \ln\left(\frac{V_2}{V_1}\right) = -2.0 \cdot 8.314 \cdot 300 \cdot \ln(3) \approx \underline{\underline{-5.48\text{ kJ}}}$$
> (Das Gas leistet $5.48\text{ kJ}$ Arbeit nach aussen.)
> Aus dem 1. Hauptsatz ($\Delta U = Q + W = 0$):
> $$Q = -W = \underline{\underline{+5.48\text{ kJ}}}$$
> (Es muss exakt so viel Wärme zugeführt werden, wie das Gas an Arbeit leistet.)

> [!question] Aufgabe 5: Wirkungsgrad eines Dampfkraftwerks
> Ein Kernkraftwerk arbeitet mit einer Frischdampftemperatur von $\vartheta_H = 300^\circ\text{C}$ und gibt die Abwärme an einen Fluss bei $\vartheta_C = 20^\circ\text{C}$ ab.
> a) Berechne den maximal möglichen Carnot-Wirkungsgrad.
> b) Das Kraftwerk liefert $P_{\text{el}} = 1000\text{ MW}$ bei einem realen Wirkungsgrad von $\eta = 33\%$. Welche Wärmeleistung muss in den Fluss bzw. Kühlturm abgeführt werden?

> [!success]- Lösung anzeigen
> **a)** $T_H = 573.15\text{ K}$, $T_C = 293.15\text{ K}$.
> $\eta_{\text{Carnot}} = 1 - \frac{293.15}{573.15} = 1 - 0.5115 = \underline{\underline{48.9\%}}$.
> **b)** Zugeführte thermische Leistung: $\dot{Q}_{\text{zu}} = \frac{P_{\text{el}}}{\eta} = \frac{1000\text{ MW}}{0.33} \approx 3030\text{ MW}$.
> Abwärmeleistung: $\dot{Q}_{\text{ab}} = \dot{Q}_{\text{zu}} - P_{\text{el}} = 3030 - 1000 = \underline{\underline{2030\text{ MW}}}$.

---

## Active Recall (Selbsttest)

#flashcards

**Warum bleibt die Temperatur beim Kochen von Wasser konstant bei $100^\circ\text{C}$, obwohl der Herd ständig Energie zuführt?** :: Die zugeführte Wärmeenergie (Verdampfungswärme $L_V$) wird vollständig benötigt, um die Wasserstoffbrücken zwischen den Wassermolekülen aufzubrechen, nicht zur Erhöhung der mittleren kinetischen Energie.
**Wie hängen Längenausdehnungskoeffizient $\alpha$ und Volumenausdehnungskoeffizient $\gamma$ bei isotropen Festkörpern zusammen?** :: $\gamma \approx 3\alpha$.
**Warum verläuft eine Adiabate im $p$-$V$-Diagramm steiler als eine Isotherme?** :: Bei adiabatischer Expansion verrichtet das Gas Arbeit auf Kosten seiner inneren Energie ($Q=0 \implies \Delta U = W < 0$). Daher sinkt die Temperatur $T$, sodass der Druck $p$ stärker abfällt als bei konstanter Temperatur.
**Welches Gesetz beschreibt die abgestrahlte Leistung eines Körpers in Abhängigkeit von seiner absoluten Temperatur?** :: Das Stefan-Boltzmann-Gesetz: $P = \varepsilon \sigma A T^4$. Verdoppelt man die absolute Temperatur $T$, versechzehnfacht ($2^4$) sich die Strahlungsleistung.
**Warum ist die molare Wärmekapazität $C_p$ bei konstantem Druck grösser als $C_V$ bei konstantem Volumen?** :: Bei isobarer Erwärmung dehnt sich das Gas aus und leistet zusätzlich Volumenarbeit gegen den Aussendruck; diese Energie muss zusätzlich als Wärme zugeführt werden ($C_p = C_V + R$).
**Was besagt der 2. Hauptsatz der Thermodynamik für den Wirkungsgrad jeder Wärmekraftmaschine?** :: Kein realer Kreisprozess kann Wärme vollständig in Arbeit umwandeln ($\eta < 1$). Der maximale Wirkungsgrad ist durch den Carnot-Wirkungsgrad $\eta_C = 1 - T_C/T_H$ begrenzt.
**Warum kann eine Wärmepumpe aus $1\text{ kWh}$ Strom $3.5\text{ kWh}$ Heizwärme erzeugen, ohne den Energieerhaltungssatz zu verletzen?** :: Weil sie die fehlenden $2.5\text{ kWh}$ als Umweltwärme aus Luft, Boden oder Grundwasser aufnimmt und auf ein höheres Temperaturniveau «pumpt».

---

## Vernetzungen

- **Physik intern:** [[02_Arbeit_Energie_Impuls_und_Drehbewegung]] (Energieerhaltung, Druck), [[08_Atom_Kernphysik_und_Radioaktivitaet]] (Wärmekraftwerke / Kernkraftwerke).
- **Chemie:** [[04_Reaktionskinetik_Energetik_und_Gleichgewicht]] (Reaktionsenthalpie, Entropie, Gibbs-Energie).
- **Geografie & Geschichte:** [[02_Atmosphaere_Wetter_und_Klimazonen]] (adiabatische Abkühlung/Föhn, Strahlungshaushalt der Erde), [[03_Industrialisierung_und_Soziale_Frage]] (Dampfmaschine als historische Geburtsstunde der Thermodynamik).
- **Überblick:** [[00_MOC_Physik]] | [[04_Vernetzung_Interdisziplinaer]]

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

---

# 06 Schwingungen, Wellen und Akustik

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP11_Physik_Wellen_Optik_und_Kernphysik|EP11: Wellen, Optik & Kernphysik]]
> ![[EP11_Physik_Wellen_Optik_und_Kernphysik.mp3]]

> [!abstract] 🖼️ Visuelle Übersicht: Harmonische Schwingung & Resonanzkurve
> ![[Grafik_Physik_Induktion_Schwingung.png]]

> **Navigation:** [[05_Magnetismus_und_Elektromagnetische_Induktion|⬅️ Kapitel 05]] | [[00_MOC_Physik|📚 MOC Physik]] | [[07_Geometrische_und_Wellenoptik|Nächstes Kapitel ➡️]] | [[00_HOME_Passerelle_2027|🏠 Home]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Was du bereits beherrschst:** Grundbegriffe wie Frequenz, Periodendauer, Amplitude und Wellengeschwindigkeit ($c = \lambda f$) kennst du bereits.
> **Was neu oder tiefer ist:** Die **Differentialgleichung der harmonischen Schwingung** ($\ddot{y} = -\omega^2 y$), die vollständige Ableitungskette $y(t) \to v(t) \to a(t)$, **gedämpfte und erzwungene Schwingungen (Resonanz)**, **stehende Wellen** auf Saiten sowie offenen/gedeckten Pfeifen, **Schwebungen**, die logarithmische **Dezibel-Skala** und der **akustische Doppler-Effekt**.

---

## Lernziele (SMK-Richtlinien)

- [ ] Harmonische Schwingungen (Federpendel, Fadenpendel) durch Zeit-Ort-, Zeit-Geschwindigkeits- und Zeit-Beschleunigungsgesetze sowie Energieumwandlungen beschreiben.
- [ ] Gedämpfte und erzwungene Schwingungen sowie das Phänomen der Resonanz physikalisch erklären.
- [ ] Mechanische Transversal- und Longitudinalwellen unterscheiden, die Wellengleichung $c = \lambda f$ anwenden und Reflexion (festes vs. loses Ende) beschreiben.
- [ ] Stehende Wellen (Knoten, Bäuche, Grund- und Oberschwingungen) auf Saiten sowie in offenen und gedeckten Pfeifen berechnen.
- [ ] Interferenz (konstruktiv/destruktiv) und Schwebung ($f_S = |f_1 - f_2|$) erklären und anwenden.
- [ ] Schallintensität, Schalldruckpegel (Dezibel-Skala) und den Doppler-Effekt (bewegte Quelle / bewegter Empfänger) berechnen.

---

## 1. Harmonische Schwingungen

Eine **harmonische (sinusförmige) Schwingung** liegt immer dann vor, wenn die rücktreibende Kraft $F_{\text{rück}}$ proportional zur Auslenkung (Elongation) $y$ ist (**lineares Kraftgesetz**):
$$F_{\text{rück}} = -D \cdot y \implies m \ddot{y} = -D y \implies \ddot{y}(t) = -\omega^2 y(t) \quad \text{mit } \omega = \sqrt{\frac{D}{m}}$$

> [!info] Zeitgesetze der harmonischen Schwingung
> Mit der Amplitude $\hat{y}$ (maximale Auslenkung), der Kreisfrequenz $\omega = \frac{2\pi}{T} = 2\pi f$ und dem Startphasenwinkel $\varphi_0$ (hier $\varphi_0 = 0$) gilt durch wiederholtes Ableiten (vgl. [[03_Differentialrechnung_und_Kurvendiskussion]] und [[06_Trigonometrie_und_Geometrie]]):
> - **Elongation:** $y(t) = \hat{y} \cdot \sin(\omega t)$
> - **Geschwindigkeit:** $v(t) = \dot{y}(t) = \hat{y}\omega \cdot \cos(\omega t)$ mit $\hat{v} = \hat{y}\omega$ (maximal beim Nulldurchgang!)
> - **Beschleunigung:** $a(t) = \ddot{y}(t) = -\hat{y}\omega^2 \cdot \sin(\omega t) = -\omega^2 y(t)$ mit $\hat{a} = \hat{y}\omega^2$ (maximal an den Umkehrpunkten!)

### Wichtige harmonische Oszillatoren

| Oszillator | Periodendauer $T$ | Besonderheiten |
| :--- | :--- | :--- |
| **Federpendel** (Masse $m$, Federkonstante $D$) | $T = 2\pi \sqrt{\frac{m}{D}}$ | Unabhängig von der Amplitude $\hat{y}$ und von der Fallbeschleunigung $g$ (funktioniert auch in der Schwerelosigkeit!). |
| **Mathematisches Fadenpendel** (Länge $l$, kleine Winkel $\alpha \lesssim 10^\circ$) | $T = 2\pi \sqrt{\frac{l}{g}}$ | **Unabhängig von der Masse $m$** und (für kleine Winkel) unabhängig von der Amplitude! Abhängig vom Ortsfaktor $g$. |

**Energieumwandlung (ungedämpft):** Zu jedem Zeitpunkt ist die Gesamtenergie konstant:
$$E_{\text{ges}} = E_{\text{pot}}(t) + E_{\text{kin}}(t) = \frac{1}{2} D y^2 + \frac{1}{2} m v^2 = \frac{1}{2} D \hat{y}^2 = \frac{1}{2} m \hat{v}^2 = \text{konst.}$$

### Gedämpfte und erzwungene Schwingungen (Resonanz)
- **Gedämpfte Schwingung:** Durch Reibung/Luftwiderstand nimmt die Amplitude exponentiell ab: $y(t) = \hat{y}_0 e^{-\delta t} \sin(\omega t)$.
- **Erzwungene Schwingung & Resonanz:** Ein Oszillator (Eigenfrequenz $f_0$) wird periodisch von aussen mit Erregerfrequenz $f_E$ angeregt. Stimmt $f_E \approx f_0$, kommt es zur **Resonanz**: Die Energieübertragung ist maximal und die Amplitude steigt extrem stark an (gewünscht bei Musikinstrumenten/Radioempfang; gefährlich bei Brücken – *Tacoma-Narrows-Brücke 1940* – oder Maschinen).

---

## 2. Mechanische Wellen

Eine **Welle** ist eine sich räumlich ausbreitende Schwingung gekoppelter Oszillatoren. Sie transportiert **Energie und Impuls**, aber **keine Materie**!

- **Transversalwelle (Querwelle):** Teilchen schwingen *senkrecht* zur Ausbreitungsrichtung (z. B. Seilwelle, Wasserwelle, elektromagnetische Wellen/Licht).
- **Longitudinalwelle (Längswelle):** Teilchen schwingen *parallel* zur Ausbreitungsrichtung in Form von Verdichtungen und Verdünnungen (z. B. **Schall in Luft/Flüssigkeiten**).

> [!info] Grundgleichung der Wellenlehre & Wellenfunktion
> $$c = \lambda \cdot f = \frac{\lambda}{T}$$
> - $c$: Ausbreitungsgeschwindigkeit (Phasengeschwindigkeit) [$\text{m/s}$] – hängt **nur vom Medium** ab!
> - $\lambda$: Wellenlänge [$\text{m}$] (kleinster Abstand zweier Punkte gleicher Phase, z. B. Wellenberg zu Wellenberg).
> - $f$: Frequenz [$\text{Hz}$] – wird von der Quelle festgelegt und bleibt beim Medienwechsel konstant!
> - **Fortschreitende harmonische Welle** (in $+x$-Richtung): $y(x,t) = \hat{y} \cdot \sin\left(2\pi\left(\frac{t}{T} - \frac{x}{\lambda}\right)\right)$.

### Reflexion, Interferenz und stehende Wellen
- **Reflexion:** Am **festen Ende** erfährt die Welle einen **Phasensprung von $\pi$** ($\lambda/2$, Berg wird zu Tal); am **losen Ende** erfolgt die Reflexion *ohne* Phasensprung (Berg bleibt Berg).
- **Superpositionsprinzip & Interferenz:** Treffen zwei kohärente Wellen (gleiche Frequenz, konstante Phasenbeziehung) mit Gangunterschied $\Delta s$ aufeinander:
  - **Konstruktive Interferenz (Verstärkung):** $\Delta s = k \cdot \lambda$ ($k = 0, 1, 2, \dots$)
  - **Destruktive Interferenz (Auslöschung):** $\Delta s = \left(k + \frac{1}{2}\right) \cdot \lambda$ ($k = 0, 1, 2, \dots$)
- **Schwebung:** Überlagern sich zwei Wellen mit leicht unterschiedlichen Frequenzen $f_1 \approx f_2$, schwankt die Lautstärke periodisch mit der **Schwebungsfrequenz**:
  $$f_{\text{Schwebung}} = |f_1 - f_2|$$

### Stehende Wellen (Saiten und Pfeifen)
Überlagern sich eine hin- und eine rücklaufende Welle gleicher Frequenz und Amplitude, entsteht eine **stehende Welle** mit ortsfesten **Knoten** (K, Amplitude $0$) und **Bäuchen** (B, maximale Amplitude). Der Abstand zwischen zwei benachbarten Knoten (oder zwei Bäuchen) beträgt stets **$\frac{\lambda}{2}$**, zwischen Knoten und Bauch **$\frac{\lambda}{4}$**.

```mermaid
flowchart TD
    SW["Stehende Wellen (Länge L)"] --> SAITE["Saite / Offene Pfeife (beidseitig gleich)"]
    SW --> GED["Gedeckte Pfeife (ein Ende offen, ein Ende zu)"]
    SAITE --> S1["Bedingung: L = n · (λ/2) für n = 1, 2, 3, ..."]
    S1 --> S2["Frequenzen: f_n = n · (c / 2L) = n · f_1 (alle Obertöne)"]
    GED --> G1["Bedingung: L = (2k - 1) · (λ/4) für k = 1, 2, 3, ..."]
    G1 --> G2["Frequenzen: f_k = (2k - 1) · (c / 4L) (nur ungerade Vielfache!)"]
```

---

## 3. Akustik: Schall, Dezibel-Skala und Doppler-Effekt

- **Schallgeschwindigkeit $c$:** In Luft bei $20^\circ\text{C}$ ca. $c \approx 343\text{ m/s}$ (bei $0^\circ\text{C}$: $331\text{ m/s}$); in Wasser ca. $1480\text{ m/s}$; in Stahl ca. $5100\text{ m/s}$.
- **Hörbereich des Menschen:** ca. $20\text{ Hz}$ bis $20\,000\text{ Hz}$ ($< 20\text{ Hz}$ = Infraschall, $> 20\text{ kHz}$ = Ultraschall; vgl. [[06_Nervensystem_Sinnesorgane_und_Hormonsystem]]).
- **Schallintensität $I$** [$\text{W/m}^2$]: Bei einer punktförmigen Schallquelle mit Leistung $P$ verteilt sich die Energie auf eine Kugeloberfläche $4\pi r^2$:
  $$I = \frac{P}{4\pi r^2} \propto \frac{1}{r^2}$$

> [!info] Schallintensitätspegel (Dezibel-Skala)
> Da das menschliche Ohr Lautstärken **logarithmisch** wahrnimmt (Weber-Fechner-Gesetz), definiert man den Schallpegel $L$ in **Dezibel ($\text{dB}$)** bezüglich der Hörschwelle $I_0 = 10^{-12}\text{ W/m}^2$:
> $$L = 10 \cdot \log_{10}\left(\frac{I}{I_0}\right)\text{ dB}$$
> **Wichtige Merksätze:**
> - **Verdopplung der Intensität** (z. B. 2 statt 1 identische Maschine): $\Delta L = 10 \cdot \log_{10}(2) \approx \mathbf{+3\text{ dB}}$!
> - **Verzehnfachung der Intensität** (10 statt 1 Maschine): $\Delta L = \mathbf{+10\text{ dB}}$ (wird vom Ohr etwa als *doppelt so laut* empfunden).
> - **Verdopplung des Abstands** ($I \to I/4$): $\Delta L = 10 \cdot \log_{10}(1/4) \approx \mathbf{-6\text{ dB}}$.

### Akustischer Doppler-Effekt
Bewegen sich Schallquelle ($v_Q$) oder Empfänger ($v_E$) relativ zum Medium (Luft, Schallgeschwindigkeit $c$), nimmt der Empfänger eine verschobene Frequenz $f_E$ wahr:

> [!info] Doppler-Formel (Quelle $f_Q$, Schallgeschwindigkeit $c$)
> - **Bewegte Quelle** (ruhender Empfänger):
>   $$f_E = f_Q \cdot \frac{c}{c \mp v_Q} \quad \text{(Minus bei Annäherung } \to \text{höher; Plus bei Entfernung } \to \text{tiefer)}$$
> - **Bewegter Empfänger** (ruhende Quelle):
>   $$f_E = f_Q \cdot \frac{c \pm v_E}{c} \quad \text{(Plus bei Annäherung } \to \text{höher; Minus bei Entfernung } \to \text{tiefer)}$$
> *Kombiniert:* $f_E = f_Q \cdot \frac{c \pm v_E}{c \mp v_Q}$. Bewegt sich die Quelle schneller als der Schall ($v_Q > c$), entsteht ein **Machscher Kegel** (Überschallknall, $\sin\alpha = c / v_Q$).

> [!warning] Häufige Prüfungsfehler bei Schwingungen & Wellen
> 1. **Dezibel einfach addieren:** Zwei Geigen mit je $60\text{ dB}$ ergeben **nicht** $120\text{ dB}$, sondern $63\text{ dB}$! Man muss immer zuerst die Intensitäten $I$ addieren und erst dann logarithmieren.
> 2. **Gedeckte Pfeife mit offener Pfeife verwechseln:** Bei der gedeckten Pfeife ist die Grundschwingung $L = \frac{\lambda_1}{4}$ (also $\lambda_1 = 4L$), nicht $\frac{\lambda_1}{2}$! Sie klingt daher eine ganze Oktave tiefer als eine gleich lange offene Pfeife.
> 3. **Taschenrechner im DEG- statt RAD-Modus:** In $y(t) = \hat{y}\sin(\omega t)$ ist $\omega t$ ein Winkel im **Bogenmass (RAD)**!

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Harmonisches Federpendel
> Eine Masse $m = 0.40\text{ kg}$ schwingt an einer Feder ($D = 25\text{ N/m}$) mit der Amplitude $\hat{y} = 8.0\text{ cm}$.
> a) Berechne Periodendauer $T$, Frequenz $f$ und Kreisfrequenz $\omega$.
> b) Berechne maximale Geschwindigkeit $\hat{v}$, maximale Beschleunigung $\hat{a}$ und Gesamtenergie $E_{\text{ges}}$.
>
> **Lösung:**
> **a)** $T = 2\pi \sqrt{\frac{m}{D}} = 2\pi \sqrt{\frac{0.40}{25}} = 2\pi \cdot 0.1265 \approx \underline{\underline{0.795\text{ s}}}$.
> $f = \frac{1}{T} \approx \underline{\underline{1.26\text{ Hz}}}$, $\omega = \sqrt{\frac{D}{m}} = \sqrt{62.5} \approx \underline{\underline{7.91\text{ rad/s}}}$.
> **b)** $\hat{v} = \hat{y}\omega = 0.080 \cdot 7.906 \approx \underline{\underline{0.632\text{ m/s}}}$.
> $\hat{a} = \hat{y}\omega^2 = 0.080 \cdot 62.5 = \underline{\underline{5.00\text{ m/s}^2}}$.
> $E_{\text{ges}} = \frac{1}{2} D \hat{y}^2 = 0.5 \cdot 25 \cdot (0.080)^2 = \underline{\underline{0.080\text{ J}}}$.

> [!example] Musterbeispiel 2: Vorbeifahrender Rettungswagen (Doppler-Effekt)
> Ein Rettungswagen fährt mit $v_Q = 108\text{ km/h}$ an einer stehenden Passantin vorbei. Seine Sirene sendet einen Ton mit $f_Q = 500\text{ Hz}$ aus ($c = 340\text{ m/s}$). Welche Frequenzen hört die Passantin beim Herannahen und beim Wegfahren?
>
> **Lösung:**
> $v_Q = \frac{108}{3.6} = 30\text{ m/s}$.
> - **Annäherung:** $f_{\text{hin}} = f_Q \frac{c}{c - v_Q} = 500 \cdot \frac{340}{340 - 30} = 500 \cdot \frac{340}{310} \approx \underline{\underline{548\text{ Hz}}}$.
> - **Entfernung:** $f_{\text{weg}} = f_Q \frac{c}{c + v_Q} = 500 \cdot \frac{340}{340 + 30} = 500 \cdot \frac{340}{370} \approx \underline{\underline{459\text{ Hz}}}$.

---

## Übungsaufgaben

> [!question] Aufgabe 1: Fadenpendel auf dem Mond
> Eine Pendeluhr geht auf der Erde ($g_E = 9.81\text{ m/s}^2$) genau richtig mit $T_E = 2.00\text{ s}$ (Sekundenpendel).
> a) Wie lang ist der Pendelfaden $l$?
> b) Welche Periodendauer $T_M$ hätte dasselbe Pendel auf dem Mond ($g_M = 1.62\text{ m/s}^2$)?

> [!success]- Lösung anzeigen
> **a)** $T_E = 2\pi \sqrt{\frac{l}{g_E}} \implies l = \frac{g_E T_E^2}{4\pi^2} = \frac{9.81 \cdot 4.00}{4\pi^2} \approx \underline{\underline{0.994\text{ m}}}$.
> **b)** $T_M = T_E \sqrt{\frac{g_E}{g_M}} = 2.00 \cdot \sqrt{\frac{9.81}{1.62}} = 2.00 \cdot 2.461 \approx \underline{\underline{4.92\text{ s}}}$ (die Uhr geht deutlich nach!).

> [!question] Aufgabe 2: Stehende Welle in einer Orgelpfeife
> Eine beidseitig offene Orgelpfeife soll den Kammerton $a'$ ($f_1 = 440\text{ Hz}$) als Grundton erzeugen ($c = 343\text{ m/s}$).
> a) Wie lang muss die Pfeife sein?
> b) Welche Grundfrequenz ergäbe sich, wenn man die Pfeife an einem Ende verschliesst (gedeckte Pfeife)?

> [!success]- Lösung anzeigen
> **a)** Offene Pfeife: $L = \frac{\lambda_1}{2} = \frac{c}{2 f_1} = \frac{343}{2 \cdot 440} \approx \underline{\underline{0.390\text{ m} = 39.0\text{ cm}}}$.
> **b)** Gedeckte Pfeife: $f_{1,\text{ged}} = \frac{c}{4 L} = \frac{f_1}{2} = \underline{\underline{220\text{ Hz}}}$ (genau eine Oktave tiefer).

> [!question] Aufgabe 3: Dezibel-Rechnung im Konzertsaal
> Eine einzelne Trompete erzeugt in $5\text{ m}$ Abstand einen Schallpegel von $L_1 = 80\text{ dB}$.
> a) Wie gross ist die Schallintensität $I_1$ (in $\text{W/m}^2$)?
> b) Welcher Pegel entsteht, wenn 4 identische Trompeten gleichzeitig spielen?
> c) Welcher Pegel herrscht bei 1 Trompete in $20\text{ m}$ Abstand (freies Schallfeld)?

> [!success]- Lösung anzeigen
> **a)** $I_1 = I_0 \cdot 10^{L_1/10} = 10^{-12} \cdot 10^8 = \underline{\underline{1.0 \cdot 10^{-4}\text{ W/m}^2}}$.
> **b)** $I_4 = 4 I_1 \implies L_4 = L_1 + 10\log_{10}(4) = 80 + 6.02 \approx \underline{\underline{86.0\text{ dB}}}$.
> **c)** Vierfacher Abstand $\implies$ Intensität sinkt auf $1/4^2 = 1/16$:
> $L_{20\text{m}} = 80 + 10\log_{10}(1/16) = 80 - 12.04 \approx \underline{\underline{68.0\text{ dB}}}$.

> [!question] Aufgabe 4: Zwei Lautsprecher (Interferenz)
> Zwei phasengleiche Lautsprecher im Abstand $d = 2.0\text{ m}$ senden einen Ton mit $f = 680\text{ Hz}$ ($c = 340\text{ m/s}$). Eine Hörerin steht $4.0\text{ m}$ von Lautsprecher 1 und $4.75\text{ m}$ von Lautsprecher 2 entfernt. Hört sie ein Maximum oder ein Minimum?

> [!success]- Lösung anzeigen
> Wellenlänge: $\lambda = \frac{c}{f} = \frac{340}{680} = 0.50\text{ m}$.
> Gangunterschied: $\Delta s = |4.75 - 4.00| = 0.75\text{ m} = 1.5 \cdot \lambda = \left(1 + \frac{1}{2}\right)\lambda$.
> **Antwort:** Sie hört ein **Minimum (destruktive Interferenz)**.

---

## Active Recall (Selbsttest)

#flashcards

**Wo sind bei einer harmonischen Schwingung Geschwindigkeit und Beschleunigung jeweils maximal?** :: Geschwindigkeit $\hat{v}$ ist im Nulldurchgang ($y=0$) maximal; Beschleunigung $\hat{a}$ ist an den Umkehrpunkten ($y = \pm\hat{y}$) maximal.
**Wovon hängt die Periodendauer eines Fadenpendels ab, und wovon nicht?** :: Sie hängt von Fadenlänge $l$ und Ortsfaktor $g$ ab ($T = 2\pi\sqrt{l/g}$), aber *nicht* von der Masse $m$ und (bei kleinen Winkeln) nicht von der Amplitude.
**Was ist der Unterschied zwischen Transversal- und Longitudinalwellen? Nenne je ein Beispiel.** :: Transversal: Schwingung $\perp$ Ausbreitung (Licht, Seilwelle). Longitudinal: Schwingung $\parallel$ Ausbreitung (Schall in Luft).
**Wie gross ist der Abstand zweier benachbarter Schwingungsknoten einer stehenden Welle?** :: Genau $\lambda / 2$.
**Um wie viele Dezibel steigt der Schallpegel bei Verdopplung bzw. Verzehnfachung der Schallintensität?** :: Verdopplung: $+3\text{ dB}$; Verzehnfachung: $+10\text{ dB}$.
**Was passiert beim Doppler-Effekt, wenn eine Schallquelle sich nähert?** :: Die Wellenberge werden in Bewegungsrichtung gestaucht ($\lambda$ wird kürzer), daher nimmt der Empfänger eine *höhere* Frequenz wahr.

---

## Vernetzungen

- **Physik intern:** [[01_Kinematik_und_Dynamik_Mechanik]] (Hookesches Gesetz, Kreisbewegung als Projektion der Schwingung), [[07_Geometrische_und_Wellenoptik]] (Interferenz & Beugung von Licht als direkte Fortsetzung der Wellenlehre).
- **Biologie:** [[06_Nervensystem_Sinnesorgane_und_Hormonsystem]] (Hörorgan/Cochlea, Dezibel-Skala).
- **Mathematik:** [[06_Trigonometrie_und_Geometrie]] (Sinus-/Cosinusfunktionen), [[02_Funktionen_und_Funktionsklassen]] (Logarithmus bei Dezibel).
- **Überblick:** [[00_MOC_Physik]] | [[04_Vernetzung_Interdisziplinaer]]

---

# 07 Geometrische und Wellenoptik

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP11_Physik_Wellen_Optik_und_Kernphysik|EP11: Wellen, Optik & Kernphysik]]
> ![[EP11_Physik_Wellen_Optik_und_Kernphysik.mp3]]

> [!abstract] 🖼️ Visuelle Übersicht: Doppelspalt-Interferenz & Radioaktiver Zerfall
> ![[Grafik_Physik_Optik_Doppelspalt_Zerfall.png]]

> **Navigation:** [[06_Schwingungen_Wellen_und_Akustik|⬅️ Kapitel 06]] | [[00_MOC_Physik|📚 MOC Physik]] | [[08_Atom_Kernphysik_und_Radioaktivitaet|Nächstes Kapitel ➡️]] | [[00_HOME_Passerelle_2027|🏠 Home]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Was du bereits beherrschst:** Allenfalls Reflexion und einfaches Brechungsgesetz aus der Sekundarschule oder dem Grundkurs.
> **Was neu oder tiefer ist (grosse TALS-Lücke!):** Die komplette **Linsenoptik** (reelle vs. virtuelle Bilder, Vorzeichenkonventionen bei Zerstreuungslinsen, optische Instrumente: Auge, Lupe, Mikroskop, Fernrohr) sowie die gesamte **Wellenoptik** (**Huygens-Prinzip, Doppelspalt, optisches Gitter**, Spektroskopie, elektromagnetisches Spektrum und **Polarisation**). Beide Teile sind absolute Favoriten in Passerelle-Prüfungen!

---

## Lernziele (SMK-Richtlinien)

- [ ] Reflexionsgesetz, Brechungsgesetz (Snellius), Totalreflexion (inkl. Glasfaser) und Dispersion (Prisma) physikalisch erklären und berechnen.
- [ ] Bildkonstruktionen mit den drei Hauptstrahlen an Sammel- und Zerstreuungslinsen zeichnen und reelle von virtuellen Bildern unterscheiden.
- [ ] Die Linsengleichung ($1/f = 1/g + 1/b$) und den Abbildungsmassstab ($B/G = b/g$) mit korrekter Vorzeichenkonvention auf Linsen, Auge (Kurz-/Weitsichtigkeit, Brillenstärke in Dioptrien), Lupe, Mikroskop und Fernrohr anwenden.
- [ ] Das Huygenssche Prinzip formulieren und Beugung sowie Interferenz am Doppelspalt und am optischen Gitter berechnen.
- [ ] Das elektromagnetische Spektrum nach Wellenlänge, Frequenz und Energie ordnen sowie das Prinzip der Polarisation (Transversalwellen-Nachweis) erklären.

---

## 1. Geometrische Optik (Strahlenoptik)

Die geometrische Optik ist gültig, solange Hindernisse und Öffnungen viel grösser sind als die Lichtwellenlänge ($\lambda_{\text{sichtbar}} \approx 380\text{ nm}$ bis $750\text{ nm}$). Im Vakuum breitet sich Licht mit $c_0 = 2.998 \cdot 10^8\text{ m/s}$ aus; in einem Medium mit **Brechungsindex** $n \ge 1$ sinkt die Geschwindigkeit auf:
$$c_M = \frac{c_0}{n} \qquad \text{und die Wellenlänge auf } \lambda_M = \frac{\lambda_0}{n} \quad (\text{Frequenz } f \text{ bleibt konstant!})$$

### Reflexion, Brechung und Totalreflexion
Alle Winkel ($\alpha, \beta$) werden immer **zum Einfallslot** (Senkrechte auf der Grenzfläche) gemessen!

> [!info] Grundgesetze an Grenzflächen
> 1. **Reflexionsgesetz:** $\alpha = \alpha'$ (Einfallswinkel = Ausfallswinkel).
> 2. **Snelliussches Brechungsgesetz:**
>    $$n_1 \cdot \sin\alpha = n_2 \cdot \sin\beta \iff \frac{\sin\alpha}{\sin\beta} = \frac{n_2}{n_1} = \frac{c_1}{c_2}$$
>    - Übergang optisch dünner $\to$ dichter ($n_1 < n_2$, z. B. Luft $\to$ Glas): Brechung **zum Lot hin** ($\beta < \alpha$).
>    - Übergang optisch dichter $\to$ dünner ($n_1 > n_2$, z. B. Wasser $\to$ Luft): Brechung **vom Lot weg** ($\beta > \alpha$).
> 3. **Totalreflexion:** Tritt nur beim Übergang **optisch dichter $\to$ dünner** ($n_1 > n_2$) auf, sobald $\alpha > \alpha_{\text{Grenz}}$ (bei $\alpha_{\text{Grenz}}$ gilt $\beta = 90^\circ$):
>    $$\sin\alpha_{\text{Grenz}} = \frac{n_2}{n_1}$$
>    *Anwendung:* Lichtwellenleiter (Glasfaser), Umlenkprismen in Ferngläsern, Funkeln von Diamanten.

**Dispersion (Farbzerlegung am Prisma):** Der Brechungsindex $n(\lambda)$ hängt leicht von der Wellenlänge ab. Kurzwelliges **blaues/violettes Licht** wird stärker gebrochen ($n_{\text{blau}} > n_{\text{rot}}$) als langwelliges **rotes Licht**.

---

## 2. Dünne Linsen und optische Instrumente

Man unterscheidet **Sammellinsen** (konvex, $f > 0$) und **Zerstreuungslinsen** (konkav, $f < 0$). Die **Brechkraft** (Linsenstärke) $D$ wird in **Dioptrien** ($\text{dpt} = 1/\text{m}$) angegeben: $D = \frac{1}{f}$.

### Bildkonstruktion mit den drei Hauptstrahlen (Sammellinse)
1. **Parallelstrahl:** Verläuft parallel zur optischen Achse $\to$ wird zum **Brennpunktstrahl** (durch $F'$).
2. **Mittelpunktstrahl:** Geht ungebrochen geradeaus durch die Linsenmitte.
3. **Brennpunktstrahl:** Geht durch den objektseitigen Brennpunkt $F$ $\to$ wird zum **Parallelstrahl**.

> [!info] Linsengleichung und Abbildungsmassstab
> $$\frac{1}{f} = \frac{1}{g} + \frac{1}{b} \qquad \text{und} \qquad A = \frac{B}{G} = \frac{|b|}{g}$$
> - $f$: Brennweite ($> 0$ Sammellinse, $< 0$ Zerstreuungslinse)
> - $g$: Gegenstandsweite (Abstand Gegenstand–Linse, stets $g > 0$)
> - $b$: Bildweite ($b > 0$: **reelles** Bild auf der Rückseite, auf Schirm auffangbar, umgekehrt; $b < 0$: **virtuelles** Bild auf der Gegenstandsseite, nur beim Durchblick sichtbar, aufrecht)
> - $G, B$: Gegenstands- und Bildgrösse

### Fallunterscheidung bei der Sammellinse ($f > 0$)

| Gegenstandsweite $g$ | Bildweite $b$ | Bildart & Eigenschaften | Typische Anwendung |
| :--- | :--- | :--- | :--- |
| $g > 2f$ | $f < b < 2f$ | Reell, umgekehrt, **verkleinert** | Fotoapparat, menschliches Auge |
| $g = 2f$ | $b = 2f$ | Reell, umgekehrt, **gleich gross** | Kopieroptik (1:1) |
| $f < g < 2f$ | $b > 2f$ | Reell, umgekehrt, **vergrössert** | Beamer/Projektor, Mikroskop-Objektiv |
| $g = f$ | $b \to \infty$ | Kein Bild (paralleles Lichtbündel) | Scheinwerfer |
| $g < f$ | $b < 0$ | **Virtuell**, aufrecht, **vergrössert** | **Lupe** |

*(Eine **Zerstreuungslinse** erzeugt für alle $g > 0$ stets ein **virtuelles, aufrechtes, verkleinertes** Bild!)*

### Optische Instrumente
- **Menschliches Auge:** Linse passt ihre Brennweite an (Akkommodation, vgl. [[06_Nervensystem_Sinnesorgane_und_Hormonsystem]]).
  - **Kurzsichtigkeit (Myopie):** Augapfel zu lang / Linse zu stark $\to$ Bild liegt *vor* der Netzhaut $\to$ Korrektur mit **Zerstreuungslinse** ($D < 0$).
  - **Weitsichtigkeit (Hyperopie):** Augapfel zu kurz $\to$ Bild liegt *hinter* der Netzhaut $\to$ Korrektur mit **Sammellinse** ($D > 0$).
- **Lupe:** Sammellinse mit Gegenstand im Brennpunkt ($g = f$, entspanntes Auge). Winkelvergrösserung bezüglich der deutlichen Sehweite $s_0 = 25\text{ cm}$: $V_{\text{Lupe}} = \frac{s_0}{f}$.
- **Mikroskop:** Zweistufiges System aus kurzbrennweitigem **Objektiv** ($f_{\text{Ob}}$, erzeugt stark vergrössertes reelles Zwischenbild) und **Okular** ($f_{\text{Ok}}$, wirkt als Lupe). Gesamtvergrösserung (Tubuslänge $t$): $V_{\text{Mik}} = \frac{t \cdot s_0}{f_{\text{Ob}} \cdot f_{\text{Ok}}}$.
- **Keplersches Fernrohr:** Langbrennweitiges Objektiv ($f_{\text{Ob}}$) + kurzbrennweitiges Okular ($f_{\text{Ok}}$) im Abstand $f_{\text{Ob}} + f_{\text{Ok}}$. Winkelvergrösserung: $V_{\text{Fern}} = \frac{f_{\text{Ob}}}{f_{\text{Ok}}}$.

---

## 3. Wellenoptik: Beugung, Interferenz und Polarisation

Ist ein Spalt oder Hindernis in der Grössenordnung der Wellenlänge $\lambda$, versagt die Strahlenoptik: Licht breitet sich in den geometrischen Schattenraum aus (**Beugung**) und überlagert sich zu hellen und dunklen Streifen (**Interferenz**).

**Huygenssches Prinzip:** *Jeder Punkt einer Wellenfront kann als Ausgangspunkt einer neuen kugelförmigen Elementarwelle betrachtet werden. Die Einhüllende aller Elementarwellen bildet die neue Wellenfront.*

```mermaid
flowchart LR
    L["Monochromatisches kohärentes Licht (Wellenlänge λ)"] --> SP["Doppelspalt (Abstand d) oder Optisches Gitter (Gitterkonstante g)"]
    SP --> HUY["Huygens: Jeder Spalt sendet Elementarwellen aus"]
    HUY --> INT["Überlagerung auf Schirm (Abstand e) mit Gangunterschied Δs = d · sin(α)"]
    INT --> MAX["Maxima (hell): d · sin(α_k) = k · λ"]
    INT --> MIN["Minima am Doppelspalt (dunkel): d · sin(α_k) = (k + 0.5) · λ"]
```

> [!info] Formeln für Doppelspalt und optisches Gitter
> Sei $d$ der Spaltmittenabstand beim Doppelspalt bzw. $g = \frac{1}{\text{Strichzahl pro m}}$ die **Gitterkonstante** beim optischen Gitter, und $k = 0, 1, 2, \dots$ die Beugungsordnung:
> - **Interferenzmaxima (beide!):**
>   $$\sin\alpha_k = \frac{k \cdot \lambda}{g} \qquad \text{(bzw. } d \cdot \sin\alpha_k = k \cdot \lambda \text{)}$$
> - **Interferenzminima (nur Doppelspalt):**
>   $$d \cdot \sin\alpha_k = \left(k + \frac{1}{2}\right) \cdot \lambda$$
> - **Position $x_k$ auf einem Schirm im Abstand $e$:** Exakt gilt $\tan\alpha_k = \frac{x_k}{e}$. Für **kleine Winkel** ($\alpha < 10^\circ$, also $x_k \ll e$) gilt die **Kleinwinkelnäherung** $\sin\alpha \approx \tan\alpha$:
>   $$\frac{x_k}{e} \approx \frac{k \cdot \lambda}{g} \implies \lambda \approx \frac{g \cdot x_k}{k \cdot e}$$

*Unterschied Doppelspalt vs. Gitter:* Beim **Gitter** (hunderte/tausende Spalte pro Millimeter) liegen die Maxima an *denselben* Winkeln wie beim Doppelspalt mit gleichem Abstand $g = d$, aber sie sind **extrem scharf, schmal und sehr hell**, mit breiten dunklen Bereichen dazwischen. Deshalb nutzt man Gitter zur **Spektroskopie** (präzise Wellenlängenmessung; rotes Licht wird weiter aussen gebeugt als blaues – genau umgekehrt zum Prisma!).

### Elektromagnetisches Spektrum und Polarisation
Licht ist eine **transversale elektromagnetische Welle** aus gekoppelten, senkrecht aufeinander stehenden $\vec{E}$- und $\vec{B}$-Feldern.

| Bereich (sortiert nach steigender Frequenz $f$ / Energie $E = hf$) | Typische Wellenlänge $\lambda$ |
| :--- | :--- |
| Radiowellen & Mikrowellen | $> 1\text{ mm}$ bis $\text{km}$ |
| Infrarot (Wärmestrahlung) | $750\text{ nm} - 1\text{ mm}$ |
| **Sichtbares Licht** (Rot $\to$ Violett) | **$750\text{ nm} \to 380\text{ nm}$** |
| Ultraviolett (UV) | $10\text{ nm} - 380\text{ nm}$ |
| Röntgenstrahlung | $0.01\text{ nm} - 10\text{ nm}$ |
| Gammastrahlung ($\gamma$) | $< 0.01\text{ nm}$ |

**Polarisation:** Bei unpolarisiertem Licht (Sonne, Glühlampe) schwingt der $\vec{E}$-Vektor in allen Richtungen senkrecht zur Ausbreitungsrichtung. Ein **Polarisationsfilter** lässt nur eine Schwingungsebene durch (**linear polarisiertes Licht**). Zwei um $90^\circ$ gekreuzte Polfilter lassen **kein** Licht mehr durch (Gesetz von Malus: $I = I_0 \cos^2\varphi$). *Bedeutung:* Polarisation ist der eindeutige experimentelle Beweis dafür, dass Licht eine **Transversalwelle** ist (Longitudinalwellen wie Schall sind nicht polarisierbar!).

> [!warning] Häufige Prüfungsfehler in der Optik
> 1. **Kleinwinkelnäherung blind verwenden:** Bei einem optischen Gitter (z. B. 500 Linien/mm) sind die Beugungswinkel oft $15^\circ - 40^\circ$! Dort ist $\sin\alpha \approx \tan\alpha$ **falsch**! Berechne immer zuerst $\alpha = \arctan(x/e)$ und setze dann in $\lambda = \frac{g\sin\alpha}{k}$ ein.
> 2. **Gitterkonstante falsch umrechnen:** «500 Linien pro mm» bedeutet $g = \frac{1\text{ mm}}{500} = 2.0 \cdot 10^{-6}\text{ m} = 2.0\ \mu\text{m}$ (nicht $500 \cdot 10^{-3}$!).
> 3. **Vorzeichen bei Zerstreuungslinsen und virtuellen Bildern vergessen:** Bei einer Zerstreuungslinse ist $f < 0$; bei einem virtuellen Bild (Lupe!) ist $b < 0$.

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Optisches Gitter (ohne Kleinwinkelnäherung!)
> Ein Laserstrahl trifft senkrecht auf ein optisches Gitter mit $600\text{ Linien/mm}$. Auf einem $e = 1.50\text{ m}$ entfernten Schirm misst man zwischen den beiden Maxima 1. Ordnung (links und rechts vom Hauptmaximum) einen Abstand von $2 x_1 = 1.24\text{ m}$.
> a) Berechne die Wellenlänge $\lambda$ des Lasers (welche Farbe hat er?).
> b) Wie viele Maxima sind insgesamt maximal auf einem unendlich breiten Schirm beobachtbar?
>
> **Lösung:**
> **a)** Gitterkonstante: $g = \frac{10^{-3}\text{ m}}{600} = 1.667 \cdot 10^{-6}\text{ m}$.
> Abstand von der Mitte: $x_1 = \frac{1.24}{2} = 0.620\text{ m}$.
> Winkel exakt bestimmen (da $x_1$ gross im Vergleich zu $e$!):
> $$\tan\alpha_1 = \frac{x_1}{e} = \frac{0.620}{1.50} = 0.4133 \implies \alpha_1 = \arctan(0.4133) = 22.46^\circ$$
> Wellenlänge aus $g \sin\alpha_1 = 1 \cdot \lambda$:
> $$\lambda = 1.667 \cdot 10^{-6}\text{ m} \cdot \sin(22.46^\circ) = 1.667 \cdot 10^{-6} \cdot 0.3820 \approx \underline{\underline{637\text{ nm}}} \quad (\text{rotes Licht, He-Ne-Laser})$$
> *(Mit Kleinwinkelnäherung hätte man fälschlicherweise $689\text{ nm}$ erhalten – ein Fehler von $8\%$!)*
>
> **b) Maximale Ordnung:** Es muss $\sin\alpha_k = \frac{k\lambda}{g} \le 1$ gelten:
> $$k_{\max} \le \frac{g}{\lambda} = \frac{1.667 \cdot 10^{-6}}{637 \cdot 10^{-9}} = 2.61 \implies k_{\max} = 2$$
> Gesamtzahl der Maxima ($k = -2, -1, 0, +1, +2$): $2 k_{\max} + 1 = \underline{\underline{5\text{ Maxima}}}$.

> [!example] Musterbeispiel 2: Lupe (virtuelles Bild)
> Eine Briefmarke ($G = 2.0\text{ cm}$) wird mit einer Sammellinse ($f = 10\text{ cm}$) aus dem Abstand $g = 8.0\text{ cm}$ betrachtet. Berechne Bildweite $b$, Bildgrösse $B$ und charakterisiere das Bild.
>
> **Lösung:**
> $$\frac{1}{b} = \frac{1}{f} - \frac{1}{g} = \frac{1}{10} - \frac{1}{8.0} = \frac{4 - 5}{40} = -\frac{1}{40}\text{ cm}^{-1} \implies b = \underline{\underline{-40\text{ cm}}}$$
> Bildgrösse: $B = G \cdot \frac{|b|}{g} = 2.0\text{ cm} \cdot \frac{40}{8.0} = \underline{\underline{10.0\text{ cm}}}$.
> **Charakterisierung:** Da $b < 0$, ist das Bild **virtuell, aufrecht und 5-fach vergrössert** (auf der Gegenstandsseite, $40\text{ cm}$ vor der Linse).

---

## Übungsaufgaben

> [!question] Aufgabe 1: Totalreflexion in einer Glasfaser
> Eine Glasfaser besteht aus einem Kern ($n_1 = 1.52$) und einem Mantel ($n_2 = 1.46$). Berechne den Grenzwinkel $\alpha_{\text{Grenz}}$ für Totalreflexion an der Grenzfläche Kern–Mantel.

> [!success]- Lösung anzeigen
> $$\sin\alpha_{\text{Grenz}} = \frac{n_2}{n_1} = \frac{1.46}{1.52} = 0.9605 \implies \alpha_{\text{Grenz}} = \arcsin(0.9605) \approx \underline{\underline{73.9^\circ}}$$

> [!question] Aufgabe 2: Beamer-Projektion
> Ein Beamer besitzt eine Sammellinse mit $f = 12.0\text{ cm}$. Ein $3.0\text{ cm}$ grosses Display soll scharf auf eine $b = 4.80\text{ m}$ entfernte Leinwand projiziert werden.
> a) In welchem Abstand $g$ vor der Linse muss sich das Display befinden?
> b) Wie gross erscheint das Bild auf der Leinwand?

> [!success]- Lösung anzeigen
> **a)** $b = 480\text{ cm}$. $\frac{1}{g} = \frac{1}{f} - \frac{1}{b} = \frac{1}{12.0} - \frac{1}{480} = \frac{39}{480}\text{ cm}^{-1} \implies g = \frac{480}{39} \approx \underline{\underline{12.31\text{ cm}}}$.
> **b)** $B = G \cdot \frac{b}{g} = 3.0\text{ cm} \cdot \frac{480}{12.31} \approx \underline{\underline{117\text{ cm} = 1.17\text{ m}}}$.

> [!question] Aufgabe 3: Brillenkorrektur (Kurzsichtigkeit)
> Eine kurzsichtige Person sieht ohne Brille nur Gegenstände bis zu einem Fernpunkt von $50\text{ cm}$ scharf. Welche Brechkraft $D$ (in Dioptrien) muss ihre Brille haben, damit weit entfernte Objekte ($g \to \infty$) virtuell in $50\text{ cm}$ Entfernung vor dem Auge ($b = -0.50\text{ m}$) abgebildet werden?

> [!success]- Lösung anzeigen
> $$D = \frac{1}{f} = \frac{1}{g} + \frac{1}{b} = \frac{1}{\infty} + \frac{1}{-0.50\text{ m}} = 0 - 2.0\text{ dpt} = \underline{\underline{-2.0\text{ dpt}}}$$
> (Eine Zerstreuungslinse mit $f = -50\text{ cm}$.)

> [!question] Aufgabe 4: Doppelspalt-Experiment
> Grünes Laserlicht ($\lambda = 532\text{ nm}$) beleuchtet einen Doppelspalt mit Spaltabstand $d = 0.25\text{ mm}$. Der Schirm steht in $e = 2.00\text{ m}$ Entfernung. Berechne den Abstand zwischen dem zentralen Maximum ($k=0$) und dem 3. Maximum ($k=3$).

> [!success]- Lösung anzeigen
> Hier gilt $d \gg \lambda$, also ist die Kleinwinkelnäherung sehr genau:
> $$x_3 = \frac{3 \cdot \lambda \cdot e}{d} = \frac{3 \cdot 532 \cdot 10^{-9}\text{ m} \cdot 2.00\text{ m}}{0.25 \cdot 10^{-3}\text{ m}} = 0.01277\text{ m} = \underline{\underline{1.28\text{ cm}}}$$

---

## Active Recall (Selbsttest)

#flashcards

**Welche zwei Bedingungen müssen für Totalreflexion erfüllt sein?** :: (1) Licht geht vom optisch *dichteren* ins optisch *dünnere* Medium ($n_1 > n_2$), und (2) der Einfallswinkel ist grösser als der Grenzwinkel ($\alpha > \arcsin(n_2/n_1)$).
**Welche Grösse einer Lichtwelle bleibt beim Übergang von Luft in Glas konstant, und welche beiden ändern sich?** :: Die Frequenz $f$ bleibt konstant; Geschwindigkeit $c$ und Wellenlänge $\lambda$ sinken jeweils um den Faktor $1/n$.
**Worin unterscheiden sich ein reelles und ein virtuelles Bild?** :: Bei einem reellen Bild ($b > 0$) schneiden sich die tatsächlichen Lichtstrahlen (auf einem Schirm auffangbar, umgekehrt). Bei einem virtuellen Bild ($b < 0$) schneiden sich nur die rückwärtigen Verlängerungen der Strahlen (nicht auf Schirm auffangbar, aufrecht).
**Warum wird rotes Licht am Prisma *weniger* stark abgelenkt als blaues, am optischen Gitter jedoch *stärker* gebeugt als blaues?** :: Am Prisma gilt Dispersion ($n_{\text{rot}} < n_{\text{blau}}$, kleinere Brechung). Am Gitter gilt $\sin\alpha = k\lambda/g$; da $\lambda_{\text{rot}} > \lambda_{\text{blau}}$, ist der Beugungswinkel für Rot grösser.
**Was beweist die Polarisationsfähigkeit von Licht?** :: Dass Licht eine **Transversalwelle** ist.
**Warum verwendet man in der Spektroskopie optische Gitter statt eines Doppelspalts?** :: Weil beim Gitter die Interferenzmaxima durch die Überlagerung vieler Spalte extrem schmal, scharf und lichtstark sind, was eine hohe Wellenlängenauflösung ermöglicht.

---

## Vernetzungen

- **Physik intern:** [[06_Schwingungen_Wellen_und_Akustik]] (Wellenlehre, Interferenz), [[08_Atom_Kernphysik_und_Radioaktivitaet]] (Welle-Teilchen-Dualismus, Linienspektren mit optischem Gitter messen).
- **Biologie:** [[06_Nervensystem_Sinnesorgane_und_Hormonsystem]] (Aufbau des Auges, Akkommodation, Sehfehler).
- **Mathematik:** [[06_Trigonometrie_und_Geometrie]] (Strahlensätze, Sinus/Tangens).
- **Überblick:** [[00_MOC_Physik]] | [[04_Vernetzung_Interdisziplinaer]]

---

# 08 Atom-, Kernphysik und Radioaktivität

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP11_Physik_Wellen_Optik_und_Kernphysik|EP11: Wellen, Optik & Kernphysik]]
> ![[EP11_Physik_Wellen_Optik_und_Kernphysik.mp3]]

> [!abstract] 🖼️ Visuelle Übersicht: Radioaktiver Zerfall & Halbwertszeit
> ![[Grafik_Physik_Optik_Doppelspalt_Zerfall.png]]

> **Navigation:** [[07_Geometrische_und_Wellenoptik|⬅️ Kapitel 07]] | [[00_MOC_Physik|📚 MOC Physik]] | [[02_Probetest_Naturwissenschaften_Bio_Chemie_Physik|🧪 Probetest NaWi]] | [[00_HOME_Passerelle_2027|🏠 Home]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Was du bereits beherrschst:** Grundaufbau des Atoms (Protonen, Neutronen, Elektronen) und grobes Wissen über Radioaktivität aus der Chemie/Allgemeinbildung.
> **Was neu oder tiefer ist (grosse TALS-Lücke!):** Die gesamte **Quanten- und Atomphysik** (**Photoelektrischer Effekt**, Einsteins Photonenhypothese $E=hf$, **Welle-Teilchen-Dualismus**, **Bohrsches Atommodell** & Linienspektren, **Röntgenstrahlung**) sowie die quantitative **Kernphysik** (**Massendefekt & Bindungsenergie** $E=mc^2$, vollständige Zerfallsgleichungen für $\alpha, \beta^-, \beta^+, \gamma$, **Zerfallsgesetz**, **C-14-Datierung**, Kernspaltung/Fusion und **Strahlendosis/Strahlenschutz**). Ein absoluter Prüfungsklassiker!

---

## Lernziele (SMK-Richtlinien)

- [ ] Den photoelektrischen Effekt experimentell und theoretisch (Einsteinsche Gleichung, Grenzfrequenz, Austrittsarbeit) erklären und berechnen.
- [ ] Den Welle-Teilchen-Dualismus von Licht und Materie (de-Broglie-Wellenlänge) erläutern.
- [ ] Das Bohrsche Atommodell anwenden, Energieniveaus und Spektrallinien (Emission/Absorption) des Wasserstoffatoms berechnen sowie die Entstehung von Brems- und charakteristischer Röntgenstrahlung erklären.
- [ ] Den Aufbau von Atomkernen (Nuklide, Isotope, Nukleonenzahl, Ordnungszahl) beschreiben sowie Massendefekt und Bindungsenergie mit $E = \Delta m \cdot c^2$ berechnen.
- [ ] Kernreaktions- und Zerfallsgleichungen ($\alpha, \beta^-, \beta^+, \gamma$) korrekt aufstellen und die Durchdringungs-/Ionisationsfähigkeit der Strahlungsarten vergleichen.
- [ ] Das radioaktive Zerfallsgesetz, Halbwertszeit, Aktivität und Altersbestimmungen (z. B. C-14-Methode) berechnen.
- [ ] Kernspaltung und Kernfusion energetisch (Bindungsenergie pro Nukleon) begründen sowie Energiedosis (Gy) und Äquivalentdosis (Sv) unterscheiden.

---

## 1. Quantenphysik: Photoeffekt, Photonen und Dualismus

### Der photoelektrische Effekt (Lichtelektrischer Effekt)
Bestrahlt man eine negativ geladene Metallplatte (z. B. Zink) mit Licht, werden Elektronen aus dem Metall herausgelöst – **aber nur, wenn die Frequenz $f$ des Lichts über einer materialabhängigen Grenzfrequenz $f_G$ liegt!** Selbst extrem intensives rotes Licht löst bei Zink *kein einziges* Elektron aus; schwaches UV-Licht hingegen sofort. Die klassische Wellentheorie konnte dies nicht erklären.

**Albert Einsteins Lösung (1905, Lichtquantenhypothese):** Licht besteht aus diskreten Energiepaketen (**Photonen**), deren Energie nur von der Frequenz $f$ abhängt:

> [!info] Photonenenergie und Einsteinsche Photoeffekt-Gleichung
> $$E_{\text{Photon}} = h \cdot f = \frac{h \cdot c}{\lambda}$$
> mit dem **Planckschen Wirkungsquantum** $h = 6.626 \cdot 10^{-34}\text{ J}\cdot\text{s} = 4.136 \cdot 10^{-15}\text{ eV}\cdot\text{s}$.
> Beim Photoeffekt überträgt *ein* Photon seine gesamte Energie auf *ein* Elektron. Ein Teil wird für die **Austrittsarbeit $W_A$** benötigt, der Rest wird maximale kinetische Energie des Elektrons (messbar über die **Gegenspannung $U_0$**):
> $$E_{\text{kin,max}} = h \cdot f - W_A = e \cdot U_0 \qquad \text{mit Grenzfrequenz } f_G = \frac{W_A}{h}$$

- **Intensität erhöhen** (bei $f > f_G$) $\implies$ *mehr* Photonen $\implies$ *mehr* Elektronen pro Sekunde (höherer Photostrom), aber $E_{\text{kin,max}}$ bleibt gleich!
- **Frequenz $f$ erhöhen** $\implies$ energiereichere Photonen $\implies$ *grössere* $E_{\text{kin,max}}$.

### Welle-Teilchen-Dualismus
Sowohl Licht als auch Materieteilchen (Elektronen, Neutronen) zeigen je nach Experiment Wellen- oder Teilcheneigenschaften:
- **Photonen:** Interferenz/Beugung (Welle) vs. Photoeffekt (Teilchen mit Impuls $p = \frac{h}{\lambda}$).
- **Materiewellen (Louis de Broglie, 1924):** Jedem Teilchen mit Impuls $p = m v$ ist die **de-Broglie-Wellenlänge** zugeordnet:
  $$\lambda = \frac{h}{p} = \frac{h}{m v}$$
  *(Nachgewiesen durch Elektronenbeugung an Kristallen; Grundlage des Elektronenmikroskops!)*

---

## 2. Atomphysik: Bohrsches Atommodell und Röntgenstrahlung

### Bohrsches Atommodell (Wasserstoffatom)
Niels Bohr (1913) erklärte die scharfen **Linienspektren** von Gasen durch zwei Postulate (vgl. [[01_Atombau_Orbitalmodell_und_PSE]]):
1. Elektronen bewegen sich strahlungsfrei nur auf bestimmten **diskreten Energieniveaus** (Schalen $n = 1, 2, 3, \dots$). Für Wasserstoff gilt:
   $$E_n = -\frac{13.6\text{ eV}}{n^2} \qquad (E_1 = -13.6\text{ eV} = \text{Grundzustand, Ionisationsenergie } = 13.6\text{ eV})$$
2. Wechselt ein Elektron von einem Niveau $E_m$ auf ein tieferes $E_n$ ($m > n$), wird ein Photon mit exakt der Energiedifferenz **emittiert** (umgekehrt **absorbiert** beim Sprung nach oben):
   $$E_{\text{Photon}} = h \cdot f = \frac{h c}{\lambda} = |E_m - E_n|$$
   - Übergänge auf $n = 1$: **Lyman-Serie** (UV).
   - Übergänge auf $n = 2$: **Balmer-Serie** (sichtbares Licht!).
   - Übergänge auf $n = 3$: **Paschen-Serie** (Infrarot).

### Röntgenstrahlung
In einer Röntgenröhre werden Elektronen durch eine Hochspannung $U_B$ (typ. $20 - 150\text{ kV}$) beschleunigt und treffen auf eine Metallanode. Dabei entstehen zwei Anteile:
1. **Bremsstrahlung (kontinuierliches Spektrum):** Elektronen werden im elektrischen Feld der Atomkerne abgebremst. Wird die gesamte kinetische Energie $e U_B$ in *ein* Photon umgewandelt, entsteht die **maximale Frequenz / minimale Grenzwellenlänge** (Duane-Hunt-Gesetz):
   $$e \cdot U_B = h \cdot f_{\max} = \frac{h \cdot c}{\lambda_{\min}} \implies \lambda_{\min} = \frac{h \cdot c}{e \cdot U_B}$$
2. **Charakteristische Röntgenstrahlung (scharfe Linien):** Schnelle Elektronen schlagen innere Schalenelektronen (z. B. K-Schale) aus den Anodenatomen; nachrückende Elektronen aus höheren Schalen senden elementspezifische Röntgenphotonen aus ($K_\alpha, K_\beta$).

---

## 3. Kernphysik: Aufbau, Bindungsenergie, Spaltung und Fusion

Ein Atomkern (Nuklid) ${}^A_Z \text{X}$ besteht aus **Nukleonen**: $Z$ **Protonen** (Ordnungszahl/Kernladungszahl) und $N = A - Z$ **Neutronen** ($A$ = Massenzahl/Nukleonenzahl).
- **Isotope:** Kerne mit gleicher Protonenzahl $Z$ (gleiches chemisches Element), aber verschiedener Neutronenzahl $N$ (z. B. $^{12}_6\text{C}$, $^{14}_6\text{C}$).
- **Starke Kernkraft:** Extrem starke, aber extrem kurzreichweitige ($\sim 10^{-15}\text{ m}$) Anziehungskraft zwischen allen Nukleonen, die die elektrostatische Abstossung der Protonen überwindet.

### Massendefekt und Bindungsenergie
Jeder gebundene Atomkern hat eine **kleinere Masse** $m_{\text{Kern}}$ als die Summe seiner einzelnen freien Protonen und Neutronen! Diese fehlende Masse heisst **Massendefekt** $\Delta m$:

> [!info] Massendefekt & Einsteinsche Masse-Energie-Äquivalenz
> $$\Delta m = \left(Z \cdot m_p + (A - Z) \cdot m_n\right) - m_{\text{Kern}}$$
> $$E_{\text{Bindung}} = \Delta m \cdot c^2$$
> *Praktische Umrechnung mit atomarer Masseneinheit* ($1\text{ u} = 1.66054 \cdot 10^{-27}\text{ kg}$):
> $$1\text{ u} \cdot c^2 \approx \mathbf{931.5\text{ MeV}}$$

### Kernspaltung und Kernfusion
Trägt man die **Bindungsenergie pro Nukleon** ($E_B / A$) gegen die Massenzahl $A$ auf, steigt die Kurve steil an, erreicht ein Maximum bei **Eisen ($^{56}\text{Fe}$, ca. $8.8\text{ MeV/Nukleon}$)** und fällt zu schweren Kernen (Uran, ca. $7.6\text{ MeV/Nukleon}$) langsam ab. Energie wird immer frei, wenn man sich in Richtung des Maximums (stärkere Bindung = grösserer Massendefekt pro Nukleon bzw. kleinere Masse pro Nukleon) bewegt:
- **Kernfusion:** Verschmelzung *leichter* Kerne (z. B. Deuterium + Tritium $\to$ $^4\text{He} + n + 17.6\text{ MeV}$; Energiequelle der Sonne!). Erfordert extrem hohe Temperaturen ($> 10^8\text{ K}$) zur Überwindung der Coulomb-Abstossung.
- **Kernspaltung:** Spaltung *schwerer* Kerne (z. B. $^{235}\text{U} + n \to \text{Spaltprodukte} + 2\text{–}3\,n + \text{ca. } 200\text{ MeV}$). Die freigesetzten Neutronen können nach Abbremsung (Moderator, z. B. Wasser) eine **Kettenreaktion** auslösen (kontrolliert im Kernkraftwerk mittels Steuerstäben).

---

## 4. Radioaktivität, Zerfallsgesetz und Strahlenschutz

Instabile Kerne wandeln sich spontan und zufällig unter Aussendung ionisierender Strahlung um. Bei jeder Kernreaktion gelten **Erhaltung der Nukleonenzahl $A$** (oben) und **Erhaltung der Ladungszahl $Z$** (unten)!

| Zerfallsart | Ausgesandtes Teilchen | Kernumwandlung | Reichweite / Abschirmung | Ionisationsvermögen |
| :--- | :--- | :--- | :--- | :--- |
| **$\alpha$-Zerfall** | Heliumkern ${}^4_2\text{He}^{2+}$ | ${}^A_Z\text{X} \to {}^{A-4}_{Z-2}\text{Y} + {}^4_2\text{He}$ | wenige cm Luft / Blatt Papier | **Sehr hoch** (gefährlich bei Inkorporation!) |
| **$\beta^-$-Zerfall** | Elektron ${}^0_{-1}e^-$ (+ $\bar{\nu}_e$) | $n \to p + e^- + \bar{\nu}_e$; ${}^A_Z\text{X} \to {}^A_{Z+1}\text{Y} + e^-$ | einige m Luft / mm Aluminium | Mittel |
| **$\beta^+$-Zerfall** | Positron ${}^0_{+1}e^+$ (+ $\nu_e$) | $p \to n + e^+ + \nu_e$; ${}^A_Z\text{X} \to {}^A_{Z-1}\text{Y} + e^+$ | kurz (Annihilation mit $e^-$ zu $2\gamma$) | Mittel |
| **$\gamma$-Zerfall** | Energiereiches Photon ($\gamma$) | ${}^A_Z\text{X}^* \to {}^A_Z\text{X} + \gamma$ ($A, Z$ unverändert!) | sehr gross / dickes Blei oder Beton | Gering (aber tief eindringend) |

```mermaid
flowchart LR
    U["Instabiler Mutterkern N(0) = N_0"] -->|"Exponentieller Zerfall N(t) = N_0 · e^(-λt)"| T1["Nach 1 · T_1/2: 50% übrig (N_0 / 2)"]
    T1 -->|"Nach 2 · T_1/2"| T2["25% übrig (N_0 / 4)"]
    T2 -->|"Nach 3 · T_1/2"| T3["12.5% übrig (N_0 / 8)"]
    T3 -->|"Nach n · T_1/2"| TN["(1/2)^n · N_0 übrig"]
```

> [!info] Radioaktives Zerfallsgesetz und Aktivität
> $$N(t) = N_0 \cdot e^{-\lambda t} = N_0 \cdot \left(\frac{1}{2}\right)^{t / T_{1/2}}$$
> - **Zerfallskonstante $\lambda$** [$\text{s}^{-1}$] und **Halbwertszeit $T_{1/2}$** [$\text{s}$]:
>   $$\lambda = \frac{\ln 2}{T_{1/2}} \approx \frac{0.6931}{T_{1/2}}$$
> - **Aktivität $A(t)$** [Becquerel, $1\text{ Bq} = 1\text{ Zerfall/s}$]:
>   $$A(t) = \left|\frac{\mathrm{d}N}{\mathrm{d}t}\right| = \lambda \cdot N(t) = A_0 \cdot e^{-\lambda t}$$

**Radiokarbonmethode (C-14-Datierung):** Lebende Organismen nehmen über die Atmosphäre konstant radioaktives $^{14}\text{C}$ ($T_{1/2} = 5730\text{ Jahre}$, $\beta^-$-Strahler) auf. Nach dem Tod zerfällt es ohne Nachschub $\implies$ aus dem verbleibenden $^{14}\text{C}/^{12}\text{C}$-Verhältnis lässt sich das Alter organischer Funde (bis ca. $50\,000\text{ Jahre}$) bestimmen!

### Dosimetrie und Strahlenschutz
- **Energiedosis $D$** [Gray, $1\text{ Gy} = 1\text{ J/kg}$]: Absorbierte Strahlungsenergie pro Kilogramm Gewebe: $D = \frac{\Delta E}{m}$.
- **Äquivalentdosis $H$** [Sievert, $1\text{ Sv} = 1\text{ J/kg}$]: Berücksichtigt die biologische Schadwirkung über den **Strahlungswichtungsfaktor $w_R$** ($\beta, \gamma$, Röntgen: $w_R = 1$; $\alpha$-Strahlung: $w_R = 20$!):
  $$H = w_R \cdot D$$
  *(Natürliche mittlere Strahlenbelastung in der Schweiz: ca. $4 - 5\text{ mSv/Jahr}$, davon grosser Teil durch Radon!)*
- **Grundregeln des Strahlenschutzes:** Abstand vergrössern ($I \propto 1/r^2$), Aufenthaltsdauer minimieren, geeignete Abschirmung nutzen, Inkorporation vermeiden.

> [!warning] Häufige Prüfungsfehler in der Atom- und Kernphysik
> 1. **Einheiten $\text{eV}$ und $\text{J}$ vermischen:** Wenn du $h = 6.626 \cdot 10^{-34}\text{ J}\cdot\text{s}$ verwendest, muss $W_A$ ebenfalls in **Joule** stehen (nicht in $\text{eV}$)! Umrechnung: $1\text{ eV} = 1.602 \cdot 10^{-19}\text{ J}$.
> 2. **Wellenlänge $\lambda$ vs. Zerfallskonstante $\lambda$:** Beide nutzen traditionell den Buchstaben $\lambda$ – achte auf den Kontext!
> 3. **Neutronen- und Protonenzahl beim $\beta^-$-Zerfall:** Beim $\beta^-$-Zerfall wandelt sich ein Neutron im Kern in ein Proton um: Die Massenzahl $A$ bleibt **gleich**, die Ordnungszahl $Z$ **steigt um 1**!

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Photoelektrischer Effekt an Cäsium
> Eine Cäsium-Kathode (Austrittsarbeit $W_A = 2.14\text{ eV}$) wird mit blauem Licht der Wellenlänge $\lambda = 420\text{ nm}$ bestrahlt.
> a) Berechne die Photonenenergie in $\text{eV}$ und prüfe, ob Elektronen ausgelöst werden.
> b) Berechne die maximale Geschwindigkeit $v_{\max}$ der ausgelösten Photoelektronen sowie die nötige Gegenspannung $U_0$.
>
> **Lösung:**
> **a)** Photonenenergie:
> $$E_{\text{Ph}} = \frac{h c}{\lambda} = \frac{6.626 \cdot 10^{-34} \cdot 2.998 \cdot 10^8}{420 \cdot 10^{-9}} = 4.729 \cdot 10^{-19}\text{ J}$$
> In $\text{eV}$: $E_{\text{Ph}} = \frac{4.729 \cdot 10^{-19}}{1.602 \cdot 10^{-19}} \approx \underline{\underline{2.95\text{ eV}}}$.
> Da $2.95\text{ eV} > 2.14\text{ eV}$, werden Elektronen ausgelöst!
>
> **b)** Maximale kinetische Energie:
> $$E_{\text{kin,max}} = E_{\text{Ph}} - W_A = 2.95 - 2.14 = 0.81\text{ eV} = 1.30 \cdot 10^{-19}\text{ J}$$
> Gegenspannung: $U_0 = \frac{E_{\text{kin,max}}}{e} = \underline{\underline{0.81\text{ V}}}$.
> Maximale Geschwindigkeit:
> $$v_{\max} = \sqrt{\frac{2 E_{\text{kin,max}}}{m_e}} = \sqrt{\frac{2 \cdot 1.30 \cdot 10^{-19}}{9.109 \cdot 10^{-31}}} \approx \underline{\underline{5.34 \cdot 10^5\text{ m/s}}}$$

> [!example] Musterbeispiel 2: C-14-Altersbestimmung (Ötzi)
> In einer Holzprobe eines prähistorischen Fundes misst man noch $52.5\%$ der ursprünglichen $^{14}\text{C}$-Aktivität ($T_{1/2} = 5730\text{ Jahre}$). Wie alt ist die Probe?
>
> **Lösung:**
> Aus $\frac{A(t)}{A_0} = \left(\frac{1}{2}\right)^{t/T_{1/2}}$ folgt durch Logarithmieren:
> $$\ln(0.525) = \frac{t}{5730} \cdot \ln(0.5) \implies t = 5730 \cdot \frac{\ln(0.525)}{\ln(0.5)} = 5730 \cdot \frac{-0.6444}{-0.6931} \approx \underline{\underline{5327\text{ Jahre}}}$$

---

## Übungsaufgaben

> [!question] Aufgabe 1: Wasserstoff-Spektrallinie ($H_\alpha$)
> Berechne die Wellenlänge $\lambda$ des Photons, das beim Übergang eines Elektrons im Wasserstoffatom von $n = 3$ auf $n = 2$ emittiert wird ($E_n = -13.6\text{ eV}/n^2$). Welche Farbe hat diese Linie?

> [!success]- Lösung anzeigen
> $E_3 = -\frac{13.6}{9} = -1.511\text{ eV}$, $E_2 = -\frac{13.6}{4} = -3.400\text{ eV}$.
> $\Delta E = E_3 - E_2 = 1.889\text{ eV} = 1.889 \cdot 1.602 \cdot 10^{-19} = 3.026 \cdot 10^{-19}\text{ J}$.
> $$\lambda = \frac{h c}{\Delta E} = \frac{6.626 \cdot 10^{-34} \cdot 2.998 \cdot 10^8}{3.026 \cdot 10^{-19}} \approx \underline{\underline{656\text{ nm}}} \quad (\text{rotes Licht, berühmte } H_\alpha\text{-Linie!})$$

> [!question] Aufgabe 2: Grenzwellenlänge einer Röntgenröhre
> Eine medizinische Röntgenröhre wird mit $U_B = 60\text{ kV}$ betrieben. Berechne die kürzeste auftretende Wellenlänge $\lambda_{\min}$ der Röntgenbremsstrahlung.

> [!success]- Lösung anzeigen
> $$\lambda_{\min} = \frac{h c}{e U_B} = \frac{6.626 \cdot 10^{-34} \cdot 2.998 \cdot 10^8}{1.602 \cdot 10^{-19} \cdot 60\,000} \approx \underline{\underline{2.07 \cdot 10^{-11}\text{ m} = 20.7\text{ pm}}}$$

> [!question] Aufgabe 3: Zerfallsgleichungen ergänzen
> Vervollständige die folgenden Kernumwandlungen:
> a) $\alpha$-Zerfall von Radium: ${}^{226}_{88}\text{Ra} \to \dots + {}^4_2\text{He}$
> b) $\beta^-$-Zerfall von Cäsium: ${}^{137}_{55}\text{Cs} \to \dots + {}^0_{-1}e^- + \bar{\nu}_e$
> c) $\beta^+$-Zerfall von Fluor (PET-Diagnostik): ${}^{18}_{9}\text{F} \to \dots + {}^0_{+1}e^+ + \nu_e$

> [!success]- Lösung anzeigen
> a) ${}^{226}_{88}\text{Ra} \to \underline{\underline{{}^{222}_{86}\text{Rn}}} + {}^4_2\text{He}$ (Radon)
> b) ${}^{137}_{55}\text{Cs} \to \underline{\underline{{}^{137}_{56}\text{Ba}}} + {}^0_{-1}e^- + \bar{\nu}_e$ (Barium)
> c) ${}^{18}_{9}\text{F} \to \underline{\underline{{}^{18}_{8}\text{O}}} + {}^0_{+1}e^+ + \nu_e$ (Sauerstoff)

> [!question] Aufgabe 4: Massendefekt & Kernfusion
> Bei der Fusion von Deuterium ($m_D = 2.01355\text{ u}$) und Tritium ($m_T = 3.01550\text{ u}$) entsteht ein Heliumkern ($m_{\text{He}} = 4.00151\text{ u}$) und ein Neutron ($m_n = 1.00866\text{ u}$). Berechne die freiwerdende Energie pro Fusion in $\text{MeV}$.

> [!success]- Lösung anzeigen
> Massendefekt der Reaktion:
> $\Delta m = (m_D + m_T) - (m_{\text{He}} + m_n) = (2.01355 + 3.01550) - (4.00151 + 1.00866) = 5.02905 - 5.01017 = 0.01888\text{ u}$.
> Energie: $E = 0.01888 \cdot 931.5\text{ MeV} \approx \underline{\underline{17.6\text{ MeV}}}$.

> [!question] Aufgabe 5: Aktivität und Strahlendosis
> Ein $70\text{ kg}$ schwerer Mensch absorbiert durch ein Versehen $0.035\text{ J}$ an $\gamma$-Strahlung ($w_R = 1$).
> a) Berechne Energiedosis $D$ und Äquivalentdosis $H$.
> b) Wie hoch wäre die Äquivalentdosis $H$, wenn dieselbe Energie durch inkorporierte $\alpha$-Strahlung ($w_R = 20$) abgegeben worden wäre?

> [!success]- Lösung anzeigen
> **a)** $D = \frac{0.035\text{ J}}{70\text{ kg}} = 5.0 \cdot 10^{-4}\text{ Gy} = \underline{\underline{0.50\text{ mGy}}}$; $H = 1 \cdot 0.50\text{ mGy} = \underline{\underline{0.50\text{ mSv}}}$.
> **b)** $H = 20 \cdot 0.50\text{ mGy} = \underline{\underline{10.0\text{ mSv}}}$ (20-fach stärkere biologische Schädigung!).

---

## Active Recall (Selbsttest)

#flashcards

**Warum widerlegt der photoelektrische Effekt die klassische Wellentheorie des Lichts?** :: Klassisch müsste intensives rotes Licht irgendwann genug Energie akkumulieren, um Elektronen zu lösen. Experimentell bestimmt jedoch allein die *Frequenz* ($f > f_G$), ob Elektronen gelöst werden, und die Auslösung erfolgt verzögerungsfrei – was nur durch Photonen ($E = hf$) erklärbar ist.
**Wie berechnet sich die de-Broglie-Wellenlänge eines Teilchens?** :: $\lambda = \frac{h}{p} = \frac{h}{mv}$.
**Wie entstehen das kontinuierliche Spektrum und die scharfen Linien einer Röntgenröhre?** :: Kontinuum = Bremsstrahlung (Abbremsung von Elektronen an Atomkernen); scharfe Linien = charakteristische Strahlung (Elektronenübergänge zwischen inneren Schalen der Anodenatome).
**Was ist der Massendefekt eines Atomkerns?** :: Die Differenz zwischen der Summe der Massen der freien Nukleonen und der tatsächlichen (kleineren) Masse des gebundenen Kerns. Sie entspricht über $E = \Delta m c^2$ der Bindungsenergie.
**Warum setzen sowohl Kernspaltung schwerer Kerne als auch Kernfusion leichter Kerne Energie frei?** :: Weil die Bindungsenergie pro Nukleon bei mittelgrossen Kernen (um Eisen $^{56}\text{Fe}$) maximal ist. Beide Prozesse bewegen sich in Richtung höherer Bindungsenergie pro Nukleon.
**Wie hängen Zerfallskonstante $\lambda$ und Halbwertszeit $T_{1/2}$ zusammen?** :: $\lambda = \frac{\ln 2}{T_{1/2}}$.
**Warum ist $\alpha$-Strahlung ausserhalb des Körpers leicht abschirmbar, im Körperinneren (Inkorporation) aber extrem gefährlich?** :: Weil $\alpha$-Teilchen sehr schwer und doppelt geladen sind, geben sie ihre gesamte Energie auf kürzester Distanz ab (sehr hohes Ionisationsvermögen, $w_R = 20$). Aussen stoppt sie die oberste Hautschicht; innen zerstören sie direkt lebendes Zellgewebe/DNA.

---

## Vernetzungen

- **Physik intern:** [[04_Elektrostatik_und_Elektrischer_Strom]] (Energieeinheit $\text{eV}$, Beschleunigungsspannung), [[07_Geometrische_und_Wellenoptik]] (elektromagnetisches Spektrum, Welle-Teilchen-Dualismus).
- **Chemie:** [[01_Atombau_Orbitalmodell_und_PSE]] (Bohrsches Modell, Orbitalmodell, Isotope, Linienspektren).
- **Mathematik:** [[08_Folgen_Reihen_und_Wachstum]] (exponentielles Zerfallsgesetz, Halbwertszeit).
- **Geografie:** [[06_Wirtschaftsgeografie_Globalisierung_und_Ressourcen]] (Kernenergie, Endlagerung).
- **Prüfungstraining:** [[02_Probetest_Naturwissenschaften_Bio_Chemie_Physik]] | [[00_MOC_Physik]] | [[04_Vernetzung_Interdisziplinaer]]