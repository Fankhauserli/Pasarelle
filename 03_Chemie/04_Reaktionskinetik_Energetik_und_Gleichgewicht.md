---
title: "Reaktionskinetik, Energetik und Chemisches Gleichgewicht"
subject: "Chemie"
chapter: 4
tags:
  - passerelle2027
  - chemie
  - thermodynamik
  - kinetik
  - gleichgewicht
  - le-chatelier
bm_gap: "hoch"
status: "offen"
estimated_hours: 14
---

[[03_Stoechiometrie_und_Chemische_Reaktionen|⬅️ Kapitel 3: Stöchiometrie]] | [[00_MOC_Chemie|🧪 MOC Chemie]] | [[00_HOME_Passerelle_2027|🏠 Home]] | [[05_Saeuren_Basen_pH_und_Puffer|Kapitel 5: Säuren, Basen & Puffer ➡️]]

# 4. Reaktionskinetik, Energetik und Chemisches Gleichgewicht

> [!tip] 🎧 Passenden Audio-Podcast anhören: [[EP12_Chemie_Atombau_Bindungen_und_Gleichgewicht|EP12: Atombau, VSEPR & Gleichgewicht]]
> ![[EP12_Chemie_Atombau_Bindungen_und_Gleichgewicht.mp3]]

> [!abstract] 🖼️ Aktivierungsenergie mit/ohne Katalysator & Reaktionsenthalpie ΔH
> ![[Grafik_Chemie_Katalysator_Bohr.png]]

> [!tip] GIBB Technische BM (TALS) Kontext
> Aus der Physik kennst du Energieerhaltung, Wärmeenergie und Temperatur. In der Chemie kommen drei zentrale Fragen hinzu, die streng voneinander getrennt werden müssen:
> 1. **Energetik / Thermodynamik:** *Läuft eine Reaktion freiwillig ab und setzt sie Energie frei?* ($\Delta H, \Delta S, \Delta G$)
> 2. **Kinetik:** *Wie schnell läuft sie ab?* (Aktivierungsenergie $E_A$, Katalysator)
> 3. **Chemisches Gleichgewicht:** *Wie weit läuft eine umkehrbare Reaktion ab?* (Massenwirkungsgesetz $K_c$, Prinzip von Le Chatelier).
> Diese drei Konzepte sind **hochgradig prüfungsrelevant** (inklusive Haber-Bosch-Verfahren) und bilden das direkte Fundament für die Kapitel Säure-Base und Elektrochemie.

## Lernziele (SMK-Richtlinien)
- [ ] Exotherme ($\Delta H < 0$) und endotherme ($\Delta H > 0$) Reaktionen definieren, in Energiediagrammen darstellen und Reaktionsenthalpien $\Delta_R H^0$ mithilfe des Satzes von Hess aus Standardbildungsenthalpien $\Delta_f H^0$ berechnen.
- [ ] Die Entropie $S$ (Mass für Unordnung/Wahrscheinlichkeit) qualitativ beurteilen und mittels der Gibbs-Helmholtz-Gleichung ($\Delta G = \Delta H - T\Delta S$) entscheiden, ob eine Reaktion exergonisch (freiwillig) oder endergonisch ist.
- [ ] Die Stosstheorie, den Begriff der Aktivierungsenergie $E_A$ und die Wirkungsweise von Katalysatoren (Senkung von $E_A$ ohne Änderung von $\Delta H$ und Gleichgewichtslage) erklären.
- [ ] Die Einflussfaktoren auf die Reaktionsgeschwindigkeit (Konzentration, Temperatur / RGT-Regel, Zerteilungsgrad, Katalysator) begründen.
- [ ] Das dynamische chemische Gleichgewicht erklären, das Massenwirkungsgesetz (MWG, $K_c$) aufstellen und Gleichgewichtskonzentrationen berechnen.
- [ ] Mithilfe des Prinzips von Le Chatelier vorhersagen, wie sich Konzentrations-, Druck- und Temperaturänderungen auf ein Gleichgewicht (z. B. Haber-Bosch-Verfahren) auswirken.

---

## 4.1 Chemische Energetik (Thermodynamik)

