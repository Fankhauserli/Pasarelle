---
title: "06 Trigonometrie und Geometrie"
subject: "Mathematik"
chapter: 6
tags:
  - passerelle2027
  - mathematik
  - trigonometrie
  - geometrie
  - stereometrie
bm_gap: "niedrig"
status: "offen"
estimated_hours: 8
---

# 06 Trigonometrie und Geometrie

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP09_Mathematik_Vektorgeometrie_und_Stochastik|EP09: 3D-Vektorgeometrie & Stochastik]]
> ![[EP09_Mathematik_Vektorgeometrie_und_Stochastik.mp3]]

> [!abstract] 🖼️ Trigonometrie am Einheitskreis & Wachstumsmodelle
> ![[Grafik_Mathe_Trigonometrie_Wachstum.png]]

⬅️ [[05_Vektorgeometrie_im_Raum|05 Vektorgeometrie im Raum]] | 🏠 [[00_HOME_Passerelle_2027|Dashboard]] | 📐 [[00_MOC_Mathematik|MOC Mathematik]] | ➡️ [[07_Stochastik_Kombinatorik_und_Wahrscheinlichkeit|07 Stochastik]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> **Bekannt aus der TALS:** Rechtwinklige Dreiecke, Sinus-/Kosinussatz, Strahlensätze, Pythagoras sowie einfache Flächen- und Körperberechnungen sitzen aus der Technischen BM meist schon sehr gut!
> **Neu / vertieft an der Passerelle:** Sicherer Umgang mit dem **Einheitskreis** (Symmetriebeziehungen, exakte Sonderwerte ohne TR), **Bogenmass** als Standard der Analysis, **Additionstheoreme & Doppelwinkelformeln**, systematisches Lösen **trigonometrischer Gleichungen** (alle Lösungen im Intervall $[0; 2\pi[$ finden!) sowie das Kombinieren von Planimetrie/Stereometrie mit **Extremwertaufgaben** aus der Analysis.

---

## Lernziele (SMK-Richtlinien)

- [ ] Ich kann Winkel sicher zwischen Gradmass und Bogenmass umrechnen und die exakten trigonometrischen Werte für $0, \frac{\pi}{6}, \frac{\pi}{4}, \frac{\pi}{3}, \frac{\pi}{2}$ am Einheitskreis herleiten.
- [ ] Ich beherrsche Berechnungen im rechtwinkligen und allgemeinen Dreieck mit Pythagoras, Sinussatz, Kosinussatz und Flächenformel.
- [ ] Ich kenne wichtige trigonometrische Identitäten (trigonometrischer Pythagoras, Additionstheoreme, Doppelwinkelformeln) und kann sie zum Umformen und Lösen von Gleichungen einsetzen.
- [ ] Ich kann trigonometrische Gleichungen exakt und vollständig über einem vorgegebenen Intervall lösen.
- [ ] Ich beherrsche die Grundlagen der Planimetrie (Strahlensätze, Ähnlichkeit, Kreisgeometrie inkl. Satz des Thales, Peripherie-/Zentriwinkel) und Stereometrie (Prisma, Pyramide, Zylinder, Kegel, Kugel).

---

## 1. Einheitskreis, Bogenmass und exakte Werte

### 1.1 Gradmass vs. Bogenmass
Am Einheitskreis (Radius $r = 1$) entspricht ein Winkel $\alpha$ der Länge $x$ des zugehörigen Kreisbogens. Da der gesamte Umfang $U = 2\pi \cdot 1 = 2\pi$ beträgt, gilt:

$$360^\circ \widehat{=} 2\pi \quad \Longleftrightarrow \quad x_{\text{rad}} = \frac{\pi}{180^\circ} \cdot \alpha^\circ \quad \text{und} \quad \alpha^\circ = \frac{180^\circ}{\pi} \cdot x_{\text{rad}}$$

### 1.2 Definition am Einheitskreis
Ein Punkt $P(\cos\varphi \mid \sin\varphi)$ auf dem Einheitskreis liefert die Definition für **alle** Winkel $\varphi \in \mathbb{R}$:
- $\cos\varphi$ = **$x$-Koordinate** von $P$
- $\sin\varphi$ = **$y$-Koordinate** von $P$
- $\tan\varphi = \dfrac{\sin\varphi}{\cos\varphi}$ = Steigung der Ursprungsgeraden durch $P$.

Aus $x^2 + y^2 = 1$ folgt sofort der **trigonometrische Pythagoras**:
$$\sin^2(\varphi) + \cos^2(\varphi) = 1$$

### 1.3 Exakte Sonderwerte (Auswendig-Merktabelle!)

| Grad $\alpha$ | $0^\circ$ | $30^\circ$ | $45^\circ$ | $60^\circ$ | $90^\circ$ |
|---|---|---|---|---|---|
| **Bogenmass $x$** | $0$ | $\dfrac{\pi}{6}$ | $\dfrac{\pi}{4}$ | $\dfrac{\pi}{3}$ | $\dfrac{\pi}{2}$ |
| $\sin(x)$ | $\frac{\sqrt{0}}{2} = 0$ | $\frac{\sqrt{1}}{2} = \frac{1}{2}$ | $\frac{\sqrt{2}}{2}$ | $\frac{\sqrt{3}}{2}$ | $\frac{\sqrt{4}}{2} = 1$ |
| $\cos(x)$ | $1$ | $\frac{\sqrt{3}}{2}$ | $\frac{\sqrt{2}}{2}$ | $\frac{1}{2}$ | $0$ |
| $\tan(x)$ | $0$ | $\frac{1}{\sqrt{3}} = \frac{\sqrt{3}}{3}$ | $1$ | $\sqrt{3}$ | n. def. |

**Symmetrien am Einheitskreis (entscheidend für trigonometrische Gleichungen!):**
- $\sin(-\varphi) = -\sin\varphi$ (ungerade), $\quad \cos(-\varphi) = \cos\varphi$ (gerade).
- **Supplementwinkel:** $\sin(\pi - \varphi) = \sin\varphi$ (zweite Lösung für Sinus!), $\quad \cos(\pi - \varphi) = -\cos\varphi$.
- **Gegenwinkel:** $\cos(2\pi - \varphi) = \cos\varphi$ (zweite Lösung für Kosinus!).

---

## 2. Dreiecksberechnungen (Trigonometrie)

### 2.1 Rechtwinkliges Dreieck ($\gamma = 90^\circ$)
- $\sin\alpha = \frac{\text{Gegenkathete}}{\text{Hypotenuse}} = \frac{a}{c}$, $\quad \cos\alpha = \frac{\text{Ankathete}}{\text{Hypotenuse}} = \frac{b}{c}$, $\quad \tan\alpha = \frac{\text{Gegenkathete}}{\text{Ankathete}} = \frac{a}{b}$.
- Satz des Pythagoras: $a^2 + b^2 = c^2$; Höhensatz: $h_c^2 = p \cdot q$; Kathetensatz: $a^2 = c \cdot p, \; b^2 = c \cdot q$.

### 2.2 Allgemeines Dreieck ($a, b, c$ gegenüber $\alpha, \beta, \gamma$)

> [!info] Sinussatz, Kosinussatz und Flächenformel
> - **Sinussatz:** $\dfrac{a}{\sin\alpha} = \dfrac{b}{\sin\beta} = \dfrac{c}{\sin\gamma} = 2R$ ($R$: Umkreisradius)
> - **Kosinussatz:**
>   $$c^2 = a^2 + b^2 - 2ab \cos\gamma \quad (\text{analog für } a^2 \text{ und } b^2)$$
> - **Trigonometrische Flächenformel:** $A = \dfrac{1}{2} a b \sin\gamma = \dfrac{1}{2} b c \sin\alpha = \dfrac{1}{2} a c \sin\beta$.

```mermaid
flowchart TD
    D["Allgemeines Dreieck (3 Groessen gegeben)"] --> F1{"Sind 3 Seiten (SSS) oder 2 Seiten + eingeschl. Winkel (SWS) gegeben?"}
    F1 -->|"Ja"| KS["Kosinussatz anwenden"]
    F1 -->|"Nein"| F2{"Gegenueberliegendes Paar (z.B. a und alpha) bekannt?"}
    F2 -->|"Ja"| SS["Sinussatz anwenden (Bei SSW: 2. Loesung 180-beta pruefen!)"]
    F2 -->|"Nein (Winkelsumme)"| WS["3. Winkel ueber alpha+beta+gamma = 180 Grad, dann Sinussatz"]
```

> [!warning] Häufiger Prüfungsfehler: Der Zweideutige Fall (SSW) beim Sinussatz!
> Berechnet man mit dem Sinussatz einen Winkel $\beta$ aus $\sin\beta = k$, liefert der Taschenrechner mit $\arcsin(k)$ **nur den spitzen Winkel** $\beta_1 \in ]0^\circ; 90^\circ[$.
> Da $\sin(180^\circ - \beta_1) = \sin(\beta_1)$ gilt, muss **immer geprüft werden**, ob auch der stumpfe Winkel $\beta_2 = 180^\circ - \beta_1$ zulässig ist (d. h. $\alpha + \beta_2 < 180^\circ$)!

---

## 3. Additionstheoreme und trigonometrische Gleichungen

### 3.1 Additionstheoreme & Doppelwinkelformeln (stehen im Fundamentum!)
- $\sin(\alpha \pm \beta) = \sin\alpha\cos\beta \pm \cos\alpha\sin\beta$
- $\cos(\alpha \pm \beta) = \cos\alpha\cos\beta \mp \sin\alpha\sin\beta$
- **Doppelwinkel ($\alpha = \beta$):**
  - $\sin(2\alpha) = 2\sin\alpha\cos\alpha$
  - $\cos(2\alpha) = \cos^2\alpha - \sin^2\alpha = 2\cos^2\alpha - 1 = 1 - 2\sin^2\alpha$

### 3.2 Lösen trigonometrischer Gleichungen
Standardstrategien für Gleichungen im Intervall $[0; 2\pi[$:
1. **Grundform $\sin(u) = c$ (mit $|c| \le 1$):**
   Basislösung $u_1 = \arcsin(c)$, zweite Lösung $u_2 = \pi - u_1$. Alle Lösungen: $u_1 + 2k\pi$ und $u_2 + 2k\pi$ ($k \in \mathbb{Z}$).
2. **Grundform $\cos(u) = c$ (mit $|c| \le 1$):**
   Basislösung $u_1 = \arccos(c)$, zweite Lösung $u_2 = -u_1$ (bzw. $2\pi - u_1$). Alle Lösungen: $\pm u_1 + 2k\pi$ ($k \in \mathbb{Z}$).
3. **Gemischte Funktionen ($\sin$ und $\cos$):** Mit $\sin^2 x + \cos^2 x = 1$ auf **eine** Funktion umformen (führt oft auf eine quadratische Gleichung in $\sin x$ oder $\cos x$ via Substitution!) oder ausklammern (Satz vom Nullprodukt).

---

## 4. Planimetrie und Stereometrie

### 4.1 Planimetrie-Grundlagen
- **Ähnlichkeit & Strahlensätze:** Werden zwei von $Z$ ausgehende Strahlen von Parallelen $g \parallel h$ geschnitten, so verhalten sich:
  - *1. Strahlensatz:* Abschnitte auf einem Strahl wie entsprechende Abschnitte auf dem anderen Strahl.
  - *2. Strahlensatz:* Parallelenabschnitte wie die von $Z$ aus gemessenen Strahlenabschnitte!
  - *Skalierung ähnlicher Figuren (Streckfaktor $k$):* Längen $\propto k$, Flächen $\propto k^2$, Volumina $\propto k^3$.
- **Kreisgeometrie:**
  - **Satz des Thales:** Jeder Winkel über dem Durchmesser $AB$ auf dem Halbkreis ist $90^\circ$.
  - **Zentriwinkel–Peripheriewinkel-Satz:** Der Zentriwinkel (Mittelpunktswinkel) über einer Sehne ist doppelt so gross wie der Peripheriewinkel (Umfangswinkel) über demselben Bogen.
  - **Kreissektor** (Winkel $\varphi$ im Bogenmass): Bogenlänge $b = r \cdot \varphi$, Sektorfläche $A = \frac{1}{2} r^2 \varphi$.

### 4.2 Stereometrie-Formelsammlung (Körper)

| Körper | Volumen $V$ | Oberfläche $O$ / Mantelfläche $M$ |
|---|---|---|
| **Prisma** (Grundfläche $G$, Höhe $h$) | $V = G \cdot h$ | $O = 2G + M$ |
| **Pyramide** (Grundfläche $G$, Höhe $h$) | $V = \dfrac{1}{3} G \cdot h$ | $O = G + M$ |
| **Kreiszylinder** (Radius $r$, Höhe $h$) | $V = \pi r^2 h$ | $M = 2\pi r h$; $\quad O = 2\pi r^2 + 2\pi r h$ |
| **Kreiskegel** (Radius $r$, Höhe $h$, Mantellinie $s = \sqrt{r^2+h^2}$) | $V = \dfrac{1}{3}\pi r^2 h$ | $M = \pi r s$; $\quad O = \pi r^2 + \pi r s$ |
| **Kugel** (Radius $r$) | $V = \dfrac{4}{3}\pi r^3$ | $O = 4\pi r^2$ |

*(Merke: Alle «spitzen» Körper – Pyramide und Kegel – haben den Faktor $\frac{1}{3}$ im Volumen!)*

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Trigonometrische Gleichung mit Substitution
> **Aufgabe:** Bestimme alle Lösungen von $2\cos^2(x) + \sin(x) - 1 = 0$ im Intervall $[0; 2\pi[$.
>
> **Lösung:**
> 1. $\cos^2(x)$ mittels $\cos^2(x) = 1 - \sin^2(x)$ ersetzen:
>    $$2\big(1 - \sin^2(x)\big) + \sin(x) - 1 = 0 \iff -2\sin^2(x) + \sin(x) + 1 = 0 \iff 2\sin^2(x) - \sin(x) - 1 = 0$$
> 2. Substitution $u = \sin(x)$:
>    $$2u^2 - u - 1 = 0 \implies u_{1,2} = \frac{1 \pm \sqrt{1 + 8}}{4} = \frac{1 \pm 3}{4} \implies u_1 = 1, \quad u_2 = -\frac{1}{2}$$
> 3. Rücksubstitution auf $[0; 2\pi[$:
>    - $\sin(x) = 1 \implies x_1 = \frac{\pi}{2}$.
>    - $\sin(x) = -\frac{1}{2}$ (3. und 4. Quadrant, Referenzwinkel $\frac{\pi}{6}$):
>      $x_2 = \pi + \frac{\pi}{6} = \frac{7\pi}{6}$ und $x_3 = 2\pi - \frac{\pi}{6} = \frac{11\pi}{6}$.
> 4. **Lösungsmenge:** $\mathbb{L} = \left\{\frac{\pi}{2};\; \frac{7\pi}{6};\; \frac{11\pi}{6}\right\}$.

> [!example] Musterbeispiel 2: Allgemeines Dreieck (Zweideutiger Fall SSW)
> **Aufgabe:** In einem Dreieck sind $a = 6\,\text{cm}$, $b = 8\,\text{cm}$ und $\alpha = 40^\circ$ gegeben. Berechne alle möglichen Winkel $\beta$ und $\gamma$.
>
> **Lösung:**
> Mit dem Sinussatz:
> $$\frac{\sin\beta}{b} = \frac{\sin\alpha}{a} \implies \sin\beta = \frac{8 \cdot \sin(40^\circ)}{6} \approx 0.8571$$
> - **Lösung 1 (spitz):** $\beta_1 = \arcsin(0.8571) \approx 59.0^\circ \implies \gamma_1 = 180^\circ - 40^\circ - 59.0^\circ = 81.0^\circ$.
> - **Lösung 2 (stumpf):** $\beta_2 = 180^\circ - 59.0^\circ = 121.0^\circ$. Prüfung: $\alpha + \beta_2 = 40^\circ + 121.0^\circ = 161.0^\circ < 180^\circ$ $\implies$ **gültig!**
>   Dann ist $\gamma_2 = 180^\circ - 161.0^\circ = 19.0^\circ$.
> Es existieren also **zwei** verschiedene Dreiecke!

---

## Übungsaufgaben

> [!question] Aufgabe 1 (Trigonometrische Gleichung mit Doppelwinkel)
> Löse $\sin(2x) = \cos(x)$ exakt für $x \in [0; 2\pi[$.

> [!success]- Lösung anzeigen
> Doppelwinkelformel $\sin(2x) = 2\sin(x)\cos(x)$ einsetzen und alles auf eine Seite bringen (**nicht durch $\cos(x)$ dividieren**, sonst verliert man Lösungen!):
> $$2\sin(x)\cos(x) - \cos(x) = 0 \iff \cos(x)\big(2\sin(x) - 1\big) = 0$$
> Satz vom Nullprodukt:
> - $\cos(x) = 0 \implies x_1 = \frac{\pi}{2}, \; x_2 = \frac{3\pi}{2}$.
> - $2\sin(x) - 1 = 0 \iff \sin(x) = \frac{1}{2} \implies x_3 = \frac{\pi}{6}, \; x_4 = \frac{5\pi}{6}$.
>
> **Lösungsmenge:** $\mathbb{L} = \left\{\frac{\pi}{6};\; \frac{\pi}{2};\; \frac{5\pi}{6};\; \frac{3\pi}{2}\right\}$.

> [!question] Aufgabe 2 (Kosinussatz & Fläche)
> Ein Dreieck hat die Seitenlängen $a = 7\,\text{cm}$, $b = 9\,\text{cm}$ und $c = 12\,\text{cm}$. Berechne den grössten Innenwinkel und den Flächeninhalt.

> [!success]- Lösung anzeigen
> Der grösste Winkel liegt der längsten Seite $c = 12$ gegenüber ($\gamma$).
> Kosinussatz nach $\cos\gamma$ umstellen:
> $$\cos\gamma = \frac{a^2 + b^2 - c^2}{2ab} = \frac{49 + 81 - 144}{2 \cdot 7 \cdot 9} = \frac{-14}{126} = -\frac{1}{9} \implies \gamma = \arccos\!\left(-\frac{1}{9}\right) \approx 96.38^\circ$$
> Flächeninhalt:
> $$A = \frac{1}{2} a b \sin\gamma = \frac{1}{2} \cdot 7 \cdot 9 \cdot \sin(96.38^\circ) \approx 31.30\,\text{cm}^2$$

> [!question] Aufgabe 3 (Stereometrie – Kegel aus Kreissektor)
> Aus einem Halbkreis mit Radius $R = 10\,\text{cm}$ wird durch Zusammenkleben der geraden Kanten ein gerader Kreiskegel geformt. Berechne Radius $r$, Höhe $h$ und Volumen $V$ des Kegels.

> [!success]- Lösung anzeigen
> - Die Mantellinie des Kegels ist der Radius des Halbkreises: $s = R = 10\,\text{cm}$.
> - Der Grundkreisumfang des Kegels entspricht der Bogenlänge des Halbkreises:
>   $$2\pi r = \pi R \implies r = \frac{R}{2} = 5\,\text{cm}$$
> - Höhe mit Pythagoras: $h = \sqrt{s^2 - r^2} = \sqrt{100 - 25} = \sqrt{75} = 5\sqrt{3} \approx 8.66\,\text{cm}$.
> - Volumen: $V = \frac{1}{3}\pi r^2 h = \frac{1}{3}\pi \cdot 25 \cdot 5\sqrt{3} = \frac{125\sqrt{3}}{3}\pi \approx 226.7\,\text{cm}^3$.

> [!question] Aufgabe 4 (Ähnlichkeit & Skalierung)
> Eine Pyramide wird auf halber Höhe parallel zur Grundfläche abgeschnitten. Welchen Anteil am Gesamtvolumen hat die obere kleine Spitze, und welchen Anteil der untere Pyramidenstumpf?

> [!success]- Lösung anzeigen
> Die obere kleine Pyramide ist ähnlich zur grossen Pyramide mit dem Längen-Streckfaktor $k = \frac{1}{2}$.
> Da Volumina mit $k^3$ skalieren, hat die obere Spitze das Volumen:
> $$V_{\text{Spitze}} = k^3 \cdot V_{\text{ges}} = \left(\frac{1}{2}\right)^3 V_{\text{ges}} = \frac{1}{8} V_{\text{ges}} = 12.5\,\%$$
> Der untere Pyramidenstumpf umfasst folglich die restlichen $\frac{7}{8} = 87.5\,\%$ des Gesamtvolumens!

---

## Active Recall (Selbsttest)

#flashcards

**Warum darf man bei $\sin(2x) = \cos(x)$ nicht einfach beide Seiten durch $\cos(x)$ teilen?** :: Weil $\cos(x) = 0$ sein kann; durch Division würde man alle Lösungen mit $\cos(x) = 0$ ($x = \frac{\pi}{2}, \frac{3\pi}{2}$) verlieren. Korrekt ist Ausklammern!
**Wie rechnet man $\frac{5\pi}{6}$ ins Gradmass um?** :: $\frac{5\pi}{6} \cdot \frac{180^\circ}{\pi} = 5 \cdot 30^\circ = 150^\circ$.
**Wann verwendet man im allgemeinen Dreieck den Kosinussatz statt des Sinussatzes?** :: Wenn alle drei Seiten (SSS) oder zwei Seiten und der eingeschlossene Winkel (SWS) gegeben sind (kein gegenüberliegendes Paar bekannt).
**Was besagt der Satz des Thales?** :: Liegt der Punkt $C$ eines Dreiecks $ABC$ auf dem Halbkreis über dem Durchmesser $AB$, so ist der Winkel bei $C$ ein rechter Winkel ($90^\circ$).
**Wie ändern sich Oberfläche und Volumen einer Kugel, wenn man ihren Radius verdreifacht?** :: Die Oberfläche verneunfacht sich ($k^2 = 3^2 = 9$), das Volumen versiebenundzwanzigfacht sich ($k^3 = 3^3 = 27$).
**Wie lautet $\sin(2\alpha)$ gemäss Doppelwinkelformel?** :: $\sin(2\alpha) = 2\sin(\alpha)\cos(\alpha)$.

---

## Vernetzungen

- **Innerhalb der Mathematik:**
  - Rückbezug: [[02_Funktionen_und_Funktionsklassen]] (trigonometrische Funktionen im Bogenmass), [[04_Integralrechnung_und_Flaechen]] (Herleitung von Kegel- und Kugelvolumen durch Rotation), [[05_Vektorgeometrie_im_Raum]] (Skalarprodukt als Verallgemeinerung des Kosinussatzes).
- **Interdisziplinär:**
  - Physik: [[01_Kinematik_und_Dynamik_Mechanik]] (Kräftezerlegung an der schiefen Ebene mit $\sin/\cos$), [[06_Schwingungen_Wellen_und_Akustik]] (Additionstheoreme bei Interferenz und Schwebungen von Wellen).
  - Überblick: [[00_MOC_Mathematik]] | [[04_Vernetzung_Interdisziplinaer]]
