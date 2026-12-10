# Use-Cases

Typische Abläufe in HearthIDEA ADE, jeweils mit den beteiligten Tool Windows und dem, was dabei im Hintergrund passiert.

## Akteure

| Akteur | Rolle |
|---|---|
| **Entwickler:in** | arbeitet in der IDE, gibt Agents Aufgaben, prüft und committet |
| **Coding-Agent** | Claude Code, Codex, GitHub Copilot CLI, OpenCode oder Gemini CLI – läuft in einer nono-Sandbox |
| **Externe Systeme** | Git-Remotes, GitHub/GitLab, Paket-Registries, Container-Engines, laufende Apps |

```mermaid
flowchart LR
  Dev((Entwickler:in))
  Agent((Coding-Agent))
  subgraph H[HearthIDEA ADE]
    UC1[Agent-Aufgabe ausführen]
    UC2[Spec-driven entwickeln]
    UC3[Bauen, Starten, Testen]
    UC4[Debuggen]
    UC5[Spring-Boot-App untersuchen]
    UC6[Container verwalten]
    UC7[Ändern, Reviewen, Committen]
    UC8[CI/CD verfolgen]
    UC9[Code navigieren und suchen]
    UC10[Agents erweitern]
  end
  Dev --> UC1 & UC2 & UC3 & UC4 & UC5 & UC6 & UC7 & UC8 & UC9 & UC10
  Agent --> UC1 & UC2
```

---

## UC1 – Agent eine Aufgabe erledigen lassen

**Ziel:** Ein Agent setzt eine Änderung um, ohne Zugriff auf Zugangsdaten oder Dateien außerhalb des Projekts.

1. *Agents* (⌘2) › neue Sitzung, Agent und ggf. Modell wählen.
2. HearthIDEA erzeugt ein nono-Profil (Projekt schreibbar, Netzwerk-Allowlist, privater Konfigurationsordner) und startet die CLI in einem PTY.
3. Der Status (arbeitet / wartet / braucht dich / fertig) kommt über Hooks und Terminal-Signale; Rückfragen erscheinen als Benachrichtigung.
4. Der Agent protokolliert Schritte, Entscheidungen und Fragen im *Journal*.
5. Geänderte Dateien erscheinen sofort im Editor und im *Commit*-Fenster.

**Varianten:** mehrere Sitzungen parallel; *Agent Chat* (⌘⇧C) als Seitenleiste; Sitzungen fortsetzen; Shell-Terminal in derselben Sandbox.

## UC2 – Spec-driven Development

**Ziel:** Größere Features strukturiert umsetzen: Requirements → Design → Tasks → Umsetzung.

1. *Specs* › neue Spec; der Agent entwirft die Requirements, die Entwickler:in gibt sie frei.
2. Danach Design und Task-Liste, jeweils mit Freigabe (gespeichert in `.hearth/specs/<slug>/spec.json`).
3. Tasks werden einzeln oder nacheinander vom Agent umgesetzt; *Steering*-Dateien geben projektweite Regeln vor.
4. Kiros `.kiro/specs/` wird mitgelesen.

## UC3 – Bauen, starten und testen

**Ziel:** Projekt bauen, Dienste starten, Tests ausführen – reproduzierbar und in der Sandbox.

- HearthIDEA erkennt Tasks aus Maven, Gradle, npm, Go, Make und `.hearth/tasks.json`.
- *Run-Widget* in der Titelleiste oder *Run* (⌘4): Task starten, Ausgabe mit klickbaren Fehlern.
- *Services* (⌘8): Dienste (z. B. Spring Boot) mit Port und Health-Check; Neustart, Stopp, Logs.
- *Maven*: Lifecycle-Phasen, Plugin-Goals, Profile, Offline/Skip Tests; mehrere Goals per ⌘-/⇧-Klick kombinieren (z. B. `clean install`).
- *Tests*: Testpyramide (Ebenen nach Konvention, anpassbar in `.hearth/tests.json`), Ergebnisse aus JUnit-Reports, Coverage.

## UC4 – Java- und Spring-Anwendungen debuggen

**Ziel:** An einer Stelle im Code anhalten und den Zustand untersuchen.

