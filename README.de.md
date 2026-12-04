# Christoph Ludwig genannt Grosse

## Applied AI & Agent Systems Engineer

Ich entwerfe und implementiere KI-Systeme, die auch unter realen Bedingungen verständlich bleiben: auf Edge-Hardware, bei lokaler Ausführung, wechselnden Zuständen, Modellfehlern und der Notwendigkeit, Abläufe nachträglich erklären zu können.

Mein Schwerpunkt liegt auf prüfbarer und testbarer Entwicklung: deterministische Agenten-Orchestrierung, lokale Edge-KI, Datenpipelines mit Herkunftsnachweisen, Sicherheitsgrenzen und Verifikationswerkzeuge.

Meine Arbeit verbindet angewandte KI mit ernsthaftem Systems Engineering:

- deterministische Control Planes für KI-Agenten
- Datenaufbereitung und Trainingsworkflows mit Provenienz
- lokale LLM-Laufzeitarchitektur und explizite Sicherheitsgrenzen
- hardwareunabhängige Sprachassistenten-Architektur
- reproduzierbare Tests, Receipts, Zustandswechsel und Wiederanlaufpfade

## Zielrollen

AI Engineer, LLM Infrastructure Engineer, Applied AI Engineer, Agent Systems
Engineer, Edge AI Engineer oder AI Platform Engineer – überall dort, wo
zuverlässige Modellintegration und starkes Software Engineering gleichermaßen
zählen.

## Ausgewählte Projekte

