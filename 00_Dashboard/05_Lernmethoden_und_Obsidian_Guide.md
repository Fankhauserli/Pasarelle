---
title: "Lernmethoden & Obsidian-Guide für die Passerelle"
tags: [passerelle2027, dashboard, guide, lernmethoden]
---

# 🧠 Lernmethoden & Obsidian-Guide

Dieser Vault nutzt moderne Obsidian-Features, damit du **ohne zusätzliche Fach-Lehrbücher** auf Maturitätsniveau lernst.

---

## 1. So arbeitest du ein Kapitel optimal durch (4-Schritte-Zyklus)

1. **Überblick & Lernziele prüfen:** Lies die Checkboxen am Kapitelanfang und den *GIBB-BM-Kontext*.
2. **Aktiv lesen & verstehen (Feynman-Technik):** Lies die Theorie, zeichne die Mermaid-Diagramme/Formeln auf Papier nach und erkläre dir das Konzept in eigenen Worten laut.
3. **Aufgaben OHNE Lösung lösen:** Klappe die `> [!success]- Lösung`-Callouts erst auf, nachdem du selbst eine Antwort geschrieben hast!
4. **Status im Frontmatter aktualisieren:**
   - `status: "offen"` → noch nicht bearbeitet
   - `status: "in_arbeit"` → 1× gelesen, noch unsicher
   - `status: "wiederholen"` → verstanden, aber Fehler gemacht (ins [[Template_Fehlerprotokoll|Fehlerprotokoll]] eintragen!)
   - `status: "gemeistert"` → Active-Recall-Fragen und Übungen sitzen sicher!

---

## 2. Obsidian-Features in diesem Vault

- **Graph View (`Ctrl+G` / `Cmd+G`):** Die `.obsidian/graph.json` ist bereits farblich nach allen 8 Fächern, Dashboard und Probetests codiert! Nutze die *Local Graph View* in der rechten Seitenleiste, um beim Lernen sofort alle Querverbindungen zu sehen.
- **Ausklappbare Callouts:** Übungslösungen sind standardmässig eingeklappt (`> [!success]- Lösung`). Klicke darauf, um die Lösung aufzudecken.
- **LaTeX-Formeln (`$...$` & `$$...$$`):** Alle mathematischen, physikalischen und chemischen Formeln sind nativ in Obsidian gerendert.
- **Mermaid-Diagramme:** Prozesse, Zeitstrahlen, Kreisläufe und Konzepte werden visuell gerendert.
- **Properties / YAML Frontmatter:** Jede Kapitelnotiz hat `subject`, `chapter`, `bm_gap`, `status`, `estimated_hours`.

---

## 3. Empfohlene (optionale) Community-Plugins
Der Vault funktioniert **100% ohne Plugins** (pure Markdown + Core Obsidian). Wenn du ihn noch mächtiger machen willst:
1. **Dataview:** Aktiviert die automatischen Fortschritts-Tabellen im [[00_HOME_Passerelle_2027|Dashboard]].
2. **Spaced Repetition:** Macht aus den Active-Recall-Fragen (`#flashcards`) automatische Lernkarten nach dem Anki-Prinzip direkt in Obsidian.
3. **Excalidraw:** Ideal, um eigene Geometrie-Skizzen, Molekülstrukturen oder Mindmaps per Stift/Maus zu zeichnen.
4. **Templater / Core Templates:** Nutze die Vorlagen aus `99_Templates/` für deine Lektüren, Fehlerprotokolle und Wochenreviews.

---

## 4. Spaced Repetition Zeitplan (1–3–7–21-Regel)
Nach Abschluss eines Kapitels kurz wiederholen (nur Active Recall, 10–15 min):
- **+1 Tag:** Schnelltest der Kernbegriffe
- **+3 Tage:** 2 Übungsaufgaben neu lösen
- **+7 Tage:** Active-Recall-Fragen beantworten
- **+21 Tage:** Verknüpfung im Kopf prüfen (Feynman-Check)

---

## Vernetzungen
- 🏠 [[00_HOME_Passerelle_2027]]
- 📅 [[03_Zeitplan_Passerelle_2027]]
- 🕸️ [[04_Vernetzung_Interdisziplinaer]]
