# Architektur

HearthIDEA ADE ist eine Tauri-2-Anwendung: Ein Rust-Prozess enthält die gesamte Logik und startet alle externen Prozesse; die Oberfläche ist eine React/TypeScript-App im WebView (WKWebView), die ausschließlich über Tauri-IPC mit dem Kern spricht.

```mermaid
flowchart LR
  subgraph UI["WebView: React / TypeScript"]
    WB[Workbench<br/>Title Bar, Stripes, Islands]
    TW[Tool Windows<br/>src/features/*]
    ED[Editor<br/>CodeMirror 6]
  end
  subgraph Core["Rust-Prozess (src-tauri)"]
    CMD[IPC-Commands<br/>~130 Befehle]
    EV[Events<br/>host · build · lsp · debug · fs · menu]
    CR[Fach-Crates<br/>crates/hearth-*]
  end
  subgraph Ext["Externe Prozesse"]
    NONO[nono-Sandbox<br/>Agents, Builds, Git]
    LS[Sprachserver<br/>jdtls, Spring Tools, tsserver, gopls, rust-analyzer, YAML]
    DCK[docker / limactl / nerdctl]
    APP[Laufende Apps<br/>Actuator, JDWP]
  end
  UI -- invoke --> CMD
  EV -- emit --> UI
  CMD --> CR
  CR --> NONO
  CR --> LS
  CR --> DCK
  CR --> APP
```

## Schichten

| Schicht | Ort | Aufgabe |
|---|---|---|
| Oberfläche | `src/` | Workbench (`src/workbench`), Tool Windows (`src/features/*`), Komponenten und Icons (`src/ui`), Zustand und Aktionen (`src/lib`) |
| App-Hülle | `src-tauri/` | Tauri-Setup, Menü, Dateibeobachter, IPC-Commands (`src-tauri/src/commands/*`), globaler Zustand (`state.rs`) |
| Fach-Crates | `crates/hearth-*` | Die eigentliche Logik, ohne Tauri-Abhängigkeit und einzeln testbar |
| Externe Werkzeuge | – | nono, git, Build-Tools, Sprachserver, Container-CLIs – immer als eigene Prozesse |

## Fach-Crates

```mermaid
flowchart TB
  core[hearth-core<br/>Fehler, Pfade, Einstellungen]
  sandbox[hearth-sandbox<br/>Policies, nono-Profile, Agent-Homes, Keychain]
  agents[hearth-agents<br/>PTYs, Status, Journal, Hooks]
  git[hearth-git<br/>Host-Reads, Sandbox-Ops]
  build[hearth-build<br/>Erkennung, Runner, Maven]
  ci[hearth-ci<br/>GitHub / GitLab]
  plugins[hearth-plugins<br/>Marketplace, Consent]
  specs[hearth-specs<br/>Spec-Workflow]
  search[hearth-search<br/>Index, Suche, Reports]
  lsp[hearth-lsp<br/>Sprachserver]
  debug[hearth-debug<br/>DAP-Client]
  docker[hearth-docker<br/>Container-Engines]
  sandbox --> core
  agents --> sandbox
  agents --> plugins
  git --> sandbox
  build --> sandbox
  plugins --> sandbox
  ci --> git
  ci --> sandbox
  specs --> core
  lsp --> core
  debug --> lsp
  docker --> core
```