### Reaktionsenthalpie $\Delta_R H$ und Satz von Hess
Die **Enthalpie $H$** ist der Wärmeinhalt eines Systems bei konstantem Druck. Die **Reaktionsenthalpie** $\Delta_R H = H_{\text{Produkte}} - H_{\text{Edukte}}$ (in $\text{kJ}\,\text{mol}^{-1}$) gibt an, wie viel Wärme bei der Reaktion umgesetzt wird:
- **Exotherm ($\Delta_R H < 0$):** System gibt Wärme an die Umgebung ab (Umgebung wird wärmer); Produkte sind energieärmer als Edukte.
- **Endotherm ($\Delta_R H > 0$):** System nimmt Wärme aus der Umgebung auf (Umgebung kühlt ab); Produkte sind energiereicher als Edukte.

> [!info] Satz von Hess (Wegunabhängigkeit der Reaktionsenthalpie)
> Die Reaktionsenthalpie $\Delta_R H$ hängt **nur vom Anfangszustand (Edukte) und Endzustand (Produkte)** ab, nicht vom Reaktionsweg oder von Zwischenstufen.
> Berechnung aus tabellierten **Standardbildungsenthalpien** $\Delta_f H^0$ (Bildung von $1\,\text{mol}$ Verbindung aus den Elementen im stabilsten Zustand bei $25\,^\circ\text{C}$, $101{,}3\,\text{kPa}$; für reine Elemente in ihrer stabilsten Form gilt $\Delta_f H^0 = 0$!):
> $$\Delta_R H^0 = \sum \nu_i \cdot \Delta_f H^0(\text{Produkte}) - \sum \nu_j \cdot \Delta_f H^0(\text{Edukte})$$
> *(Merksatz: «Produkte minus Edukte» – und die stöchiometrischen Koeffizienten $\nu$ nicht vergessen!)*

### Entropie $\Delta S$ und Freie Enthalpie (Gibbs-Energie) $\Delta G$
Warum laufen manche endotherme Prozesse (z. B. Schmelzen von Eis bei $20\,^\circ\text{C}$ oder Lösen von Ammoniumnitrat in Wasser) trotzdem freiwillig ab? Weil es neben dem Streben nach Energieminimum ($\Delta H < 0$) eine zweite Triebkraft gibt: das Streben nach maximaler **Entropie $S$** (Unordnung / Anzahl möglicher Verteilungszustände, Einheit $\text{J}\,\text{mol}^{-1}\,\text{K}^{-1}$).
- **$\Delta_R S > 0$ (Entropie nimmt zu):** Übergang fest $\to$ flüssig $\to$ gasförmig; Zunahme der Anzahl Gasmoleküle bei einer Reaktion; Lösen eines Salzes.
- **$\Delta_R S < 0$ (Entropie nimmt ab):** Kondensation/Gefrieren; Abnahme der Anzahl Gasmoleküle (z. B. $\text{N}_2 + 3\,\text{H}_2 \to 2\,\text{NH}_3$: $4\,\text{mol Gas} \to 2\,\text{mol Gas}$).

Beide Triebkräfte vereint die **Gibbs-Helmholtz-Gleichung**:
$$\Delta_R G = \Delta_R H - T \cdot \Delta_R S$$
- **$\Delta_R G < 0$ (exergonisch):** Reaktion läuft bei dieser Temperatur **freiwillig (spontan)** ab.
- **$\Delta_R G > 0$ (endergonisch):** Reaktion läuft **nicht** freiwillig ab (Rückreaktion ist freiwillig).
- **$\Delta_R G = 0$:** System befindet sich im **chemischen Gleichgewicht**.

| $\Delta H$ | $\Delta S$ | $\Delta G = \Delta H - T\Delta S$ | Freiwilligkeit der Reaktion |
| :---: | :---: | :---: | :--- |
| $-$ (exotherm) | $+$ (Unordnung steigt) | immer $-$ | **Bei jeder Temperatur freiwillig** (z. B. Verbrennung von Benzin) |
| $+$ (endotherm) | $-$ (Unordnung sinkt) | immer $+$ | **Bei keiner Temperatur freiwillig** (z. B. Photosynthese braucht Lichtenergie) |
| $-$ (exotherm) | $-$ (Unordnung sinkt) | $-$ bei tiefem $T$ | **Freiwillig bei tiefen Temperaturen** (z. B. Gefrieren von Wasser, Haber-Bosch) |
| $+$ (endotherm) | $+$ (Unordnung steigt) | $-$ bei hohem $T$ | **Freiwillig bei hohen Temperaturen** (z. B. Kalkbrennen $\text{CaCO}_3 \to \text{CaO} + \text{CO}_2$) |

