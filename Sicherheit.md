# Sicherheit

HearthIDEA lässt KI-Agents Code lesen, ändern und ausführen. Das Sicherheitskonzept geht deshalb davon aus, dass **ein Agent sich falsch verhalten kann** – durch Fehler, durch manipulierte Inhalte im Repository (Prompt Injection) oder durch bösartige Plugins – und begrenzt, was er dann anrichten kann.

## Bedrohungsmodell

| Was geschützt wird | Wovor |
|---|---|
| Zugangsdaten auf dem Mac: SSH-Schlüssel, GPG, AWS, Keychains, Cookies | Auslesen und Abfließen durch Agents, Builds oder Plugins |
| Dateien außerhalb des Projekts, Shell- und Agent-Konfiguration | Veränderung, z. B. um später **außerhalb** der Sandbox Code auszuführen (Hooks, `.zshrc`, MCP-Server) |
| Netzwerk | Datenabfluss an beliebige Hosts |
| Die App selbst | Code-Ausführung über die WebView (XSS), über IPC-Parameter oder über heruntergeladene Komponenten |

Nicht im Fokus: ein Angreifer, der bereits als Nutzer auf dem Mac Code ausführt, sowie die Sicherheit der Agent-Anbieter selbst.

## Sandbox (nono / Seatbelt)