| Crate | Verantwortung |
|---|---|
| `hearth-core` | Fehlertyp `HearthError`/`HearthResult`, Datenordner, Sandbox-Einstellungen des Nutzers, Pfadprüfungen (`safe_relative`, geschützte Bereiche) |
| `hearth-sandbox` | Einzige Quelle aller Sandbox-Rechte: Zweck + Kontext → `SandboxPolicy` → nono-Profil (JSON). Agent-Katalog, private Agent-Konfigurationsordner, Keychain-Zugriff, Status-Hooks, Journal-Helfer |
| `hearth-agents` | PTY-Host für Agent-Sitzungen und Terminals, Statuserkennung (Hooks, Notify, OSC 7501, Bell), Journal, Agent Hooks |
| `hearth-git` | Gehärtete Lese-Operationen auf dem Host (`host`), feste Schreib- und Netzwerkoperationen in der Sandbox (`ops`), Commit-Message-Generator |
| `hearth-build` | Erkennung von Maven, Gradle, npm, Go, Make und `.hearth/tasks.json`; Maven-Projektmodell und Goals; Runner mit Health-Checks; Debug-Varianten (JDWP); Actuator-Freigabe für Spring-Boot-Läufe |
| `hearth-ci` | Pipelines, Pull/Merge Requests für GitHub (inkl. Enterprise) und GitLab; Tokens pro Origin im Keychain |
| `hearth-plugins` | Agent-Plugin-Marketplace: Kataloge, gehärteter Fetch, Fähigkeitsanzeige, Zustimmung (Fingerprint), Einbindung in die Sandbox |
| `hearth-specs` | Spec-driven Development: Dokumente, Freigaben, Analyse, Prompts |
| `hearth-search` | Eigenständig (keine internen Abhängigkeiten): Datei-/Symbolindex, Textsuche, Find Usages, Mermaid-Scan, Test- und Coverage-Reports, Testpyramide |
| `hearth-lsp` | Sprachserver finden, installieren, starten; JSON-RPC-Client; Brücke Spring Tools ↔ jdtls |
| `hearth-debug` | Debug Adapter Protocol über TCP (java-debug in jdtls), feste Liste erlaubter Requests |
| `hearth-docker` | Container-Engines (Docker-Kontexte, Lima, Colima, OrbStack, Rancher Desktop) über die `docker`- bzw. `nerdctl`-CLI |

## Kommunikation zwischen Oberfläche und Kern

**Commands (Request/Response).** Die Oberfläche ruft über `invoke` rund 130 Tauri-Commands auf (`src/lib/ipc.ts` ↔ `src-tauri/src/commands/*`). Konventionen:

- Projektpfade kommen absolut und werden mit `root()` geprüft; Dateipfade kommen relativ und werden mit `safe_relative()` auf den Projektordner beschränkt (kein `..`, kein absoluter Pfad).
- Die Oberfläche benennt Dinge nur über IDs (Task-ID, Engine-ID, Server-ID). Der Kern löst sie selbst neu auf – z. B. darf `build_start` nur Tasks starten, die die Erkennung im Projekt gefunden hat.
- Blockierende Arbeit läuft über `blocking()` im Thread-Pool, Fehler kommen als `HearthError` mit Art und Text.

**Events (Push).** Der Kern sendet Zustandsänderungen per `app.emit`:

| Event | Inhalt |
|---|---|
| `host` | Agent-Sitzungen: Liste, Terminal-Ausgabe (base64), Aufmerksamkeit (Frage, fertig, Fehler), geänderte Dateien |
| `build` | Build-Läufe: Zustand, Ausgabe |
| `lsp` | Sprachserver: startet, bereit, fehlt, Fehler |
| `debug` | DAP-Events einer Debug-Sitzung (gestoppt, Ausgabe, Breakpoints …) |
| `fs` | Dateiänderungen im Projekt (Dateibeobachter) |
| `menu` | Aktionen aus dem macOS-Menü |

## Oberfläche

- **Workbench** (`src/workbench`): Title Bar mit Projekt-, Branch- und Run-Widget; Stripes links, rechts und unten; Islands-Layout; Tool Windows sind frei zwischen den Seiten verschiebbar und lassen sich pro Seite teilen (Split).
- **Tool Windows** (`src/features/*`): je Feature ein Ordner, im Register `src/workbench/registry.tsx` lazy geladen. Einige erscheinen nur bei passendem Projekt (Git-Repository, Maven, Spring Boot).
- **Zustand:** ein globaler Store (`src/lib/store.ts`) mit `get`/`set`/`useStore`, Aktionen in `src/lib/actions.ts`, feature-eigene Stores (z. B. Breakpoints in `debugState.ts`, im `localStorage` pro Projekt).
- **Mock-Modus:** `?mock` im Vite-Dev-Server ersetzt die IPC durch `src/lib/mock.ts` (Vorschau ohne Tauri, auch für Tests im Browser).
- **i18n:** Englische Texte im Code, deutsche Übersetzungen in `src/lib/i18n*.ts`.

## Externe Prozesse