> [!warning] Häufige Prüfungsfehler bei $\Delta G = \Delta H - T\Delta S$
> **Einheitenfalle!** $\Delta H$ ist in Tabellen fast immer in **$\text{kJ}\,\text{mol}^{-1}$** angegeben, $\Delta S$ jedoch in **$\text{J}\,\text{mol}^{-1}\,\text{K}^{-1}$**! Du musst $\Delta S$ zwingend durch $1000$ teilen (in $\text{kJ}\,\text{mol}^{-1}\,\text{K}^{-1}$), bevor du $\Delta G$ berechnest – sonst liegt dein Ergebnis um Faktor 1000 daneben!

---

## 4.2 Reaktionskinetik (Geschwindigkeit und Katalyse)

Die **Reaktionsgeschwindigkeit $v$** beschreibt die Konzentrationsänderung eines Stoffes pro Zeiteinheit:
$$v = -\frac{\Delta c(\text{Edukt})}{\Delta t} = +\frac{\Delta c(\text{Produkt})}{\Delta t} \quad \left[\text{mol}\,\text{L}^{-1}\,\text{s}^{-1}\right]$$

### Stosstheorie und Aktivierungsenergie $E_A$
Nach der **Stosstheorie** reagieren zwei Teilchen nur dann miteinander, wenn sie:
1. zusammenstossen,
2. die richtige räumliche Orientierung haben und
3. eine Mindestenergie besitzen, um bestehende Bindungen zu schwächen: die **Aktivierungsenergie $E_A$**.

Eine stark exotherme Reaktion (z. B. Knallgas $2\,\text{H}_2 + \text{O}_2 \to 2\,\text{H}_2\text{O}$) läuft bei Raumtemperatur nicht ab, weil sie **kinetisch gehemmt** ist ($E_A$ ist zu hoch; erst ein Funke liefert $E_A$).

### Vier Einflussfaktoren auf die Reaktionsgeschwindigkeit
1. **Konzentration (bei Gasen: Druck):** Höhere Konzentration $\implies$ mehr Teilchen pro Volumen $\implies$ höhere Stossfrequenz $\implies$ höhere Geschwindigkeit.
2. **Zerteilungsgrad (bei Feststoffen):** Grössere Oberfläche (Pulver statt Block) $\implies$ mehr Kontaktfläche $\implies$ schnellere Reaktion (Staubexplosion!).
3. **Temperatur:** Höhere Temperatur $\implies$ Teilchen bewegen sich schneller UND der Anteil an Teilchen mit Energie $\ge E_A$ steigt exponentiell (Maxwell-Boltzmann-Verteilung). **RGT-Regel** (*Reaktionsgeschwindigkeit-Temperatur-Regel*): Eine Temperaturerhöhung um $10\,\text{K}$ erhöht die Reaktionsgeschwindigkeit um den Faktor $2$ bis $4$.
4. **Katalysator:** Ein Stoff, der die Reaktionsgeschwindigkeit erhöht, indem er einen **alternativen Reaktionsweg mit tieferer Aktivierungsenergie $E_A$** ermöglicht, und am Ende unverbraucht aus der Reaktion hervorgeht.
   - **Wichtig:** Ein Katalysator verändert **weder $\Delta_R H$ noch $\Delta_R G$ noch die Lage des chemischen Gleichgewichts**! Er sorgt nur dafür, dass das Gleichgewicht *schneller* erreicht wird (er beschleunigt Hin- und Rückreaktion im selben Verhältnis).

```mermaid
flowchart LR
    E["Edukte"] -->|"Ohne Kat: hohe EA"| U1["Uebergangszustand (hohe Energie)"]
    U1 --> P["Produkte (Delta H bleibt identisch!)"]
    E -->|"Mit Katalysator: tiefe EA"| U2["Alternativer Uebergangszustand (tiefe Energie)"]
    U2 --> P
```

---

## 4.3 Chemisches Gleichgewicht, MWG und Prinzip von Le Chatelier

Viele chemische Reaktionen sind **umkehrbar (reversibel)**: $\text{A} + \text{B} \rightleftharpoons \text{C} + \text{D}$.
Zu Beginn läuft nur die Hinreaktion schnell ab ($v_{\text{hin}}$ gross, $v_{\text{rück}} = 0$). Mit zunehmender Produktkonzentration wird die Rückreaktion schneller und die Hinreaktion langsamer.