Agents, Build-Tasks und Git-Netzwerk-Operationen laufen in [nono](https://github.com/nolabs-ai/nono), das auf macOS die Seatbelt-Sandbox des Kernels nutzt. Die Rechte entstehen an **einer** Stelle (`crates/hearth-sandbox/src/policy.rs`): Zweck + Kontext → `SandboxPolicy` → nono-Profil. Die Funktion ist rein (kein Dateizugriff) und mit Golden-Tests abgesichert.

| Zweck | Dateien | Netzwerk | Besonderheiten |
|---|---|---|---|
| **Agent** (je CLI) | Projektordner und Laufordner schreibbar; privater Konfigurationsordner des Agents; Toolchains nur lesend | Allowlist: nonos Developer-Profil + API-Hosts des Agents + eigene Freigaben | Keychain nur, wenn der Agent sein Login dort hält und es erlaubt ist |
| **Build** | wie oben, plus private Build-Caches | Allowlist + `localhost:*` (Dev-Server, Helfer) | Debug-Läufe öffnen genau den JDWP-Port |
| **GitNetwork** | Projekt; `~/.ssh` nur lesend, `known_hosts` schreibbar; Keychain | Remote-Hosts des Repos, TCP 22 | Transport-Einstellungen nur aus der globalen Git-Config, nie aus dem Repo |
| **GitLocal** | Projekt | keins | keine Schlüssel, kein Keychain |

**Geschützte Bereiche** (`hearth_core::settings::protected_reason`): `~/.ssh`, `~/.gnupg`, `~/.aws`, `~/Library/Keychains`, `~/Library/Cookies` sind als Arbeits- oder Zusatzordner gesperrt; Konfiguration (`~/Library`, `~/.claude*`, `~/.codex`, `~/.gemini`, `~/.copilot`, `~/.config`, Shell-Startdateien, HearthIDEAs eigener Support-Ordner) ebenso. Arbeitsordner müssen unterhalb von `~` liegen.

**Schreibschutz gegen „Ausbruch über später“:** In jeder Sandbox sind per Seatbelt-Regel `.git/hooks` des Projekts und alle Dateien des Agent-Ordners schreibgeschützt, die Befehle ausführen (Hooks, MCP-Server, `notify`, Plugins).

**Private Agent-Konfiguration** (`agent_home.rs`): Jeder Agent bekommt einen eigenen Konfigurationsordner unter HearthIDEAs Support-Ordner. Anweisungen, Skills und Commands des Nutzers werden nur lesend verlinkt, Einstellungen einmal kopiert – nichts fließt in `~/.claude` & Co. zurück. So kann ein Agent keinen Hook hinterlegen, der beim nächsten normalen Aufruf **ohne** Sandbox läuft.

**Credentials:** Zugangsdaten für die Sandbox liegen im Keychain. Im Modus *Proxy* sieht der Prozess nur einen Platzhalter; nonos Proxy setzt das echte Token als Header ein, und nur für HTTPS-Ziele. Der Modus *Env* gibt den Wert direkt als Umgebungsvariable weiter (bequemer, aber für den Prozess lesbar).

## Schutzmaßnahmen je Bereich

| Bereich | Maßnahme | Ort |
|---|---|---|
| WebView | Strenge CSP: `script-src 'self'`, `connect-src` nur IPC; Markdown immer durch DOMPurify | `src-tauri/tauri.conf.json`, `src/**` |
| Tauri-Rechte | Nur `core`, `dialog`, `opener`, `notification`; kein `fs`/`shell`-Plugin für die WebView | `src-tauri/capabilities/default.json` |
| IPC-Parameter | Projektordner absolut und existierend (`root()`), Dateipfade relativ ohne `..` (`safe_relative`); Tasks, Engines, Server nur per ID, die der Kern neu auflöst | `src-tauri/src/commands/*` |
| Git (Host) | Nur Lesen und Index-Änderungen, unter `sandbox-exec` ohne Netz; Hooks, Pager, Filter, Helper und Transports neutralisiert | `hearth-git/src/host.rs` |
| Git (Netz/Schreiben) | Feste Operationen, nur in der nono-Sandbox | `hearth-git/src/ops.rs` |
| CI/Review | Tokens im Keychain pro bestätigtem Origin, getrennt nach Lesen/Schreiben; keine Redirects | `hearth-ci` |
| Plugins | Fetch nur per HTTPS, flach, ohne Git-Hooks; Code läuft nie auf dem Host, nur in der Agent-Sandbox; ausführbare Teile (Hooks, MCP-, LSP-Server) brauchen Zustimmung, gebunden an einen Fingerprint – geänderte Befehle fragen erneut | `hearth-plugins` |
| Agent Hooks | Hook-Dateien stammen aus dem Repository (und der Agent kann sie schreiben); sie laufen erst, wenn genau dieser Inhalt freigegeben wurde (Freigabe außerhalb des Projekts gespeichert); keine Hook-Schleifen | `hearth-agents/src/hooks.rs` |
| Container | Engine nur per ID, jede Aktion löst sie neu auf; Erstell-Parameter in `--flag=value`-Form validiert | `hearth-docker` |
| Debugger | JDWP und DAP nur auf `127.0.0.1`; feste Liste erlaubter DAP-Requests | `hearth-build/runner.rs`, `hearth-debug` |
| Actuator | Nur feste Endpunkte, nur `127.0.0.1`, ohne Proxy und ohne Redirects, Antwort größenbegrenzt | `src-tauri/src/commands/build.rs` |
| Downloads | Spring Tools und java-debug mit festgelegter Version und Prüfsumme; npm-Installationen mit `--ignore-scripts` | `hearth-lsp/src/servers.rs` |
| Installation | `install.sh` prüft die SHA-256-Summe des Release-Zips | `install.sh` |

## Bekannte Risiken und Empfehlungen

Ehrliche Bestandsaufnahme (Stand 2.4.2), sortiert nach Bedeutung.

### 1. Sprachserver laufen ohne Sandbox — **hoch**

jdtls, Spring Tools, tsserver, gopls, rust-analyzer und der YAML-Server starten direkt auf dem Host. Einige führen dabei **Code aus dem Projekt** aus:

- **rust-analyzer** führt standardmäßig `build.rs`-Skripte und Proc-Macros aus.
- **jdtls** importiert Gradle-Projekte, das wertet `build.gradle(.kts)` aus.

Ein präpariertes Repository kann so beim bloßen Öffnen einer Datei Code außerhalb der Sandbox ausführen – genau das, was die Sandbox sonst verhindert.

*Empfehlung:* Sprachserver in einer eigenen nono-Sandbox starten (Projekt lesend, Cache-Ordner schreibbar, Netz nur für Abhängigkeits-Downloads) oder für nicht vertrauenswürdige Projekte Build-Skripte/Gradle-Import abschalten (Workspace-Trust).

### 2. Actuator-Endpunkte im Netzwerk erreichbar — **mittel**

Für Spring-Boot-Läufe aus HearthIDEA wird `MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE` um `beans,env,health,info,mappings` erweitert. Spring Boot lauscht standardmäßig auf **allen** Netzwerkschnittstellen; die Endpunkte sind dann im lokalen Netz erreichbar. Werte in `/env` maskiert Spring Boot 3 standardmäßig, Beans, Mappings und Property-Namen aber nicht.

*Empfehlung:* Actuator für diese Läufe auf einen eigenen Port an `127.0.0.1` legen (`MANAGEMENT_SERVER_PORT` + `MANAGEMENT_SERVER_ADDRESS=127.0.0.1`) und das Spring-Fenster dorthin verbinden.

### 3. App nicht notarisiert, Prüfsumme vom selben Ort — **mittel**

Die App ist ad-hoc signiert, nicht notarisiert; Installer und Homebrew-Cask entfernen das Quarantäne-Attribut. Die SHA-256-Summe kommt aus demselben GitHub-Release wie das Zip – sie schützt vor beschädigten Downloads, nicht vor einem kompromittierten Release.

*Empfehlung:* Developer-ID-Signatur und Notarisierung; alternativ signierte Prüfsummen (z. B. minisign) mit fest im Installer hinterlegtem öffentlichen Schlüssel.

### 4. Sprachserver-Downloads ohne festgelegte Version — **mittel**

jdtls (`latest`-Snapshot), rust-analyzer (neuestes Release), gopls (`@latest`) und die npm-Pakete werden ohne festgelegte Version bzw. Prüfsumme geladen (nur HTTPS). Zusammen mit Risiko 1 laufen sie ohne Sandbox.

*Empfehlung:* Versionen und Prüfsummen festlegen und per Renovate aktualisieren, wie bei Spring Tools und java-debug.

### 5. Sandbox global abschaltbar — **Hinweis**

In den Einstellungen lässt sich die Sandbox ausschalten; dann laufen Agents, Builds und Git direkt auf dem Mac. *Empfehlung:* deutlicher, dauerhafter Hinweis in der Oberfläche, solange sie aus ist.

### 6. Breite Rechte für Builds und Keychain — **niedrig**

- Builds dürfen alle Ports auf `localhost` erreichen, also auch lokale Datenbanken oder Admin-Oberflächen.
- Agents, die ihr Login im Keychain halten, bekommen Zugriff auf `~/Library/Keychains`. Einzelne Einträge schützt macOS weiterhin über ihre Zugriffsregeln, und der Ordner ist für Arbeitsordner gesperrt.

*Empfehlung:* Ports für Builds pro Projekt einschränkbar machen; Keychain-Zugriff in den Agent-Einstellungen sichtbar machen.

### 7. Debug-Port ohne Authentifizierung — **niedrig**

JDWP hat keine Authentifizierung. Solange ein Debug-Lauf wartet, kann sich jeder lokale Prozess auf den (zufälligen) Port auf `127.0.0.1` verbinden. Das ist bei IDEs üblich, betrifft nur lokale Prozesse und nur die Laufzeit.

## Sicherheitsprobleme melden

Bitte nicht als öffentliches Issue, sondern über GitHubs *Private vulnerability reporting* im Repository (Tab *Security*), falls aktiviert, oder direkt an die Maintainer.
