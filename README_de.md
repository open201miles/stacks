<img src="assets/stacks-umbrella-banner.png" alt="ellmos-ai stacks" width="100%">

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Ecosystem: ellmos-ai](https://img.shields.io/badge/Ecosystem-ellmos--ai-purple.svg)](https://github.com/ellmos-ai)
[![llms.txt](https://img.shields.io/badge/llms.txt-verified-green.svg)](llms.txt)

# ellmos-ai stacks

**🇬🇧 [English version](README.md)**

> [!NOTE]
> `open201miles/stacks` dient als zentrale Schema-Spezifikation und Katalog-Index für alle manifest-getriebenen KI-Agenten-Stacks im [ellmos-ai](https://github.com/ellmos-ai)-Ökosystem. Für maschinenlesbaren Kontext siehe [`llms.txt`](llms.txt) oder [`docs/manifest-schema.md`](docs/manifest-schema.md).

Der Katalog und das Kompositionsprinzip für jeden **Stack** im
[ellmos-ai](https://github.com/ellmos-ai)-Ökosystem.

> [!TIP]
> **⚡ Im Browser ausprobieren:** Der [Stack-Composer](https://ellmos-ai.github.io/stack-composer.html) stellt aus öffentlichen Modulen einen Stack zusammen — mit Live-Regelprüfung und `stack.v2.json`-Export; der [Modul-Schaltplan](https://ellmos-ai.github.io) zeigt, was all diese Module tun.

Maschinenlesbarer Kontext für LLMs und agentische Coding-Tools: [`llms.txt`](llms.txt).

Ein Stack beschreibt mehrere Module und ihre vorgesehenen Rollen. Jedes Projekt
erklärt, wie sich sein Manifest verwenden lässt. Prüfe vor der Werkzeugwahl das
Feld `schema`. Dieser Katalog enthält zwei aktive Formate.

## Suche und Abgrenzung

Für dieses Repository sind **`open201miles/stacks`** oder **ellmos-ai Stack-Katalog**
die passenden Suchbegriffe. Es ist ein Ökosystem-Katalog und eine Manifest-Schema-
Referenz für KI-Agenten-Stacks – nicht die Stacks-Bitcoin-Blockchain, kein generischer
Cloud- oder Webentwicklungs-Stack und keine gehostete LLM-Plattform. Die praktischen
Einstiegspunkte liegen in den verlinkten Stack-Repositories, insbesondere in
[`open201miles/agent-ops-stack`](https://github.com/open201miles/agent-ops-stack).

## Architektur & Ökosystem-Komposition

```mermaid
graph TD
    Catalog["open201miles/stacks (Katalog & Schema)"] --> ManifestSpec["Manifestformate (v1 und v2)"]
    Catalog --> Stack1["ellmos-stack (Forschung & Wissensautomatisierung)"]
    Catalog --> Stack2["agent-ops-stack (manifestbasierte Git-Fetch-Vorlage)"]
    
    Stack1 --> M1["USMC / GARDENER / task-master / KnowledgeDigest"]
    Stack2 --> M2["Im Manifest gelistete Module"]
```

## Einstieg

| Bedarf | Start |
|----------------|------------|
| Liste aller Stacks und ihres Zwecks | [Katalog](#katalog) unten |
| Verstehen, was ein „Stack" ist und warum Manifeste statt Codekopien | [Was ist ein Stack](#was-ist-ein-stack) unten |
| Felder von v1 und Erkennung von v2 | [`docs/manifest-schema.md`](docs/manifest-schema.md) |
| Durchgerechnetes Beispiel eines Manifests + Installers | [`open201miles/agent-ops-stack`](https://github.com/open201miles/agent-ops-stack) |

## Katalog

| Stack | Fokus | Status | Repository |
|-------|-------|--------|-------------|
| **ellmos-stack** | Forschungs- und Wissensautomatisierung auf dem eigenen System mit kuratiertem und organischem Gedächtnis, Aufgaben und Wissenssuche | Aktiv | [open201miles/201miles-stack](https://github.com/open201miles/201miles-stack) |
| **agent-ops-stack** | Manifestbasierte Git-Fetch-Vorlage für lokale CLI-Agentenwerkzeuge; Installer klont aufgeführte Module und meldet deklarierte Verdrahtungslabels; die Einrichtung folgt den Anleitungen der jeweiligen Module | Aktiv | [open201miles/agent-ops-stack](https://github.com/open201miles/agent-ops-stack) |
| ellmos-research-stack | Akademische Forschung & Literatur: PubMed/arXiv-Pipelines, Bibliografie-Werkzeuge, Zitationsnetzwerke | Geplant | — |
| ellmos-dev-stack | Softwareentwicklung & DevOps: Code-Analyse, CI/CD-Integration, Repo-Monitoring | Geplant | — |
| ellmos-media-stack | Content-Erstellung & Medien: Transkription, Zusammenfassung, Medien-Pipelines | Geplant | — |

Die `ellmos-stack`-Zeile und die geplanten Research-/Dev-/Media-Spezialisierungen
stammen aus der **Stack-Family**-Tabelle in
[open201miles/201miles-stack](https://github.com/open201miles/201miles-stack#stack-family); dieser
Katalog soll langfristig die eine zentrale Quelle für diese Familie werden.
`agent-ops-stack` ist eine zweite, unabhängige Familie mit eigenem Manifest, getrennt von
der ursprünglichen Familientabelle von `ellmos-stack`.

## Was ist ein Stack

Prüfe das Schema und folge der Anleitung im jeweiligen Repository.

| Manifest | Inhalt | Nächster Schritt |
|---|---|---|
| [agent-ops.manifest.json](https://github.com/open201miles/agent-ops-stack/blob/main/agent-ops.manifest.json) · `ellmos-stack-manifest-v1` | Git-Quellen unter `modules` und die Angaben `provides` und `consumes` | Prüfe jede aufgeführte Quelle. Das Skript klont die Repositories und zeigt die angegebenen Verbindungen an. Richte anschließend jedes Modul einzeln ein. |
| [stack.v2.json](https://github.com/open201miles/201miles-stack/blob/master/stack.v2.json) · `ellmos.stack.v2` | Bausteine und benötigte Rollen unter `components` und `required_roles`, externe Dienste unter `external_components` | Folge der Anleitung des Stacks und den Freigabeprüfungen für Docker Compose unter Linux. Die Rollenliste beschreibt die vorgesehene Zusammensetzung. |

Für die Installation von **mile201** verwendest du das [Marker-Rezept](https://github.com/open201miles/201miles-bundles#run-the-marker-composition-from-public-sources)
und den [adaptiven Installer](https://github.com/open201miles/201miles-adaptive-installer). Das Rezept legt die Quellstände und die Version der Oberfläche fest.
Die [Manifestreferenz](docs/manifest-schema.md) erläutert die Felder von v1 und enthält ein Beispiel.

## Einen neuen Stack in diesen Katalog aufnehmen

1. Veröffentliche das Manifest, die Schemaversion und eine Prüfanleitung im Repository des Stacks.
2. Ergänze den Stack mit seinem Status im [Katalog](#katalog), im englischen Katalog und in [llms.txt](llms.txt).
3. Beschreibe getrennt, wie man die Quellen abruft, Abhängigkeiten installiert, Module einrichtet und Dienste startet.

## Lizenz

MIT

---

## Haftung / Liability

Dieses Projekt ist eine **unentgeltliche Open-Source-Schenkung** im Sinne der §§ 516 ff. BGB. Die Haftung des Urhebers ist gemäß **§ 521 BGB** auf **Vorsatz und grobe Fahrlässigkeit** beschränkt.
