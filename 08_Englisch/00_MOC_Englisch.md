---
title: "MOC Englisch (Passerelle 2027)"
subject: "Englisch"
chapter: 0
tags:
  - passerelle2027
  - englisch
  - moc
  - c1
bm_gap: "mittel"
status: "offen"
estimated_hours: 120
---

[[00_HOME_Passerelle_2027|🏠 Home]] | **MOC Englisch** | [[01_Advanced_Grammar_C1_Reference|Start: 01 Advanced Grammar →]]

# 🇬🇧 Englisch — Map of Content (Passerelle 2027)

> [!tip] 🎧 Passerelle auf die Ohren – Audio-Podcasts zu diesem Fach
> - [[EP16_Deutsch_und_Englisch_Epochen_Essays_und_Muendlich|English C1 Tips, Essays & Oral Exam]]
>   ![[EP16_Deutsch_und_Englisch_Epochen_Essays_und_Muendlich.mp3]]

Welcome to the complete self-contained **English (C1)** study hub for the Swiss Passerelle 2027 examination (*Ergänzungsprüfung Passerelle Berufsmaturität – universitäre Hochschulen*). Unlike vocational English (B1/B2), the Passerelle requires **CEFR C1 (Effective Operational Proficiency)**: nuanced grammatical control, analytical reading of complex non-fiction and fiction, structured academic essay writing, and literary interpretation of unabridged English works.

> [!tip] GIBB Technische BM (TALS) Kontext
> An der **GIBB (TALS)** hast du Englisch in der Regel auf **Niveau B1+/B2** (oft mit FCE-Fokus) abgeschlossen. Damit verfügst du bereits über eine solide kommunikative Basis, alltagssprachliche Flüssigkeit und Grundgrammatik.
> **Was ist für die Passerelle 2027 neu bzw. deutlich anspruchsvoller?**
> 1. **Akademisches Register (C1):** Weg von umgangssprachlichen Meinungsäusserungen (*"I think..."*, *"a lot of"*), hin zu präzisen, nominalisierten, distanzierten Argumentationen (*"It is widely contended that..."*, *"a considerable proportion of"*).
> 2. **Literaturanalyse & Originallektüre:** Drei ungekürzte englischsprachige Werke von drei verschiedenen Autor:innen von der verbindlichen SBFI-Lektüreliste — analysiert mit englischer Literaturterminologie (Erzählperspektive, Ironie, Symbolik, Epochenkontext).
> 3. **Textverständnis ohne "Lifting":** Komplexe akademische oder journalistische Texte (z. B. *The Economist*, *The Guardian*, *The New York Times*) müssen in eigenen Worten paraphrasiert und auf implizite Haltungen (*tone, bias, irony*) untersucht werden.
> 4. **Mündliche Literaturprüfung:** 15 Minuten Vorbereitungszeit an einem unbekannten Textauszug aus deinen Lektüren, gefolgt von 15 Minuten Prüfungsgespräch auf C1-Niveau.
>
> Siehe auch die detaillierte Analyse in [[02_GIBB_TALS_Gap_Analyse]].

---

## 📋 Exam Format (SBFI / SMK Guidelines)

The Passerelle English exam counts as **one full subject grade** (equal weight to German, Mathematics, Natural Sciences, and Humanities). It consists of two equally weighted components:

| Component | Duration | Weight | Core Tasks & Requirements |
| :--- | :--- | :--- | :--- |
| **Written Exam** (*Schriftlich*) | **180 minutes (3 hours)** | 50% | 1. **Reading Comprehension & Text Analysis** (non-fiction/journalistic/literary text; open-ended questions in your own words, vocabulary in context, summary/paraphrasing).<br>2. **Use of English / Language in Use** (optional/regional depending on exam commission: cloze, word formation, transformations).<br>3. **Academic Text Production** (400–600 words: Argumentative Essay, Comment/Opinion Piece, or Literary/Text-based Essay). |
| **Oral Exam** (*Mündlich*) | **15 min prep + 15 min exam** | 50% | Based on **3 unabridged works by 3 different authors** from the official SBFI reading list.<br>- **Part 1 (~7–8 min):** Close analysis of a short excerpt from one of your three works (contextualization, narrative voice, style, themes).<br>- **Part 2 (~7–8 min):** Broader discussion comparing your other works, literary/historical context, and/or a general socio-cultural topic. |