1. Breakpoints per Klick in die Editor-Leiste setzen; Rechtsklick für eine Bedingung.
2. *Debug* im Run-Widget oder in *Services* startet den Task mit JDWP; java-debug in jdtls verbindet sich.
3. Beim Anhalten: Threads, Stack Frames, Variablen (aufklappbar), Ausdrücke auswerten; Steuerung mit F9 / F8 / F7 / ⇧F8.
4. *Debug › Breakpoints*: alle Breakpoints nach Datei, aktivieren/deaktivieren, Bedingung bearbeiten, entfernen.
5. Alternativ: *An Prozess anhängen* für eine bereits laufende JVM mit JDWP-Port.

## UC5 – Spring-Boot-Anwendung untersuchen

**Ziel:** Verstehen, welche Beans es gibt, wer was injiziert und welche Endpunkte existieren.

- *Spring* › **Laufende App** (über Actuator): Beans mit Abhängigkeiten und „Injiziert in“, Request-Mappings mit Sprung zur Handler-Methode, Health mit Komponenten, Environment mit aktiven Profilen und Property-Quellen. Fehlt Actuator, zeigt das Fenster die Abhängigkeit zum Kopieren.
- *Spring* › **Code** (über Spring Tools, ohne laufende App): Beans mit Annotation und Injection Points samt passender Bean, Endpunkte aus den Controllern, Sprung zur Deklaration.
- Im Editor: Vervollständigung in `application*.properties` und `application*.yml`.

## UC6 – Container verwalten

**Ziel:** Abhängigkeiten wie Datenbanken lokal in Containern betreiben.

- *Services* › Docker: alle Engines auf dem Mac (Docker-Kontexte, Lima, Colima, OrbStack, Rancher Desktop), Container starten/stoppen/neu starten/entfernen, Logs.
- Neuer Container: Image, Name, Ports, Umgebung, Volumes, Befehl, Neustart-Verhalten.
- Mit Lima ohne Docker: VM mit Docker-Template anlegen oder `nerdctl` in der VM nutzen.

## UC7 – Ändern, reviewen und committen

**Ziel:** Änderungen (eigene oder vom Agent) prüfen und sauber einchecken.

1. *Commit* (⌘0): Änderungen auswählen, Diff ansehen, Commit-Message schreiben oder vom Agent generieren lassen (tool-loser Lauf in der Sandbox).
2. Commit / Commit und Push – Git-Schreib- und Netzwerkoperationen laufen in der Sandbox.
3. *Git* (⌘9): Log, Branches, Stashes, Konsole; Merge, Fast-Forward, Fetch.
4. Pull/Merge Requests: Liste, Diff, Mergebarkeit, Review mit Freigabe oder Änderungswunsch, „Review mit Agent“ – für GitHub (inkl. Enterprise) und GitLab.

## UC8 – CI/CD verfolgen

**Ziel:** Pipelines im Blick behalten, ohne den Browser zu öffnen.

- *CI/CD*: Pipelines bzw. Actions-Läufe des Branches mit Status, Jobs und Logs.
- Tokens werden pro Origin im Keychain abgelegt, getrennt nach Lese- und Schreibrechten.

## UC9 – Code navigieren und suchen

- *Search Everywhere* (doppelt ⇧): Dateien, Symbole, Aktionen, Text – mit Tab zwischen den Modi.
- *Find* (⌘3) / Find in Files, Find Usages, Go to Definition.
- Editor mit Code-Vervollständigung über Sprachserver (Java, TypeScript/JavaScript, Go, Rust, YAML, Spring-Boot-Konfiguration).
- *Architektur*: Mermaid-Diagramme aus der Dokumentation des Projekts, zoom- und verschiebbar.

## UC10 – Agents erweitern

**Ziel:** Agents mit Skills, Commands, Hooks oder MCP-Servern ausstatten, ohne die Sandbox zu umgehen.

1. *Einstellungen › Plugins*: Marketplace (Git-Repository oder lokaler Ordner) hinzufügen.
2. Vor der Installation zeigt HearthIDEA, was ein Plugin mitbringt; ausführbare Teile (Hooks, MCP-/LSP-Server) brauchen Zustimmung.
3. Plugins werden pro Agent aktiviert und beim Start einer Sitzung **in** deren Sandbox eingebunden.
4. *Agent Hooks* (Kiro-Format, `.hearth/hooks/` und `.kiro/hooks/`): reagieren auf das, was ein Agent getan hat – Datei angelegt, gespeichert oder gelöscht, Ende eines Durchgangs – oder werden manuell gestartet; sie schicken dem Agent einen Prompt oder führen einen Befehl in der Sandbox aus. Ein Hook läuft erst, wenn genau sein Inhalt freigegeben wurde; von Hooks ausgelöste Durchgänge lösen keine weiteren Hooks aus.
