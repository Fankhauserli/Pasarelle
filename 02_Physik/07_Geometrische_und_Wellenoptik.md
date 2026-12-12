---
title: "07 Geometrische und Wellenoptik"
subject: "Physik"
chapter: 7
tags:
  - passerelle2027
  - physik
  - optik
  - linsen
  - wellenoptik
  - interferenz
  - beugung
bm_gap: "hoch"
status: "offen"
estimated_hours: 6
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