> [!warning] Official SBFI Reading List (Verbindliche Lektüreliste)
> Always download the **exact, binding SBFI reading list for your examination year (2027)** directly from `sbfi.admin.ch` (*Passerelle → Prüfungsrichtlinien / Lektürelisten*). Books not on the official list will be rejected! See [[06_Oral_Exam_and_Reading_List_2027]] for the full selection strategy and book note workflow via [[Template_Lektuere_Buchnotiz]].

---

## 🗺️ Learning Path & Chapter Architecture

```mermaid
flowchart LR
    A["01 Advanced Grammar (C1)"] --> B["02 Reading & Text Analysis"]
    A --> C["03 Academic Writing"]
    D["04 Vocabulary & Collocations"] --> B
    D --> C
    B --> E["05 Literary Analysis"]
    D --> E
    E --> F["06 Oral Exam & Reading List"]
    C --> G["Mock Exam (Probetest)"]
    F --> G
```

---

## 📚 Chapter Overview

| # | Chapter | Core Focus | TALS Gap | Est. Hours | Status |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 01 | [[01_Advanced_Grammar_C1_Reference]] | All 12 tenses, modals, conditionals, inversion, participles, L1 German traps | Mittel | 20 h | `offen` |
| 02 | [[02_Reading_Comprehension_and_Text_Analysis]] | Skimming/scanning, inference, paraphrasing without lifting, Use of English | Mittel | 15 h | `offen` |
| 03 | [[03_Academic_Writing_Essay_Comment_Summary]] | Argumentative essays, comments, summaries, register, linking words, model essay | Hoch | 25 h | `offen` |
| 04 | [[04_Vocabulary_Idioms_and_Collocations]] | C1 thematic lexis (AI, climate, politics, ethics), phrasal verbs, false friends | Mittel | 20 h | `offen` |
| 05 | [[05_Literary_Analysis_in_English]] | Narrative voice, characterization, irony, rhetorical devices, literary periods | Sehr hoch | 20 h | `offen` |
| 06 | [[06_Oral_Exam_and_Reading_List_2027]] | 15+15 min oral strategy, SBFI list, excerpt analysis, sample author frameworks | Sehr hoch | 20 h | `offen` |

---

## 📊 Study Progress (Dataview)

```dataview
TABLE
  chapter AS "Nr.",
  bm_gap AS "TALS Gap",
  estimated_hours AS "Stunden",
  status AS "Status"
FROM "08_Englisch"
WHERE chapter > 0
SORT chapter ASC
```

---

## 🎯 Exam Simulation & Practical Tools

- **Full Mock Exam (Written + Oral):** [[05_Probetest_Englisch_Schriftlich_und_Muendlich]] — complete 3-hour written simulation + 15-minute oral exam prompt with model solutions and grading rubric.
- **Book Notes Template:** [[Template_Lektuere_Buchnotiz]] — create one structured note for each of your 3 SBFI books (plot, characters, themes, key quotes, historical context).
- **Exam Regulations & Overall Strategy:** [[01_Pruefungsreglement_und_Strategie]]

---

## 🔗 Interdisciplinary Connections (Vernetzungen)

- **Deutsch (Parallel Skills):**
  - Literary periods & narrative analysis mirror [[01_Literaturgeschichte_Epochen_Ueberblick]] and [[02_Epik_Analyse_von_Erzaehltexten]] (note differences in terminology: e.g., *auktorialer Erzähler* = *third-person omniscient narrator*).
  - Essay & argumentation structures align closely with [[05_Schreibformen_Eroerterung_Essay_und_Textanalyse]].
  - Oral exam tactics overlap with [[07_Muendliche_Pruefung_und_Lektuereliste_2027]].
- **Geschichte & Geografie (Content for C1 Essays & Literature):**
  - Dystopian classics (Orwell's *1984*, Huxley's *Brave New World*) connect directly to [[06_Zwischenkriegszeit_und_Totalitarismus]].
  - Global issues in C1 essays (globalization, US politics, climate, migration) draw on [[09_Zeitgeschichte_Europa_und_Globalisierung]], [[06_Wirtschaftsgeografie_Globalisierung_und_Ressourcen]], and [[08_Regionalgeografie_China_2027_und_USA]].
- **Master Overview:** [[04_Vernetzung_Interdisziplinaer]] | [[00_HOME_Passerelle_2027]]