> [!info] Dynamisches chemisches Gleichgewicht und Massenwirkungsgesetz (MWG)
> Im **chemischen Gleichgewicht** gilt:
> $$v_{\text{hin}} = v_{\text{rück}} > 0$$
> Die makroskopischen Konzentrationen bleiben **konstant** (aber nicht unbedingt gleich gross!), während auf Teilchenebene Hin- und Rückreaktion mit gleicher Geschwindigkeit weiterlaufen (dynamisch).
>
> Für die allgemeine homogene Reaktion $a\,\text{A} + b\,\text{B} \rightleftharpoons c\,\text{C} + d\,\text{D}$ gilt das **Massenwirkungsgesetz (MWG)**:
> $$K_c = \frac{c(\text{C})^c \cdot c(\text{D})^d}{c(\text{A})^a \cdot c(\text{B})^b}$$
> - **Produkte im Zähler, Edukte im Nenner**, jeweils potenziert mit dem stöchiometrischen Koeffizienten!
> - **Feststoffe $(s)$ und reine Flüssigkeiten $(l)$** (wie $\text{H}_2\text{O}$ als Lösungsmittel) haben eine konstante Konzentration und werden **NICHT** ins MWG aufgenommen!
> - $K_c$ hängt **ausschliesslich von der Temperatur** ab!
> - **Interpretation von $K_c$:**
>   - $K_c \gg 1$: Gleichgewicht liegt weit auf der **Produktseite**.
>   - $K_c \ll 1$: Gleichgewicht liegt weit auf der **Eduktseite**.
>   - $K_c \approx 1$: Edukte und Produkte liegen in vergleichbaren Mengen vor.

### Prinzip von Le Chatelier (Prinzip des kleinsten Zwangs)
> *«Übt man auf ein im Gleichgewicht befindliches System einen äusseren Zwang aus (Änderung von Konzentration, Druck oder Temperatur), so verschiebt sich das Gleichgewicht so, dass es dem Zwang ausweicht.»*

| Äusserer Zwang | Ausweichreaktion des Systems | Auswirkung auf $K_c$ |
| :--- | :--- | :---: |
| **Konzentration eines Edukts erhöhen** (oder Produkt entfernen) | Verschiebung nach **rechts** (mehr Produkte werden gebildet) | $K_c$ bleibt **konstant** |
| **Druck erhöhen** (Volumen verkleinern, nur bei Gasen!) | Verschiebung auf die Seite mit der **kleineren Anzahl Gasmoleküle** ($\sum \nu_{\text{Gas}}$ kleiner) | $K_c$ bleibt **konstant** |
| **Temperatur erhöhen** (Wärme zuführen) | Verschiebung in Richtung der **endothermen** Reaktion (Wärme wird verbraucht) | **$K_c$ ändert sich!** |
| **Temperatur senken** (Wärme entziehen) | Verschiebung in Richtung der **exothermen** Reaktion (Wärme wird nachgeliefert) | **$K_c$ ändert sich!** |
| **Katalysator zugeben** | **Keine Verschiebung!** Gleichgewicht wird lediglich schneller erreicht. | $K_c$ bleibt **konstant** |

### Paradebeispiel: Das Haber-Bosch-Verfahren (Ammoniaksynthese)
$$\text{N}_2\,(g) + 3\,\text{H}_2\,(g) \rightleftharpoons 2\,\text{NH}_3\,(g) \qquad \Delta_R H^0 = -92\,\text{kJ}\,\text{mol}^{-1} \text{ (exotherm)}$$
- **Druck:** Links $4\,\text{mol Gas}$, rechts $2\,\text{mol Gas}$ $\implies$ **Hoher Druck** ($200\text{–}300\,\text{bar}$) verschiebt das Gleichgewicht nach rechts (höhere Ausbeute) UND erhöht die Reaktionsgeschwindigkeit.
- **Temperatur (Kompromiss!):** Weil die Hinreaktion **exotherm** ist, wäre nach Le Chatelier eine *tiefe* Temperatur optimal für hohe Ausbeute. Bei tiefer Temperatur ist die Reaktion aber wegen der starken $\text{N}\equiv\text{N}$-Dreifachbindung viel zu **langsam** (Kinetik!). Daher wählt man einen Kompromiss von **$450\text{–}500\,^\circ\text{C}$** in Kombination mit einem **Eisen-Katalysator** ($\alpha\text{-Fe}$).
- **Konzentration:** Gebildetes $\text{NH}_3$ wird durch Abkühlen laufend verflüssigt und **entfernt**, sodass das Gleichgewicht permanent nach rechts nachgezogen wird.

