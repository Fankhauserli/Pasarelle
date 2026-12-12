---
title: "Mathematik – Map of Content (MOC)"
subject: "Mathematik"
chapter: 0
tags:
  - passerelle2027
  - mathematik
  - moc
bm_gap: "hoch"
status: "offen"
estimated_hours: 110
---

# 📐 Mathematik – Map of Content (Passerelle 2027)

> [!tip] 🎧 Passerelle auf die Ohren – Audio-Podcasts zu diesem Fach
> - [[EP08_Mathematik_Analysis_Differential_und_Integral|Analysis: Ableiten & Integrieren]]
>   ![[EP08_Mathematik_Analysis_Differential_und_Integral.mp3]]
> - [[EP09_Mathematik_Vektorgeometrie_und_Stochastik|3D-Vektorgeometrie & Stochastik]]
>   ![[EP09_Mathematik_Vektorgeometrie_und_Stochastik.mp3]]

🏠 [[00_HOME_Passerelle_2027|Dashboard]] | 📋 [[01_Pruefungsreglement_und_Strategie|Prüfungsreglement]] | 🔍 [[02_GIBB_TALS_Gap_Analyse|GIBB TALS Gap-Analyse]] | 📝 [[01_Probetest_Mathematik_Schriftlich_und_Muendlich|Probetest Mathematik]]

---

> [!tip] GIBB Technische BM (TALS) Kontext
> Als Absolvent der **Technischen Berufsmaturität (TALS, GIBB Bern)** bringst du in Mathematik einen echten Startvorteil mit: Algebraische Umformungen, lineare und quadratische Gleichungen, Grundfunktionen, elementare Trigonometrie und 2D-Vektoren sitzen bereits in den Grundzügen.
> **Der entscheidende Gap zur Passerelle (SBFI/SMK)** liegt jedoch in der **höheren Analysis** (vollständige Differential- und Integralrechnung inkl. Ketten-, Produkt-, Quotientenregel, Substitution, Rotationskörper), der **3D-Vektorgeometrie** (Ebenen, Kreuzprodukt, Hessesche Normalform, Abstände im Raum), der **Stochastik** (Kombinatorik, Satz von Bayes, Binomial- und Normalverteilung) sowie der **strengeren formalen Beweis- und Argumentationsführung** (insbesondere in der mündlichen Prüfung).

---

## 🎯 Prüfungsformat (SBFI / SMK)

| Prüfungsbereich | Details |
|---|---|
| **Schriftliche Prüfung** | **180 Minuten (3 Stunden)**; deckt Analysis, Vektorgeometrie, Stochastik und Algebra/Funktionen/Folgen ab. |
| **Mündliche Prüfung** | **15 Minuten** (+ i. d. R. 15 Minuten Vorbereitungszeit); Fokus auf Verständnis, Erklären von Zusammenhängen, spontanes Skizzieren und Begründen. |
| **Gewichtung** | Schriftlich 50 %, Mündlich 50 % (gerundet auf halbe oder zehntel Noten gemäss Reglement; Detail siehe [[01_Pruefungsreglement_und_Strategie]]). |
| **Erlaubte Hilfsmittel** | **Formelsammlung** (z. B. *Fundamentum Mathematik und Physik*, DMK/DPK, ohne handschriftliche Einträge) und **nicht-CAS-fähiger wissenschaftlicher Taschenrechner** (z. B. TI-30X Pro MathPrint; kein grafikfähiger Rechner, kein CAS, kein Smartphone). |

> [!warning] Wichtig zu den Hilfsmitteln
> Ein Taschenrechner ohne CAS löst zwar quadratische Gleichungen, kleine LGS und numerische Integrale/Ableitungen, **ersetzt aber niemals den algebraischen Lösungsweg**! Bei der Passerelle gilt: *«Der Lösungsweg muss klar ersichtlich und nachvollziehbar sein.»* Reine Taschenrechner-Endresultate ohne Herleitung geben null oder minimale Teilpunkte.

---

## 🗺️ Lernlandkarte & Kapitelübersicht

```mermaid
flowchart TD
    K1["01 Algebra & Gleichungen"] --> K2["02 Funktionen & Funktionsklassen"]
    K2 --> K3["03 Differentialrechnung"]
    K3 --> K4["04 Integralrechnung"]
    K1 --> K5["05 Vektorgeometrie im Raum"]
    K6["06 Trigonometrie & Geometrie"] --> K2
    K6 --> K5
    K1 --> K7["07 Stochastik & Wahrscheinlichkeit"]
    K2 --> K8["08 Folgen, Reihen & Wachstum"]
    K3 --> K8
    K4 --> P["Probetest Schriftlich & Mündlich"]
    K5 --> P
    K7 --> P
    K8 --> P
```

