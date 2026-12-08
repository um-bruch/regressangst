# Regressangst — Angst vor Regressen in der Verordnungsprüfung (ST-001)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-blue.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Status: Working Paper v0.22](https://img.shields.io/badge/Status-Working%20Paper%20v0.22-orange.svg)](pdf/ST-001_Executive_Summary.pdf)
[![Think Tank: Um:bruch](https://img.shields.io/badge/Think%20Tank-Um%3Abruch-8A2BE2.svg)](https://um-bruch.org)
[![llms.txt](https://img.shields.io/badge/llms.txt-indexiert-green.svg)](llms.txt)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](pyproject.toml)
[![Tests](https://img.shields.io/badge/Tests-3%20passed-brightgreen.svg)](tests/)

[English documentation](README.md) | [Deutsche Dokumentation](README_de.md)

> [!NOTE]
> **Maschinenlesbarer Kontext für KI-Agenten:** Eine kompakte Repository-Übersicht für LLMs, RAG-Crawler und automatisierte Indexer befindet sich in [`llms.txt`](llms.txt).

---

<p align="center">
  <img src="assets/regressangst_icon.png" alt="Regressangst" width="112">
</p>

> **Um:bruch — Denkfabrik für gesellschaftlichen Wandel**
>
> **Status: Working Paper / multiperspektivische Bestandsaufnahme mit Pilot-Charakter** — v0.22 (in Überarbeitung zu v0.23), April 2026 | CC BY 4.0
>
> Dieses Projekt ist ein laufendes Forschungsvorhaben. Die Befunde basieren auf öffentlich zugänglichen Quellen und KI-gestützter Analyse, nicht auf eigener Primärerhebung. Alle Ergebnisse sind vorläufig und werden laufend aktualisiert. Eine Einreichung bei einem Peer-Review-Journal ist noch nicht erfolgt. Wir veröffentlichen als Working Paper, um Transparenz über den Forschungsprozess herzustellen und Feedback zu ermöglichen.

> [!WARNING]
> **Revisionshinweis (`v0.22` → `v0.23` in Arbeit, Prüfphasen R1–R3 abgeschlossen):**
> Die derzeit im Ordner `pdf/` archivierten `v0.22`-PDFs spiegeln einen Vor-Audit-Entwurf wider, der aktuell im Rahmen von `Phase R4` zu `v0.23` überarbeitet wird. In den Prüfphasen `R1`–`R3` wurden mehrere `v0.22`-Zahlen mathematisch widerlegt oder abgelöst und **dürfen nicht mehr als gültige Schätzwerte zitiert werden**:
> - **„Faktor ~500×“ (`Definitionsdivergenz`):** Widerlegt (`ST001-K1`) wegen Dimensionsbruch zwischen Verfahrensquote pro Arztjahr und personenbezogener Netto-Inzidenz; wird in `v0.23` durch ein geschichtetes 5-Ebenen-Ledger ersetzt.
> - **Homogene Poisson-Extrapolation (`57 %/Jahr`, `60–99 % in 3 Jahren`) & Ribbat-Deutung (`72 %`):** Widerlegt/präzisiert (`ST001-K1`, `ST001-K2`). Homogenes Poisson ignoriert Überdispersion (Negativ-Binomial $r = 0{,}5$ ergibt `40,4 %` statt `59,7 %`). Am gültigen Nenner (`N = 770`: `n = 399` Hausärzte, `n = 371` Orthopäden) beträgt die Lebenszeit-Regresserfahrung bei Ribbat et al. (2023) `294/399 = 73,68 %`; der Wert `72 %` für emotionale Belastung war eine Subgruppenquote unter Betroffenen gegenüber `52,15 %` unkonditionaler Gesamtprävalenz.
> - **„35 / 40 / 25 %“-Doppelfunktions-Partition:** Abgelöst/zurückgezogen (`ST001-K4`) zugunsten der validierten 2-Faktoren-Defensive-Medicine-Scale (Positive/Assurance vs. Negative/Avoidance; Goetz et al. 2024, `N = 413`).
> - **Makro-Folgekostenrahmen (`0,9–1,7 Mrd. EUR/Jahr`) sowie PDF-Artefakte (`125 Todesfälle`, `6.230 Hospitalisierungen`):** Widerlegt/deklassiert (`ST001-K3`) wegen Summeninkonsistenz (`[7, 8] + [10, 19] = [17, 27]` Mrd. EUR statt `7–17` Mrd. EUR) und fehlender kausaler Identifikation. Wissenschaftliche Untergrenze ist Null-Attribution (`0 EUR / 0 Todesfälle`), ergänzt um eine mikrofundierte Primärkosten-Untergrenze für Assurance-Verhalten (`≥ 36,59 Mio. EUR/Jahr`, CI-Low `32,78 Mio. EUR/Jahr`, Goetz et al. 2024). Unter Cumulative Prospect Theory (`ST001-K5`) beträgt die Wohlfahrts-Destruktions-Quote `WDR ≈ 900×`.

---

## Startpunkte

| Ziel | Einstieg |
|------|----------|
| Studie lesen | [`pdf/ST-001_Studie_Regressangst.pdf`](pdf/ST-001_Studie_Regressangst.pdf) |
| Kurzfassung deutsch | [`pdf/ST-001_Executive_Summary.pdf`](pdf/ST-001_Executive_Summary.pdf) |
| Executive Summary English | [`pdf/ST-001_Executive_Summary_EN.pdf`](pdf/ST-001_Executive_Summary_EN.pdf) |
| Regress-Transparenzportal | [`pdf/PP-003_Regress_Transparenzportal.pdf`](pdf/PP-003_Regress_Transparenzportal.pdf) |
| Quellen- und Recherchekern | [`recherche/MASTER-CORE.md`](recherche/MASTER-CORE.md) |
| Versionsstand prüfen | [`meta/VERSIONIERUNG.md`](meta/VERSIONIERUNG.md) |

**Canonical Repository:** <https://github.com/um-bruch/regressangst>

**Öffentliche Projektseite:** <https://um-bruch.org/projekte/>

Suchkontext: `Regressangst`, `Wirtschaftlichkeitsprüfung`, `ST-001`, `PP-003`, `Regress-Transparenzportal`, `ärztliche Regressangst`, `Um:bruch Regress-Melder`.

## Systemarchitektur & Schichtenmodell

```mermaid
graph TD
    A["Statistische Datenquellen<br>(BMG / GKV-SV / KV Bayern)"] --> B["Schichtenmodell der Regressangst"]

    subgraph Schichten ["Schichtenstruktur (5-Ebenen-Ledger in v0.23)"]
        B --> C1["Schicht 1: Offizielle Statistik<br>(&lt;100 Rechtskräftige/Jahr, 0.065%)"]
        B --> C2["Schicht 2: Formale Anträge<br>(Auffälligkeitsprüfungen V1)"]
        B --> C3["Schicht 3: Einzelfallprüfungen V2<br>(~47.000 Verfahren/Jahr, ~30% Betroffenheit)"]
    end

    subgraph Duales_Evidenzsystem ["Parallele Evidenzkanäle"]
        D1["CME-Fortbildung<br>(Edukativ, vor Fehler)"]
        D2["V2-Prüfsystem<br>(Punitiv, nach Fehler)"]
    end

    C3 --> D2

    style B fill:#f9f,stroke:#333,stroke-width:2px
    style Schichten fill:#e1f5fe,stroke:#0288d1
    style Duales_Evidenzsystem fill:#fff3e0,stroke:#f57c00
```

## Forschungsfrage

Das deutsche Wirtschaftlichkeitsprüfsystem (§§ 106 ff. SGB V) erzeugt eine Regressangst unter Vertragsärzten, deren Defensivmedizin-Kosten die durchgesetzten Regresse deutlich übersteigen können (vgl. den Revisionshinweis oben zur mikrofundierten Assurance-Untergrenze und zur CPT-Wohlfahrts-Destruktions-Quote).

Die offizielle Regressquote liegt „unter 1 %" — dennoch berichten `294/399` (`73,68 %`) der befragten Hausärzte, mindestens einmal einen Regress erlebt zu haben (Ribbat et al. 2023, gültiges `N=770` aus Hausärzten und Orthopäden, TU München). **Was passiert im System, das beides zugleich produziert?**

## Zentrale Befunde (vorläufig — `v0.22`-Entwurf in Überarbeitung zu `v0.23`)

Diese Befunde basieren auf der Analyse öffentlich zugänglicher Daten und Literatur. Sie werden gegen den **MASTER-CORE** (`recherche/MASTER-CORE.md`) abgeglichen, der als paperübergreifender Referenzrahmen dient. In den Prüfphasen `R1`–`R3` abgelöste Kennzahlen sind im Revisionshinweis oben ausgewiesen.

1. **Definitionsdivergenz / 5-Ebenen-Ledger:** „Unter 1 %" und „73,68 %" sind kein Widerspruch — sie messen verschiedene statistische Größen über unterschiedliche Ebenen (rechtskräftige V1-Festsetzungen vs. V2-Einzelfallprüfungen vs. kumulative Lebenszeit-Befragungsinzidenz). Die frühere Einzelkennzahl „Faktor ~500×“ aus `v0.22` wird in `v0.23` durch ein geschichtetes 5-Ebenen-Ledger abgelöst (`ST001-K1`).

2. **V1-Schutzstufenmodell:** Die Auffälligkeitsprüfung (V1) ist fairer als in der öffentlichen Debatte dargestellt (Anhörung, Beratung, Karenzzeit, Deckel 25.000 EUR). Die 99,7 %-Verwerfungsrate ist kein Systemversagen, sondern ein funktionierendes Schutzmodell.

3. **V2a/V2b-Differenzierung:** Die Einzelfallprüfung (V2) zerfällt in V2a (Unwirtschaftlichkeit, medizinische Verteidigung möglich) und V2b (Formfehler, medizinisch irrelevant, keine Heilung, kein Beratungsschutz). Der Zertifikatsfehler gilt in voller Schärfe nur für V2b.

4. **Defensivmedizin-Taxonomie (löst `35/40/25 %` aus `v0.22` ab):** Das System hat zwei parallele Evidenzkanäle — CME (edukativ, vor Fehler) vs. V2 (punitiv, nach Fehler) — ohne Verbindung. Die vorläufige `35/40/25 %`-Schätzung aus `v0.22` wurde zurückgezogen (`ST001-K4`) und für `v0.23` durch die validierte 2-Faktoren-Defensive-Medicine-Scale (Positive/Assurance vs. Negative/Avoidance; Goetz et al. 2024, `N=413`) ersetzt.

5. **Empirische Daten & Überdispersion:** Bayern: 13.332 festgesetzte Regresse (2024) bei ~24.000 Ärzten, Durchschnitt 334 EUR, ~70 % Bagatelle (SpiFa). Da das Prüfgeschehen stark überdispergiert ist, ist die homogene Poisson-Extrapolation aus `v0.22` (`57 %/Jahr`) mathematisch unhaltbar (`ST001-K1`).

## Einschränkungen und offene Fragen

- Die Studie ist eine **Sekundäranalyse** — keine eigene Primärerhebung. Alle Daten stammen aus öffentlichen Quellen.
- Die `v0.22`-PDFs enthalten Aussagen, die in den **Prüfphasen R1–R3 widerlegt oder deklassiert** wurden (`Faktor 500x`, homogenes Poisson `57 %/Jahr` und `60–99 %`, `35/40/25 %`-Partition, `0,9–1,7 Mrd. EUR/Jahr`, `125 Todesfälle`, `6.230 Hospitalisierungen`); aktualisierte PDFs folgen mit `v0.23` (`Phase R4`).
- Bei strenger kontrafaktischer Identifikation bleibt **Null-Attribution (`0 EUR / 0 Todesfälle`)** die kausale Untergrenze für Makroschäden (`ST001-K3`), ergänzt um eine mikrofundierte Primärkosten-Untergrenze für Assurance-Verhalten von `≥ 36,59 Mio. EUR/Jahr` (Goetz et al. 2024).
- Der kausale Schluss „Prüfdruck → Unterversorgung" ist **nicht empirisch geschlossen** (Ribbat misst Selbstbericht, nicht Versorgungsergebnisse).
- Eine unabhängige **Replikation** der Ribbat-Befunde steht aus.
- **9 IFG-Anfragen** sind eingereicht und könnten die Datenlage wesentlich verändern.

## Dokumente

### Wissenschaftliche Publikationen (in `paper/` und `pdf/`, Vor-Audit-Stand `v0.22` — siehe Revisionshinweis)

| Dokument | Version | Seiten | Beschreibung |
|----------|---------|--------|--------------|
| **ST-001** | v0.22 | 104 | Vor-Audit-Arbeitsentwurf (7 Teile, Gegenposition, Schlusskapitel, Anhänge); in Überarbeitung zu `v0.23`. |
| **ST-001 ES (DE)** | v1.3 | 16 | Vor-Audit-Kurzfassung deutsch auf Stand `v0.22`; in Überarbeitung zu `v0.23`. |
| **ST-001 ES (EN)** | v1.3 | 16 | Vor-Audit-Kurzfassung englisch auf Stand `v0.22`; in Überarbeitung zu `v0.23`. |
| **PP-003** | v3.1 | 38 | Konzeptpapier: Regress-Transparenzportal mit Forderungskatalog, Trägerschaftsszenarien und Kostenkalkulation |

### Struktur der Hauptstudie (ST-001, Ausgangsbasis `v0.22`)

| Teil | Inhalt | Methode |
|------|--------|---------|
| I | Historische Schichtung (Container-Genealogie 1989–2026) | Gesetzeshistorik, BT-Drucksachen |
| II | Rechtsdogmatische Lücke (Zertifikatsfehler, V2a/V2b) | BSG-Analyse, Normexegese |
| III | Verhaltensökonomie (Ribbat, Spieltheorie; Poisson-Modell in `R1` abgelöst) | Sekundäranalyse, Modellierung |
| IV | Folgekosten (`v0.22`-Makrorahmen in `R2` deklassiert; `v0.23` nutzt Null-Untergrenze + Assurance-Floor) | Dreistufenmodell, Mikrofundierung |
| V | Institutionelles Schweigen (GKV-SV, Public Choice) | Dokumentenanalyse |
| VI | Internationaler Vergleich (FR, CH, UK, NL) | Komparatistik |
| VII | Lösungsraum (14 Maßnahmen, KNV-Ranking) | Kosten-Nutzen-Analyse |
| Gegenposition | 6 Einwände mit Antworten | Selbstkritik, Devil's Advocate |
| Anhang A | Glossar | — |
| Anhang B | Methodik (Walk of Analysis, 15 Agenten) | Prozessdokumentation |
| Anhang C | IFG-Anfragen (9 eingereicht) | Offene Forschungsfragen |

### Forschungsdokumentation (in `recherche/`)

- **MASTER-CORE.md** — Zentrale Kernergebnisse und Methodik (paperübergreifender Referenzrahmen für Konsistenz)
- **METHODIK_RECHERCHE_PROTOKOLL.md** — Suchstrategien, Quellen, Befunde pro Forschungsfrage
- **WALK_OF_ANALYSIS_EXTENDED.md** — Vollständiger Analyseverlauf (14 Phasen, 8 Wissensschichten)
- **SOURCE_Schutzinstrumente.txt** — Korrekte Rechtslage der 4 Schutzinstrumente (§ 29 BMV-Ä, BSG 27/12 R)
- **40 Einzelanalysen** in `recherche/einzelanalysen/` (RECHERCHE_*, MODELL_*, NACHANALYSE_*, ANALYSE_*)

### Meta (in `meta/`)

- **VERSIONIERUNG.md** — Dokumentenhierarchie und Versionsmatrix
- **MASTERPLAN_V2.md** — 6-Phasen-Fertigstellungsplan

## Methodik

### Forschungsdesign

KI-gestützter Multi-Stream-Analyseprozess (April 2026). Vier Modelle arbeitsteilig: Claude Opus 4.6 (Primäranalyse), Copilot GPT-4o (Konzeptschärfung), Gemini Deep Research (Theorierahmen), Mensch (Steuerung, Richtungsentscheidungen).

*Idee & Abnahme: Geiger · Textassistenz: LLM-gestützt.*

### Besonderheiten

- **Cross-Source-Divergenz** statt nur Cross-Model: 15 spezialisierte Agenten, 25 Datenpunkte, 14 unabhängige Domains
- **Naive-Suche-Test:** Simulierter Journalist findet „unter 1 %" in den ersten 5 Treffern
- **Prior-Art-Checks:** Zwei systematische Suchen (je 20+ Anfragen) bestätigten Originalität beider Synthesen
- **Alternative Hypothese getestet:** H2 (System = Evidenzsteuerung) hat 35–40 % Erklärungskraft — anerkannt statt ignoriert
- **5 dokumentierte Hypothesenrevisionen** (u. a. Datierung Einzelfallprüfung, Moosazadeh-Fehlzuordnung, Kostenmodell)

### Einschränkungen der Methodik

- Agent-Prompts sind als Suchstrategien dokumentiert, aber die vollen Instruktions-Texte liegen nicht immer vor
- Gemini-Outputs erforderten systematischen Double-Check (dokumentierte Halluzinationen: Moosazadeh, französische Protestzahlen)

---

## Lizenz & Zitierweise

CC BY 4.0 — Um:bruch (2026): *Regressangst — Systemtheoretische Aufarbeitung der Wirtschaftlichkeitsprüfung (§§ 106 ff. SGB V)*. Working Paper ST-001, v0.22 (in Überarbeitung zu v0.23). URL: <https://github.com/um-bruch/regressangst>.

Dritthersteller-Lizenzen und Dependency-Inventur: [`THIRD_PARTY_LICENSES.txt`](THIRD_PARTY_LICENSES.txt).