---

## Musterbeispiele

> [!example] Musterbeispiel 1: Satz von Hess und Gibbs-Energie (Kalkbrennen)
> Für das Kalkbrennen $\text{CaCO}_3\,(s) \longrightarrow \text{CaO}\,(s) + \text{CO}_2\,(g)$ sind gegeben:
> $\Delta_f H^0(\text{CaCO}_3) = -1207\,\text{kJ}\,\text{mol}^{-1}$, $\Delta_f H^0(\text{CaO}) = -635\,\text{kJ}\,\text{mol}^{-1}$, $\Delta_f H^0(\text{CO}_2) = -394\,\text{kJ}\,\text{mol}^{-1}$ sowie $\Delta_R S^0 = +160\,\text{J}\,\text{mol}^{-1}\,\text{K}^{-1}$.
> a) Berechne $\Delta_R H^0$.
> b) Ab welcher Temperatur (in $^\circ\text{C}$) läuft die Reaktion freiwillig ab?
>
> **Lösung:**
> a) **Satz von Hess (Produkte minus Edukte):**
>    $$\Delta_R H^0 = \left[(-635) + (-394)\right] - (-1207) = -1029 + 1207 = \mathbf{+178\,\text{kJ}\,\text{mol}^{-1}} \text{ (endotherm)}$$
> b) **Kipptemperatur** ($\Delta_R G = 0$, Achtung Einheit von $\Delta_R S^0 = +0{,}160\,\text{kJ}\,\text{mol}^{-1}\,\text{K}^{-1}$!):
>    $$0 = \Delta_R H^0 - T \cdot \Delta_R S^0 \implies T = \frac{\Delta_R H^0}{\Delta_R S^0} = \frac{178\,\text{kJ}\,\text{mol}^{-1}}{0{,}160\,\text{kJ}\,\text{mol}^{-1}\,\text{K}^{-1}} = 1112{,}5\,\text{K}$$
>    In Grad Celsius: $\vartheta = 1112{,}5 - 273{,}15 = \mathbf{839\,^\circ\text{C}}$.
>    Da $\Delta_R H > 0$ und $\Delta_R S > 0$, läuft das Kalkbrennen **oberhalb von $839\,^\circ\text{C}$** freiwillig ab.

> [!example] Musterbeispiel 2: Gleichgewichtskonzentrationen mit dem MWG (ICE-Tabelle)
> Für die Esterbildung $\text{Essigsäure (S)} + \text{Ethanol (A)} \rightleftharpoons \text{Ester (E)} + \text{Wasser (W)}$ beträgt $K_c = 4{,}0$.
> In einem $1\,\text{L}$-Gefäss werden je $1{,}00\,\text{mol}$ Essigsäure und $1{,}00\,\text{mol}$ Ethanol gemischt. Berechne alle Konzentrationen im Gleichgewicht.
>
> **Lösung:**
> *(Hinweis: Hier ist Wasser ein Reaktionsprodukt im homogenen organischen Gemisch, nicht das überschüssige Lösungsmittel – daher steht $c(\text{W})$ im MWG!)*
>
> | Stoff | Anfang ($c_0$) | Änderung ($\Delta c$) | Gleichgewicht ($c_{\text{GG}}$) |
> | :--- | :---: | :---: | :---: |
> | $\text{S}$ | $1{,}00$ | $-x$ | $1{,}00 - x$ |
> | $\text{A}$ | $1{,}00$ | $-x$ | $1{,}00 - x$ |
> | $\text{E}$ | $0$ | $+x$ | $x$ |
> | $\text{W}$ | $0$ | $+x$ | $x$ |
>
> Einsetzen ins MWG:
> $$K_c = \frac{c(\text{E}) \cdot c(\text{W})}{c(\text{S}) \cdot c(\text{A})} \implies 4{,}0 = \frac{x \cdot x}{(1{,}00 - x)^2} = \left(\frac{x}{1{,}00 - x}\right)^2$$
> Wurzel ziehen (positive Lösung, da $0 < x < 1$):
> $$2{,}0 = \frac{x}{1{,}00 - x} \implies 2{,}0 - 2{,}0x = x \implies 3{,}0x = 2{,}0 \implies x = \mathbf{0{,}667\,\text{mol}\,\text{L}^{-1}}$$
> Im Gleichgewicht gilt: $c(\text{E}) = c(\text{W}) = \mathbf{0{,}67\,\text{mol}\,\text{L}^{-1}}$ und $c(\text{S}) = c(\text{A}) = \mathbf{0{,}33\,\text{mol}\,\text{L}^{-1}}$ (67 % Ausbeute).

