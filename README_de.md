<img src="assets/stacks-umbrella-banner.png" alt="open201miles stacks" width="100%">

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Ecosystem: open201miles](https://img.shields.io/badge/Ecosystem-open201miles-purple.svg)](https://github.com/open201miles)
[![Produkt: mile201](https://img.shields.io/badge/Product-mile201-blueviolet.svg)](https://open201miles.github.io)
[![llms.txt](https://img.shields.io/badge/llms.txt-verified-green.svg)](llms.txt)

# open201miles stacks

**🇬🇧 [English version](README.md)**

> [!NOTE]
> `open201miles/stacks` dient als zentrale Schema-Spezifikation und Katalog-Index für alle manifest-getriebenen KI-Agenten-Stacks im [open201miles](https://github.com/open201miles)-Ökosystem (**mile201**). Für maschinenlesbaren Kontext siehe [`llms.txt`](llms.txt) oder [`docs/manifest-schema.md`](docs/manifest-schema.md).

Der Katalog und das Kompositionsprinzip für jeden **Stack** im
[open201miles](https://github.com/open201miles)-Ökosystem.

> [!TIP]
> **⚡ Im Browser ausprobieren:** Der [Stack-Composer](https://open201miles.github.io/stack-composer.html) stellt aus öffentlichen Modulen einen Stack zusammen — mit Live-Regelprüfung und `stack.v2.json`-Export; der [Modul-Schaltplan](https://open201miles.github.io) zeigt, was all diese Module tun.

Maschinenlesbarer Kontext für LLMs und agentische Coding-Tools: [`llms.txt`](llms.txt).

Ein „Stack" ist hier ein eigenständiges, publizierbares Bündel: ein **Manifest**, das
auflistet, welche bestehenden Module er zusammensetzt und wie sie verdrahtet sind, plus
(meist) ein kleiner Installer. Ein Stack dupliziert **nicht** den Code der aufgeführten
Module — er klont und verbindet sie. Dieses Repository ist der eine Ort, der das
gemeinsame Manifest-Schema dokumentiert und jeden Stack indexiert, damit das jeweils
eigene README eines Stacks fokussiert auf seine Domäne bleiben kann, statt das
Kompositionsprinzip jedes Mal neu zu erklären.

## Suche und Abgrenzung

Für dieses Repository sind **`open201miles/stacks`** oder **open201miles / mile201 Stack-Katalog**
die passenden Suchbegriffe. Es ist ein Ökosystem-Katalog und eine Manifest-Schema-
Referenz für KI-Agenten-Stacks – nicht die Stacks-Bitcoin-Blockchain, kein generischer
Cloud- oder Webentwicklungs-Stack und keine gehostete LLM-Plattform. Die praktischen
Einstiegspunkte liegen in den verlinkten Stack-Repositories, insbesondere in
[`open201miles/agent-ops-stack`](https://github.com/open201miles/agent-ops-stack).

## Architektur & Ökosystem-Komposition

```mermaid
graph TD
    Catalog["open201miles/stacks (Katalog & Schema)"] --> ManifestSpec["Manifest-Schema (ellmos-stack-manifest-v1)"]
    Catalog --> Stack1["201miles-stack (Forschung & Wissensautomatisierung)"]
    Catalog --> Stack2["agent-ops-stack (manifestbasierte Git-Fetch-Vorlage)"]

    Stack1 --> M1["Ollama / Rinnsal / KnowledgeDigest / n8n"]
    Stack2 --> M2["Im Manifest gelistete Module"]
```

## Einstieg

| Bedarf | Start |
|----------------|------------|
| Liste aller Stacks und ihres Zwecks | [Katalog](#katalog) unten |
| Verstehen, was ein „Stack" ist und warum Manifeste statt Codekopien | [Was ist ein Stack](#was-ist-ein-stack) unten |
| Gemeinsame Manifest-Feldreferenz | [`docs/manifest-schema.md`](docs/manifest-schema.md) |
| Durchgerechnetes Beispiel eines Manifests + Installers | [`open201miles/agent-ops-stack`](https://github.com/open201miles/agent-ops-stack) |

## Katalog

| Stack | Fokus | Status | Repository |
|-------|-------|--------|-------------|
| **201miles-stack** | Selbst-gehostete KI-Forschungs- und Wissensautomatisierung (Ollama + n8n + Rinnsal + KnowledgeDigest + Research-Pipeline) | Aktiv | [open201miles/201miles-stack](https://github.com/open201miles/201miles-stack) |
| **agent-ops-stack** | Manifestbasierte Git-Fetch-Vorlage für lokale CLI-Agentenwerkzeuge; Installer klont aufgeführte Module und meldet deklarierte Verdrahtungslabels; die Einrichtung folgt den Anleitungen der jeweiligen Module | Aktiv | [open201miles/agent-ops-stack](https://github.com/open201miles/agent-ops-stack) |
| research-stack | Akademische Forschung & Literatur: PubMed/arXiv-Pipelines, Bibliografie-Werkzeuge, Zitationsnetzwerke | Geplant | — |
| dev-stack | Softwareentwicklung & DevOps: Code-Analyse, CI/CD-Integration, Repo-Monitoring | Geplant | — |
| media-stack | Content-Erstellung & Medien: Transkription, Zusammenfassung, Medien-Pipelines | Geplant | — |

Die `201miles-stack`-Zeile (vormals `ellmos-stack`) und die geplanten Research-/Dev-/Media-Spezialisierungen
stammen aus der **Stack-Family**-Tabelle in
[open201miles/201miles-stack](https://github.com/open201miles/201miles-stack#stack-family); dieser
Katalog soll langfristig die eine zentrale Quelle für diese Familie werden.
`agent-ops-stack` ist eine zweite, unabhängige Familie mit eigenem Manifest, getrennt von
der ursprünglichen Familientabelle von `201miles-stack`.

## Was ist ein Stack

Die Leitidee der **mile201**-Kompositionsarchitektur (`open201miles`): **Die Installation
IST der Bauplan.** Statt Prosa-Dokumentation zu schreiben, die beschreibt, wie
Komponenten verdrahtet sein *sollten*, und zu hoffen, dass die echte Installation dazu
passt, liefert ein Stack eine Manifest-Datei, die ein Installer liest und direkt
umsetzt. Das Manifest ist zugleich Spezifikation und ausführbarer Plan.

Konkret wird von einem Stack-Repository erwartet:

1. **Ein Manifest** (JSON), das jedes komponierte Modul als Referenz auf ein echtes,
   eigenständig publizierbares Repository auflistet — nie eine einkopierte Codebasis.
   Siehe [`docs/manifest-schema.md`](docs/manifest-schema.md) für das genaue v1-Schema-Tag
   (`ellmos-stack-manifest-v1`, aus Kompatibilitätsgründen beibehalten), das alle Stacks in diesem Katalog teilen.
2. **Ein schlanker Installer**, der das Manifest liest und die aufgeführten Module
   klont/verdrahtet — keine stack-spezifische Logik über „Manifest lesen, danach
   handeln" hinaus.
3. **Ein README**, das Zweck des Stacks, Rolle jedes Moduls und die Verbindung der
   deklarierten `provides`/`consumes`-Fähigkeiten erklärt (ein kleines
   Verdrahtungsdiagramm zeigt das meist am klarsten).

Das hält jedes Stack-Repository klein: Komposition und Dokumentation, kein Monorepo
kopierten Quellcodes.

## Einen neuen Stack in diesen Katalog aufnehmen

1. Das eigene Stack-Repository unter `open201miles` mit einem Manifest nach
   `ellmos-stack-manifest-v1` publizieren (siehe [`docs/manifest-schema.md`](docs/manifest-schema.md)).
2. Eine Zeile im [Katalog](#katalog) oben ergänzen.
3. Falls das [open201miles `.github`](https://github.com/open201miles/.github)-Organisationsprofil
   Stacks auflistet, den neuen Stack dort ebenfalls verlinken.

## Lizenz

MIT

---

## Haftung / Liability

Dieses Projekt ist eine **unentgeltliche Open-Source-Schenkung** im Sinne der §§ 516 ff. BGB. Die Haftung des Urhebers ist gemäß **§ 521 BGB** auf **Vorsatz und grobe Fahrlässigkeit** beschränkt.