| Prozess | Gestartet von | Sandbox | Verbindung |
|---|---|---|---|
| Agent-CLIs, Terminals | `hearth-agents` | nono (Zweck *Agent*) | PTY |
| Build-Tasks und Services | `hearth-build` | nono (Zweck *Build*) | Pipes, Health-Probes per HTTP |
| Git (fetch, push, commit, merge …) | `hearth-git::ops` | nono (*GitNetwork* / *GitLocal*) | Pipes |
| Git (Lesen) | `hearth-git::host` | `sandbox-exec`, ohne Netz | Pipes |
| Sprachserver | `hearth-lsp` | **keine** (siehe [[Sicherheit]]) | stdio, LSP |
| java-debug | in jdtls | – | DAP über TCP auf 127.0.0.1 |
| Zu debuggende JVM | Build-Runner | nono (*Build*) | JDWP auf 127.0.0.1 |
| `docker`, `limactl`, `nerdctl` | `hearth-docker` | keine (braucht den Engine-Socket) | Pipes |

### Sprachserver und die Spring-Tools-Brücke

Pro Projekt und Sprache läuft ein Server, gestartet beim ersten Bedarf. Spring Tools holt seine Java-Daten von jdtls; HearthIDEA vermittelt:

```mermaid
sequenceDiagram
  participant S as Spring Tools (Boot LS)
  participant H as HearthIDEA (hearth-lsp)
  participant J as jdtls (+ Spring-Bundles)
  S->>H: sts/addClasspathListener {callbackCommandId}
  H->>J: workspace/executeCommand sts.java.addClasspathListener [id]
  J-->>H: workspace/executeClientCommand sts4.classpath.<id> [uri, name, …]
  H->>S: workspace/executeCommand sts4.classpath.<id>
  Note over H: merkt sich Projektname je URI
  H->>S: spring/index/beans {projectName}
  S-->>H: Beans mit Injection Points und Request-Mappings
```

### Debugging (Java/Spring)

1. Der Runner startet den Task mit JDWP-Agent auf einem freien Port (`127.0.0.1`), die Sandbox erlaubt genau diesen Port.
2. Sobald die JVM „Listening for transport dt_socket“ meldet, startet `hearth-lsp` in jdtls eine java-debug-Sitzung (`vscode.java.startDebugSession`) und erhält deren DAP-Port.
3. `hearth-debug` verbindet sich per DAP, setzt die Breakpoints und leitet Events an die Oberfläche.

## Datenhaltung

| Ort | Inhalt |
|---|---|
| `~/Library/Application Support/Hearth` | Einstellungen, private Agent-Konfigurationsordner, Plugins (`plugins/`), Sprachserver (`language-servers/`), Laufordner der Sitzungen |
| `~/Library/Caches/Hearth` | jdtls-Workspaces pro Projekt, Build-Caches |
| Login-Keychain | Credentials für die Sandbox (Dienst `nono`), CI-Tokens (`hearth-gitlab`), Agent-Logins |
| Projekt: `.hearth/` | Specs, Steering, Agent Hooks, eigene Tasks (`tasks.json`), Testebenen (`tests.json`) – kompatibel mit Hearth 1.x |
| WebView `localStorage` | UI-Zustand: Layout, Maven-Optionen, Breakpoints pro Projekt |

## Build, Tests und Release

- **Entwicklung:** `npm run tauri dev`; Typecheck `npx tsc --noEmit`; Tests `npx vitest run` und `cargo test --workspace`; Live-Tests der Sprachserver mit `cargo test -p hearth-lsp --test live -- --ignored`.
- **Release:** `scripts/release.sh vX.Y.Z` prüft einen sauberen, synchronen `main`, führt die Tests aus, setzt die Versionen, übernimmt den Abschnitt „Unveröffentlicht“ aus dem Changelog, taggt und pusht. GitHub Actions (`ci.yml`) baut und veröffentlicht App-Zip, SHA-256, `latest-version.txt`, Changelog und `install.sh`.
- **Verteilung:** `install.sh` (prüft SHA-256) oder Homebrew-Cask im Tap `botgarten/homebrew-tap`; die App prüft beim Start auf neue Versionen.
- **Abhängigkeiten:** Renovate (`.github/workflows/renovate.yml`) schlägt Updates vor.