---

## Übungsaufgaben

> [!question] Aufgabe 1: Verbrennungsenthalpie von Methan
> Berechne die Standardreaktionsenthalpie $\Delta_R H^0$ für die vollständige Verbrennung von $1\,\text{mol}$ Methan ($\text{CH}_4\,(g) + 2\,\text{O}_2\,(g) \to \text{CO}_2\,(g) + 2\,\text{H}_2\text{O}\,(l)$).
> Gegeben: $\Delta_f H^0(\text{CH}_4) = -75\,\text{kJ}\,\text{mol}^{-1}$, $\Delta_f H^0(\text{CO}_2) = -394\,\text{kJ}\,\text{mol}^{-1}$, $\Delta_f H^0(\text{H}_2\text{O}\,(l)) = -286\,\text{kJ}\,\text{mol}^{-1}$.

> [!success]- Lösung anzeigen
> $\Delta_f H^0(\text{O}_2) = 0$ (Element im Standardzustand).
> $$\Delta_R H^0 = \left[1\cdot(-394) + 2\cdot(-286)\right] - \left[1\cdot(-75) + 2\cdot 0\right] = (-394 - 572) + 75 = \mathbf{-891\,\text{kJ}\,\text{mol}^{-1}}$$
> Die Verbrennung ist stark exotherm.

> [!question] Aufgabe 2: Le Chatelier beim Boudouard-Gleichgewicht
> Gegeben ist das endotherme Gleichgewicht: $\text{C}\,(s) + \text{CO}_2\,(g) \rightleftharpoons 2\,\text{CO}\,(g)$ ($\Delta_R H^0 = +172\,\text{kJ}\,\text{mol}^{-1}$).
> a) Formuliere das Massenwirkungsgesetz $K_c$.
> b) Wie verschiebt sich das Gleichgewicht bei: (1) Temperaturerhöhung, (2) Druckerhöhung, (3) Zugabe von weiterem festem Kohlenstoff $\text{C}\,(s)$?

> [!success]- Lösung anzeigen
> a) Fester Kohlenstoff $\text{C}\,(s)$ steht **nicht** im MWG: $K_c = \dfrac{c(\text{CO})^2}{c(\text{CO}_2)}$.
> b)
>    - (1) **Temperaturerhöhung:** Verschiebung nach **rechts** (endotherme Richtung wird bevorzugt $\implies$ mehr $\text{CO}$).
>    - (2) **Druckerhöhung:** Links $1\,\text{mol Gas}$, rechts $2\,\text{mol Gas}$ $\implies$ Verschiebung nach **links** (weniger Gasmoleküle $\implies$ mehr $\text{CO}_2$).
>    - (3) **Zugabe von $\text{C}\,(s)$:** **Keine Verschiebung**, da Feststoffe keinen Einfluss auf die Gleichgewichtslage haben (solange überhaupt noch etwas $\text{C}$ vorhanden ist).

> [!question] Aufgabe 3: Berechnung von $K_c$
> Für die Reaktion $\text{H}_2\,(g) + \text{I}_2\,(g) \rightleftharpoons 2\,\text{HI}\,(g)$ wurden in einem $2{,}0\,\text{L}$-Gefäss zu Beginn $1{,}0\,\text{mol}$ $\text{H}_2$ und $1{,}0\,\text{mol}$ $\text{I}_2$ vorgelegt. Im Gleichgewicht misst man $1{,}6\,\text{mol}$ $\text{HI}$. Berechne $K_c$.

