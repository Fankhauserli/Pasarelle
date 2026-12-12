---
title: "06 Schwingungen, Wellen und Akustik"
subject: "Physik"
chapter: 6
tags:
  - passerelle2027
  - physik
  - schwingungen
  - wellen
  - akustik
  - doppler
bm_gap: "mittel"
status: "offen"
estimated_hours: 5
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
