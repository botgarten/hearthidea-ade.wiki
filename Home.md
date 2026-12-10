# HearthIDEA ADE – Wiki

HearthIDEA ADE (*agentic development environment*) ist eine Entwicklungsumgebung für macOS, in der Coding-Agents (Claude Code, Codex, GitHub Copilot CLI, OpenCode, Gemini CLI) neben einer IDE im IntelliJ-Stil arbeiten – jeder Agent, jeder Build und jede Git-Netzwerkoperation in einer eigenen [nono](https://github.com/nolabs-ai/nono)-Sandbox.

Technik: Rust-Kern (Cargo-Workspace mit Fach-Crates), Tauri 2 als App-Hülle, React/TypeScript-Oberfläche.

## Seiten

| Seite | Inhalt |
|---|---|
| [[Architektur]] | Schichten, Crates, IPC und Events, Datenhaltung, externe Prozesse, Build & Release |
| [[Sicherheit]] | Bedrohungsmodell, Sandbox-Konzept, Schutzmaßnahmen je Bereich, bekannte Risiken und Empfehlungen |
| [[Use-Cases]] | Was man mit HearthIDEA macht – vom Agent-Workflow über Build, Debugging und Spring Boot bis Review |

## Kurzüberblick

- **Agents:** mehrere Sitzungen parallel, Status (arbeitet / wartet / fertig), Journal, Agent Hooks, Plugins mit Rechte-Freigabe.
- **IDE:** Editor (CodeMirror 6) mit Sprachservern, Projektbaum, Search Everywhere, Find, Git, Commit, Review (PRs/MRs), CI/CD.
- **Build & Run:** Maven, Gradle, npm, Go, Make, eigene Tasks; Services mit Health-Checks; Docker-/Lima-Container; Java-/Spring-Debugger.
- **Spring Boot:** Beans, Endpunkte, Health und Environment – aus der laufenden App (Actuator) oder aus dem Code (Spring Tools).
- **Spec-driven Development:** Requirements → Design → Tasks → Umsetzung durch den Agent.

> Stand: Version 2.4.2 (Dezember 2026). Die Seiten beschreiben den Code im Repository; bei Abweichungen gilt der Code.