> [!success]- Lösung anzeigen
> - Anfangskonzentrationen (durch $2{,}0\,\text{L}$ teilen!): $c_0(\text{H}_2) = 0{,}50\,\text{mol}\,\text{L}^{-1}$, $c_0(\text{I}_2) = 0{,}50\,\text{mol}\,\text{L}^{-1}$.
> - Gleichgewichtskonzentration $\text{HI}$: $c(\text{HI}) = \dfrac{1{,}6\,\text{mol}}{2{,}0\,\text{L}} = 0{,}80\,\text{mol}\,\text{L}^{-1}$.
> - Laut Stöchiometrie ($1:1:2$) wurden je $\dfrac{0{,}80}{2} = 0{,}40\,\text{mol}\,\text{L}^{-1}$ von $\text{H}_2$ und $\text{I}_2$ verbraucht.
> - Verbleibend im GG: $c(\text{H}_2) = c(\text{I}_2) = 0{,}50 - 0{,}40 = 0{,}10\,\text{mol}\,\text{L}^{-1}$.
> - $K_c = \dfrac{c(\text{HI})^2}{c(\text{H}_2)\cdot c(\text{I}_2)} = \dfrac{0{,}80^2}{0{,}10 \cdot 0{,}10} = \dfrac{0{,}64}{0{,}01} = \mathbf{64}$.

> [!question] Aufgabe 4: Kinetik vs. Thermodynamik
> Ein Schüler behauptet: «Wenn ich beim Haber-Bosch-Verfahren einen besseren Katalysator verwende, erhöht sich die maximale Ammoniakausbeute im Gleichgewicht.» Nimm fachlich Stellung.

> [!success]- Lösung anzeigen
> **Falsch.** Ein Katalysator senkt die Aktivierungsenergie $E_A$ für Hin- und Rückreaktion um exakt denselben Betrag. Er erhöht daher beide Geschwindigkeiten im gleichen Verhältnis und **verändert die Gleichgewichtskonstante $K_c$ und die maximale Ausbeute nicht**. Er ermöglicht jedoch, bei etwas tieferer Temperatur (die thermodynamisch günstiger ist) noch wirtschaftlich schnell genug zu produzieren.

---

## Active Recall (Selbsttest)

#flashcards

**Welches Vorzeichen hat $\Delta_R H$ bei einer exothermen Reaktion, und wie liegen Edukte und Produkte im Energiediagramm?** :: $\Delta_R H < 0$; die Produkte liegen energetisch tiefer als die Edukte.
**Welchen Wert hat $\Delta_f H^0$ für $\text{O}_2\,(g)$, $\text{Fe}\,(s)$ und $\text{C}\text{ (Graphit)}$?** :: Exakt $0\,\text{kJ}\,\text{mol}^{-1}$ (Definition für Elemente in ihrem stabilsten Standardzustand).
**Wann ist eine Reaktion bei jeder Temperatur freiwillig?** :: Wenn sie exotherm ist ($\Delta H < 0$) und die Entropie zunimmt ($\Delta S > 0$), denn dann ist $\Delta G = \Delta H - T\Delta S$ immer negativ.
**Warum ändert eine Konzentrations- oder Druckänderung die Gleichgewichtskonstante $K_c$ nicht?** :: $K_c$ ist eine rein temperaturabhängige Konstante; das System verschiebt lediglich die Einzelkonzentrationen so, dass der Quotient $K_c$ wieder exakt denselben Wert annimmt.
**Warum werden Feststoffe im Massenwirkungsgesetz weggelassen?** :: Weil ein reiner Feststoff eine konstante Dichte und damit eine konstante Stoffmengenkonzentration besitzt, die bereits in die Konstante $K_c$ einbezogen ist.
**Was besagt die RGT-Regel?** :: Eine Temperaturerhöhung um $10\,\text{K}$ erhöht die Reaktionsgeschwindigkeit (bei vielen Reaktionen nahe Raumtemperatur) um etwa das 2- bis 4-Fache.

---

## Vernetzungen

- **Vorheriges Kapitel:** [[03_Stoechiometrie_und_Chemische_Reaktionen]]
- **Nächstes Kapitel:** [[05_Saeuren_Basen_pH_und_Puffer]] (direkte Anwendung des MWG auf $K_W$, $K_S$, $K_B$!)
- **Physik:** [[03_Thermodynamik_und_Waermelehre]] (Hauptsätze der Thermodynamik, Entropie, Maxwell-Boltzmann-Verteilung)
- **Biologie:** [[02_Enzyme_und_Stoffwechsel_Atmung_Photosynthese]] (Enzyme als Biokatalysatoren, Senkung von $E_A$, exergonische/endergonische Reaktionen, ATP-Kopplung)
- **Mathematik:** [[01_Algebra_Gleichungen_und_Grundlagen]] (Quadratische Gleichungen im MWG)
- **Übersicht:** [[00_MOC_Chemie]] | [[04_Vernetzung_Interdisziplinaer]]
