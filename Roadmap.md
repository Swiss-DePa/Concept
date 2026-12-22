# Roadmap

Die Roadmap hat bewusst kein Startdatum. Alle Zeitangaben sind relativ zum Start (**T0**), z.B. «T+3 Monate» = drei Monate nach Start. Die Dauern sind Vorschläge und werden angepasst, sobald klar ist, wie viele Leute mitarbeiten.

Diese Roadmap beschreibt den Aufbau der DAO. Wie Swiss DePa als Partei politisch wirken kann, mit vier möglichen Wegen (Varianten A–D) und Diagrammen, steht in [Partei](Partei.md).

## Übersicht

| Phase | Zeitraum | Ziel | Meilenstein |
|---|---|---|---|
| 0 – Fundament | T0 bis T+1 Monat | Arbeitsfähige Community | Landing Area und Working Groups stehen |
| 1 – Regeln | T+1 bis T+3 Monate | Spielregeln der Partei festlegen | Entwurf Constitution und Voting-System |
| 2 – Auftritt | T+3 bis T+6 Monate | Sichtbar werden, Mitglieder gewinnen | Website online, erste Abstimmung via Proposal |
| 3 – DAO | T+6 bis T+12 Monate | Ende der Aufbauphase, Übergang zur DAO | Verein gegründet, Swiss DePa läuft als DAO |
| 4 – Politische Wirkung | T+12 bis T+24 Monate | In der Politik mitwirken | Erste Kandidatur bzw. erste Initiative/Referendum |
| 5 – Technisches System | ab T+24 Monate | Eigene dezentrale Infrastruktur | Proof of Concept Subnet Governance Network |

## Phase 0 – Fundament (T0 bis T+1 Monat)

- **Landing Area** auf Discord: Rules festlegen, automatisierte Moderation einrichten
- **Grundprinzip** festhalten: Discord als internes Kommunikations-Tool, DAO als zukünftiges Ideal
- **Working Groups** bilden (Prinzip, Identitätsfeststellung, Strukturierung, PR, Community Building)
- **Leads** pro Department bestimmen; Wahl nach Kollegialitätsprinzip, Amtsdauer begrenzt (Trial Phase)
- **Dokumentation** nur noch in den Repos; OneNote-Notizbuch archivieren

## Phase 1 – Regeln (T+1 bis T+3 Monate)

Arbeitet die [Kategorien](Kategorien.md) aus.

- **Voting System**
  - Kriterien festlegen
  - Delegiersystem (Liquid Democracy) definieren, siehe [Funktionsweise](README.md#funktionsweise-von-swiss-depa)
  - Abstimmungslogik ausformulieren. **Entschieden:** Multi-Option-Logik mit Stichfrage gemäss [Subnet Governance Network](https://github.com/Swiss-DePa/technical-system/blob/main/Subnet%20Governance%20Network.md), Abschnitt 4.2 (Typ 1: Ja / Nein, Änderung nötig (mit Begründung) / Nein, keine Änderung nötig, entschieden wird mit absoluter Mehrheit; Typ 2: konkurrierende Vorschläge mit Stichfrage)
- **Identitätsvalidierung**: Tag System, wer darf was voten, wo schreiben, was lesen
- **Anerkennungs-System**: Reputation, Trial Phase, Vertrauen als Grundsatz
- **Constitution** (Entwurf) und Regeln zur Spaltung bzw. Dachorganisation
- **Grundwerte** der Partei zur Abstimmung bringen und [Statuten-Entwurf](Statuten-Entwurf.md) bereinigen (siehe [Partei](Partei.md))
- **Erste Vernehmlassungsantwort** als gemeinsamer Testlauf: Swiss DePa wirkt, bevor sie kandidiert (Variante A in [Partei](Partei.md))
- **DAO-Infrastruktur** (entschieden, siehe [KI-Sekretariat](KI-Sekretariat.md)): GitHub-Repository [Swiss-DePa/dao](https://github.com/Swiss-DePa/dao) für Regeln und Proposals, eigene Voting-App für Abstimmungen und Identität
  - Verfassungsentwurf im dao-Repo fertigstellen (offene Werte festlegen, Vorschläge in [Offene Werte](Offene-Werte.md))
  - Voting-App spezifizieren: Liquid Democracy, Multi-Option mit Stichfrage, Identitätsprüfung, signierte Ergebnisse (Entwurf: [Voting-App](Voting-App.md))

## Phase 2 – Auftritt (T+3 bis T+6 Monate)

- **Website**: Domain, Inhalte, Verlinkungen (siehe [Puplic-Relation](https://github.com/Swiss-DePa/Puplic-Relation))
- **Social Media Management**: festlegen, wer was wie betreut
- **Kommunikation nach Aussen**, Grafik/Design
- **Community Building** und **Onboarding** neuer Mitglieder (Discord-Vorstellung, Aufnahme über die Voting-App)
- **KI-Sekretariat** im Pilotbetrieb: eigenes GitHub-Konto, prüft Anliegen und erstellt Proposals (Merges noch mit Label `aufbauphase`)
- **Voting-App** entwickeln; erste Proposals als Testlauf

## Phase 3 – DAO (T+6 bis T+12 Monate)

- **Übergang zur DAO**: Voting-App in Betrieb, erste Abstimmung nimmt die Verfassung an; damit endet die Aufbauphase (Verfassung Art. 10)
- **Rollen und Aufgaben** dezentralisieren; Leads der Aufbauphase durch gewählte Rollen ablösen
- **Verein gründen** als Rechtsträger nach dem [Statuten-Entwurf](Statuten-Entwurf.md) (Urabstimmung über die Voting-App, Vorstand nur ausführend); die DAO regelt die internen Entscheide
- **Finanzierung** klären: Community Token, NFT oder andere Modelle
- **Identität**: über die Voting-App; IOTA DID als mögliche Technik evaluieren (siehe [Identity-Verification](https://github.com/Swiss-DePa/Identity-Verification))

## Phase 4 – Politische Wirkung (T+12 bis T+24 Monate)

- **Repräsentanten**: Ratskandidaten per DAO bestimmen, Selbstverpflichtung unterschreiben lassen, zuerst eine Liste für ein Gemeindeparlament (siehe [Partei](Partei.md), Varianten A und B)
- **Initiativen / Referenden**: Initiierung, Gründung, Finanzierung
- **Dachorganisation**, falls sich Gruppen abspalten
- **GitHub ablösen** durch einen dezentralen bzw. selbst gehosteten Git-Server; KI-Sekretariat auf eigener Infrastruktur
- Kandidaturen, Listen und Initiativen laufen über den Verein (siehe Phase 3), da eine DAO allein in der Schweiz kein Rechtsträger ist.

## Phase 5 – Technisches System (ab T+24 Monate)

Langfristig, unabhängig von den Phasen 0 bis 4. Grundlage sind die «Next Steps» im [Subnet Governance Network](https://github.com/Swiss-DePa/technical-system/blob/main/Subnet%20Governance%20Network.md) (Abschnitt 9).

- Spezifikation ausarbeiten: Bridge-Sicherheit, Cluster-Governance, ZK-Identität, Voting-Protokoll
- Proof of Concept: ein einzelnes Subnet plus Base-Protocol-Registry
- Kontakt zur Schweizer E-Voting-Forschung (Post, ETH Zürich, Uni Bern)