| Projekt | Was es zeigt |
|---|---|
| [Optimismus Prime](https://github.com/Chappie-2Pac/optimismus-prime) | SQLite-CAS-Zustandswechsel, Lease Fencing, deterministisches Dispatching, Receipts, Replay-Behandlung und Recovery |
| [Chappie](https://github.com/Chappie-2Pac/chappie-public) | Provenienzorientierte Datenaufbereitung, deterministische Teaching Units, Qualitätsgates und Unsloth/QLoRA-Trainingsorchestrierung |
| [Seniorbot](https://github.com/Chappie-2Pac/seniorbot) | ASR → Dialog → lokales LLM → TTS mit austauschbaren Adaptern und begrenztem Zustand |

Chappie verbindet seinen Orchestrierungskern mit einer integrierten Datenaufbereitung: Quellenextraktion, Provenienz, Chunking, Teaching-Unit-Erzeugung, Validierung, Review und Export führen in einen GPU-orientierten Unsloth/QLoRA-Trainingspfad. Das öffentliche Repository zeigt die reproduzierbare Engineering-Oberfläche; private Datensätze, Modellgewichte und Laufzeitartefakte bleiben außerhalb des öffentlichen Snapshots.

Die Implementierung entstand iterativ in einem privaten Workspace mit
hunderten Commits; die öffentlichen Repositories sind bewusst kuratierte
Source-only-Release-Snapshots und nicht die vollständige private
Entwicklungshistorie.

## Verifikation

- [![Optimismus Prime CI](https://github.com/Chappie-2Pac/optimismus-prime/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Chappie-2Pac/optimismus-prime/actions/workflows/ci.yml) Vollständige Control-Plane-Testsuite: 1.131 Tests lokal bestanden; CI führt dieselbe Suite unter Python 3.11 aus
- [![Chappie CI](https://github.com/Chappie-2Pac/chappie-public/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Chappie-2Pac/chappie-public/actions/workflows/ci.yml) [Öffentlicher Chappie-v1.0.4-Release](https://github.com/Chappie-2Pac/chappie-public/releases/tag/v1.0.4) mit 618 bestandenen Offline-Tests, 9 übersprungenen Tests, einem Workflow-Demo-Receipt und Rust-Engine-Smoke-Tests
- [![Seniorbot CI](https://github.com/Chappie-2Pac/seniorbot/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Chappie-2Pac/seniorbot/actions/workflows/ci.yml) [Seniorbot-v0.1.1-Release](https://github.com/Chappie-2Pac/seniorbot/releases/tag/v0.1.1) mit Testmatrix für Python 3.10–3.12

## Proof-Galerie

| Chappie CLI und tmux-Sidebar | Optimismus-Prime-Release-Gate | Seniorbot-Pipelinevertrag |
|---|---|---|
| ![Chappie tmux proof](https://raw.githubusercontent.com/Chappie-2Pac/chappie-public/v1.0.4/docs/assets/chappie-tmux-proof.svg) | ![Optimismus verification proof](https://raw.githubusercontent.com/Chappie-2Pac/optimismus-prime/v1.0.1/docs/assets/optimismus-verification-proof.svg) | ![Seniorbot pipeline proof](https://raw.githubusercontent.com/Chappie-2Pac/seniorbot/v0.1.1/docs/assets/seniorbot-pipeline-proof.svg) |

Die Bilder sind illustrative Terminal-Transkriptkarten auf Basis realer lokaler
Läufe, keine Screenshots oder generierten Produkt-Mockups.

## Formulierung für den Lebenslauf

> Entwicklung eines deterministischen, auditierbaren LLM-Data-Engineering- und
> Fine-Tuning-Frameworks mit Python und Rust, CUDA/QLoRA-Trainingspfaden,
> Provenienz- und Qualitätsgates, expliziter Access-Guard-Sicherheitsschicht
> sowie Edge-Deployment-Verträgen für Jetson-Klasse-Hardware.

## So entwickle ich KI-Systeme

1. Zustände, Verträge und Fehlerbilder definieren, bevor Modellfunktionen ergänzt werden.
2. Provenienz und Nachweise nahe an Daten und Ausführung halten.
3. Sicherheitsentscheidungen explizit im Code abbilden, statt auf Prompt-Konventionen zu vertrauen.
4. Test-Harness und Wiederanlaufpfad als Teil des Features bauen.
5. Wiederverwendbare Engineering-Komponenten von hardware-, daten- und deploymentspezifischem Betrieb trennen.

## Kerntechnologien

Python · POSIX Shell · SQLite · Git · Linux · pytest · lokale LLM-Laufzeiten · Unsloth/QLoRA · ASR/TTS-Adapterdesign · YAML/JSON-Workflow-Verträge · Provenienz- und Datenqualitätstools · explizite Sicherheitsgrenzen

## Portfolio-Fallstudien

- [Chappie – Daten- und QLoRA-Pipeline](https://werkstatt-core.ludwig-grosse484994.chatgpt.site/chappie)
- [Seniorbot – lokaler Edge-Sprachassistent](https://werkstatt-core.ludwig-grosse484994.chatgpt.site/seniorbot)
- [Optimismus Prime – Agenten-Orchestrierung](https://werkstatt-core.ludwig-grosse484994.chatgpt.site/optimismus-prime)
- [Über meinen Engineering-Ansatz](https://werkstatt-core.ludwig-grosse484994.chatgpt.site/about)

## Einstieg

- [Optimismus-Prime-Architektur](https://github.com/Chappie-2Pac/optimismus-prime#architecture)
- [Chappie-v1.0.4-Quickstart](https://github.com/Chappie-2Pac/chappie-public#quick-start)
- [Chappie-Offline-Demo](https://github.com/Chappie-2Pac/chappie-public#offline-demo) als modell- und GPU-freier erster Nachweis
- [Chappie-CLI-Einstiegspunkt](https://github.com/Chappie-2Pac/chappie-public/blob/v1.0.4/scripts/run_chappie_tmux.py)
- [Seniorbot-Pipeline](https://github.com/Chappie-2Pac/seniorbot#architecture)

## Kontakt

Portfolio: [Werkstatt Core](https://werkstatt-core.ludwig-grosse484994.chatgpt.site/)

LinkedIn: [Christoph Ludwig genannt Grosse](https://linkedin.com/in/christoph-ludwig-enannt-grosse-a7b830452)

E-Mail: [ludwig-grosse@gmx.de](mailto:ludwig-grosse@gmx.de)