| Nr. | Kapitel | Kerninhalte | BM-Gap (TALS) | Aufwand |
|---:|---|---|---|---:|
| 1 | [[01_Algebra_Gleichungen_und_Grundlagen]] | Zahlbereiche, Potenz-/Logarithmengesetze, Polynomdivision, Gleichungstypen, Gauss-LGS, Ungleichungen, Beträge | niedrig | 10 h |
| 2 | [[02_Funktionen_und_Funktionsklassen]] | Definitions-/Wertebereich, Symmetrie, Umkehrfunktion, Transformationen, gebrochenrationale, Exponential-, Log- & Trig-Funktionen | mittel | 12 h |
| 3 | [[03_Differentialrechnung_und_Kurvendiskussion]] | Grenzwerte, Ableitungsregeln, Kurvendiskussion, Tangenten/Normalen, Optimierung, Steckbriefaufgaben, l'Hôpital | sehr hoch | 20 h |
| 4 | [[04_Integralrechnung_und_Flaechen]] | Stammfunktionen, Hauptsatz, Substitution, partielle Integration, Flächen, Rotationskörper, uneigentliche Integrale | sehr hoch | 18 h |
| 5 | [[05_Vektorgeometrie_im_Raum]] | 3D-Vektoren, Skalar-/Kreuz-/Spatprodukt, Geraden & Ebenen, Lagebeziehungen, HNF & Abstände, Kugeln | hoch | 18 h |
| 6 | [[06_Trigonometrie_und_Geometrie]] | Einheitskreis, Bogenmass, Sinus-/Kosinussatz, Additionstheoreme, trig. Gleichungen, Planimetrie & Stereometrie | niedrig | 8 h |
| 7 | [[07_Stochastik_Kombinatorik_und_Wahrscheinlichkeit]] | Kombinatorik, Laplace, Baumdiagramme, Bayes, Zufallsvariablen, Binomial- & Normalverteilung, Hypothesentest-Idee | sehr hoch | 14 h |
| 8 | [[08_Folgen_Reihen_und_Wachstum]] | Explizite/rekursive Folgen, arithm./geom. Reihen, Grenzwerte, Zinseszins/Rentenrechnung, Wachstumsmodelle | hoch | 10 h |

---

## 📊 Lernfortschritt (Dataview)

```dataview
TABLE
  chapter AS "Kap.",
  bm_gap AS "TALS-Gap",
  estimated_hours AS "Stunden",
  status AS "Status"
FROM "01_Mathematik"
WHERE chapter > 0
SORT chapter ASC
```

---

## 🧠 Strategische Tipps für die Passerelle-Mathematik

1. **Analysis zuerst meistern:** Differential- und Integralrechnung (Kapitel 3 & 4) machen erfahrungsgemäss **35–45 % der schriftlichen Prüfung** aus. Starte früh damit und übe das Ableiten/Integrieren, bis es reflexartig sitzt.
2. **Vektorgeometrie visuell denken:** Zeichne bei jeder 3D-Aufgabe eine kleine Skizze (z. B. Ebene mit Normalenvektor $\vec{n}$, Lotfusspunkt $F$). So erkennst du sofort, ob du das Skalarprodukt, das Kreuzprodukt oder die HNF brauchst.
3. **Stochastik präzise formulieren:** Definiere immer sauber die Ereignisse ($A, B$) oder die Zufallsvariable $X$ inkl. Parameter ($X \sim B(n, p)$). Viele Punkte gehen durch unklare Notation verloren.
4. **Mündliche Prüfung aktiv simulieren:** Übe, mathematische Konzepte laut zu erklären – z. B. *«Was bedeutet der Hauptsatz der Differential- und Integralrechnung geometrisch?»* oder *«Wann sind zwei Ereignisse stochastisch unabhängig?»*.
5. **Probetest unter Echtbedingungen:** Löse [[01_Probetest_Mathematik_Schriftlich_und_Muendlich]] strikt in 180 Minuten nur mit Fundamentum und nicht-CAS Taschenrechner.

---

## 🔗 Interdisziplinäre Vernetzungen

Mathematik ist das Werkzeug für die Naturwissenschaften und teilweise für Geografie:
- **Physik:** Ableiten/Integrieren in der Mechanik ([[01_Kinematik_und_Dynamik_Mechanik]], [[02_Arbeit_Energie_Impuls_und_Drehbewegung]]), Kreuzprodukt bei der Lorentzkraft ([[05_Magnetismus_und_Elektromagnetische_Induktion]]), trigonometrische Funktionen bei Wellen ([[06_Schwingungen_Wellen_und_Akustik]]), Exponentialfunktionen beim radioaktiven Zerfall ([[08_Atom_Kernphysik_und_Radioaktivitaet]]).
- **Chemie:** Logarithmen beim pH-Wert ([[05_Saeuren_Basen_pH_und_Puffer]]), Reaktionskinetik & Gleichgewichtskonstanten ([[04_Reaktionskinetik_Energetik_und_Gleichgewicht]]).
- **Biologie:** Wahrscheinlichkeitsrechnung in der Mendel-Genetik ([[04_Klassische_Genetik_Meiose_und_Gentechnik]]), logistisches Wachstum in Populationen ([[09_Oekologie_und_Stoffkreislaeufe]]).
- **Geografie:** Exponentielles und logistisches Bevölkerungswachstum ([[04_Bevoelkerungsgeografie_und_Demografie]]).
- Gesamtübersicht: [[04_Vernetzung_Interdisziplinaer]] und [[03_Zeitplan_Passerelle_2027]].
