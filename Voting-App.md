# Voting-App (Spezifikation, Entwurf)

> **Status:** Entwurf v0.2. Die Werte sind mit Gruppe D der [offenen Werte](Offene-Werte.md) festgelegt. Was erst technisch abzuklären ist, ist mit **[abklären]** markiert.
> Grundlage: [Verfassung der DAO](https://github.com/Swiss-DePa/dao/blob/main/verfassung/Verfassung.md) (Art. 4–7, 10), [Partei](Partei.md), [KI-Sekretariat](KI-Sekretariat.md) und [Subnet Governance Network](https://github.com/Swiss-DePa/technical-system/blob/main/Subnet%20Governance%20Network.md) (Abschnitte 4.2, 4.3, 7.1.24).

Die Voting-App ist das Werkzeug, mit dem die Mitglieder von Swiss DePa abstimmen. Git kann Regeln, Proposals und Umsetzung abbilden, aber nicht abstimmen. Diese Lücke füllt die Voting-App: Sie stellt sicher, wer Mitglied ist, führt Abstimmungen nach Verfassung durch und legt das Ergebnis signiert im Repository ab.

## 1. Ziele

1. **Eine Person, eine Stimme:** Jede Person ist höchstens einmal Mitglied und stimmt pro Abstimmung höchstens einmal (Verfassung Art. 4).
2. **Liquid Democracy:** Mitglieder stimmen pro Themenbereich selbst ab oder delegieren (Verfassung Art. 2).
3. **Abstimmungslogik nach Verfassung Art. 6:** Typ 1 mit drei Optionen, Typ 2 mit Zusatzfrage und Stichfrage.
4. **Nachprüfbare Ergebnisse:** Jedes Ergebnis ist signiert, im Repository abgelegt und von allen nachrechenbar.
5. **Stimmgeheimnis:** Wie ein Mitglied abstimmt, sieht niemand, auch nicht der Betrieb. Nur Delegierte stimmen offen.
6. **Einfach:** Abstimmen soll so einfach sein wie eine E-Banking-Zahlung, auf dem Handy und ohne Wissen über Git.

**Nicht-Ziele:** keine Diskussionsplattform (das bleibt Discord und GitHub), kein Ersatz für staatliches E-Voting, keine Kryptowährung und kein Token.

## 2. Rollen

| Rolle | Kann | Kann nicht |
|---|---|---|
| Gast | Öffentliche Abstimmungen und Ergebnisse ansehen | Abstimmen, unterstützen |
| Mitglied | Proposals unterstützen, abstimmen, delegieren, Delegation annehmen | Fremde Stimmen sehen |
| Delegierte | Mit delegierten Stimmen abstimmen; ihre Stimme ist öffentlich | Delegationen erzwingen |
| KI-Sekretariat | Proposals anmelden, Fristen und Schwellen anzeigen | Abstimmen, delegieren, Ergebnisse ändern |
| Betrieb | App betreiben, Signaturschlüssel verwalten | Stimmen einsehen oder ändern |
| Prüfende | Ergebnisse und Logs nachrechnen | Etwas ändern |

Wer den Betrieb übernimmt, wird per Abstimmung bestimmt (Verfassung Art. 8 Abs. 3 sinngemäss).

## 3. Funktionen

### 3.1 Mitgliedschaft und Identität

- **Nachweis mit der staatlichen e-ID** über die Vertrauensinfrastruktur des Bundes (Wallet-App). Die App fragt nur die nötigen Angaben ab: Volljährigkeit, Wohnsitz (soweit die e-ID ihn belegt) und ein Merkmal für die Einmaligkeit. Der Name wird nicht gespeichert.
- **Einmaligkeit:** Aus einem eindeutigen e-ID-Attribut berechnet die App einen gesalzenen Hash (geheimer Schlüssel, «Pepper»), das **Mitglieds-Pseudonym**. Dieselbe Person ergibt immer dasselbe Pseudonym; aus dem Pseudonym lässt sich die Person nicht zurückrechnen. Welches Attribut sich eignet, wird **[abklären]**, sobald die e-ID verfügbar ist. Bedingung: dauerhaft, eindeutig und nicht öffentlich.
- **Stimmberechtigung:** Stimmberechtigt in der DAO sind volljährige Mitglieder mit Wohnsitz in der Schweiz, unabhängig von der Staatsangehörigkeit (Verfassung Art. 4 Abs. 5). Die e-ID belegt das Alter. Wie der Wohnsitz nachgewiesen wird (Angabe in der e-ID, Wohnsitzbestätigung oder Selbstdeklaration), wird **[abklären]** zusammen mit dem e-ID-Merkmal.
- **Ohne e-ID (Übergang):** Bis die e-ID verbreitet ist, Aufnahme auf Einladung: Zwei bestehende Mitglieder bestätigen eine neue Person (Bürgschaft). Solche Mitglieder werden markiert und müssen den e-ID-Nachweis innert 12 Monaten nach Start von Stufe 2 nachholen.
- **Austritt:** jederzeit; das Pseudonym bleibt gesperrt, damit niemand austritt und doppelt wieder eintritt.

### 3.2 Themenbereiche und Delegation

- Themenbereiche zum Start: **Finanzen, Umwelt und Energie, Bildung, Digitales, Gesellschaft, Organisation** (Organisation = interne Regeln von Swiss DePa). Weitere Bereiche beschliesst die DAO per Proposal. Jedes Proposal gehört zu genau einem Themenbereich; das KI-Sekretariat schlägt ihn vor, das einreichende Mitglied bestätigt.
- Ein Mitglied kann pro Themenbereich an ein anderes Mitglied delegieren, das die Delegation angenommen hat.
- **Weitergabe:** Delegierte können weiterdelegieren (transitiv). Die App verhindert Kreise; die Kette ist auf 5 Stufen begrenzt.
- **Vorrang der eigenen Stimme:** Wer selbst abstimmt, überschreibt die Delegation für diese Abstimmung.
- **Widerruf:** jederzeit, wirkt sofort auf laufende Abstimmungen, solange das Mitglied noch nicht selbst gestimmt hat.
- **Obergrenze:** Eine delegierte Person vertritt höchstens 5 % der Stimmberechtigten, mindestens aber 10 Stimmen; darüber hinaus fallen Stimmen an die delegierende Person zurück (Schutz vor «Superdelegierten», Erfahrung der Piratenpartei).
- **Öffentlichkeit:** Wie Delegierte abstimmen und wie viele Stimmen sie vertreten, ist öffentlich. Wer an wen delegiert, ist geheim.

### 3.3 Proposals und Unterstützung

- Ein Proposal ist ein Pull Request im Repository [Swiss-DePa/dao](https://github.com/Swiss-DePa/dao). Die App liest neue Pull Requests über eine GitHub-App (Webhook) ein; Mitglieder brauchen kein GitHub-Konto.
- **Unterstützung:** Mitglieder können ein Proposal unterstützen. Erreicht es innert 30 Tagen die Unterstützung von 1 % der Mitglieder, mindestens 3 (Verfassung Art. 5 Abs. 2), startet die Abstimmung. Für Proposals des KI-Sekretariats gilt dieselbe Schwelle.
- **Typ wählen:** Betreffen mehrere offene Proposals dasselbe Thema, kann das KI-Sekretariat sie zu einer Typ-2-Abstimmung bündeln. Das braucht die Zustimmung der Einreichenden.
- Die App zeigt den Text der Änderung (Diff), die Diskussion (Link) und eine kurze, neutrale Zusammenfassung des KI-Sekretariats.

### 3.4 Abstimmen

**Grundsatz:** Entschieden ist nur, was die absolute Mehrheit der gültigen Stimmen erhält. Sonst formuliert die DAO auf Grundlage der Begründungen eine neue Abstimmung (Verfassung Art. 6 Abs. 1).

**Typ 1, ein Proposal:** Optionen A) Ja, diese Lösung stimmt; B) Nein, Änderung nötig, aber nicht diese Lösung; C) Nein, keine Änderung nötig. Wer B wählt, muss eine Begründung eingeben. Die App speichert die Begründungen getrennt von den Stimmen und veröffentlicht sie nach dem Ende ohne Bezug zur Person; das KI-Sekretariat fasst sie zusammen.

**Typ 2, konkurrierende Proposals:** Erste Runde Ja/Nein zu jedem Proposal plus Zusatzfrage «Falls keines angenommen wird: Änderung nötig (mit Begründung) oder keine Änderung nötig?». Werden mehrere angenommen, zweite Runde mit Stichfrage zwischen den beiden mit den meisten Ja-Stimmen.

- **Dauer:** 14 Tage (Verfassung Art. 6 Abs. 5). Für Geschäfte mit fester Frist (z. B. Vernehmlassung, Parlamentsgeschäft) 5 Tage, vom KI-Sekretariat im Proposal begründet.
- **Stimme ändern:** Bis zum Ende darf ein Mitglied seine Stimme beliebig oft ändern; es zählt die letzte. Das schützt vor Druck («zeig mir, wie du gestimmt hast»), weil eine gezeigte Stimme später geändert werden kann.
- **Quittung:** Nach der Stimmabgabe erhält das Mitglied einen Quittungs-Code. Damit kann es nach dem Ende prüfen, dass seine Stimme mitgezählt wurde, ohne dass andere sehen, wie es gestimmt hat.

### 3.5 Auszählung

Die Auszählung folgt Verfassung Art. 6 in dieser Reihenfolge:

```mermaid
flowchart TD
    S["Abstimmung beendet"] --> D["Delegationen auflösen:<br/>eigene Stimme vor Delegation,<br/>Obergrenze anwenden"]
    D --> T{"Typ"}
    T -- "1" --> A{"A über 50 %?"}
    A -- "ja" --> ANG["angenommen"]
    A -- "nein" --> C{"C über 50 %?"}
    C -- "ja" --> SQ["status_quo<br/>(Thema gesperrt)"]
    C -- "nein" --> UEB["ueberarbeitung<br/>(neue Abstimmung<br/>aus den Begründungen)"]
    T -- "2" --> N{"Wie viele Proposals<br/>über 50 % Ja?"}
    N -- "keines" --> Z{"Zusatzfrage"}
    Z -- "keine Änderung nötig<br/>über 50 %" --> SQ
    Z -- "sonst" --> UEB
    N -- "eines" --> ANG
    N -- "mehrere" --> ST["Zweite Runde: Stichfrage<br/>zwischen den zwei stärksten"]
    ST --> ANG
```

Gleichstand in der Stichfrage: Es gilt das Proposal mit mehr Ja-Stimmen aus der ersten Runde (Verfassung Art. 6).

### 3.6 Ergebnis im Repository

Nach der Auszählung schreibt die App das Ergebnis als `abstimmungen/pr-<nummer>.json` in den Pull Request (Format nach [`abstimmungen/README.md`](https://github.com/Swiss-DePa/dao/blob/main/abstimmungen/README.md)) und ergänzt:

```json
{
  "pr": 12,
  "typ": 1,
  "ergebnis": "angenommen",
  "stimmen": { "ja": 120, "ueberarbeitung": 30, "status_quo": 40 },
  "beteiligung": { "stimmberechtigt": 400, "abgegeben": 190, "davon_delegiert": 55 },
  "abgeschlossen": "2027-03-01T18:00:00Z",
  "quittungen": "sha256:…",
  "signatur": { "schluessel": "ed25519:…", "wert": "…" }
}
```

Für Typ 2 enthält `stimmen` ein Objekt pro Proposal (`ja`, `nein`), die Zusatzfrage und gegebenenfalls die Stichfrage; `ergebnis` nennt bei Annahme die Nummer des angenommenen Pull Requests (`"angenommen_pr": 14`).

- **Signatur:** Die App signiert die Datei (ohne das Feld `signatur`) mit einem Ed25519-Schlüssel. Der öffentliche Schlüssel liegt im Repository (`abstimmungen/schluessel.pub`). Neue Schlüssel nur per angenommenem Proposal.
- **Prüfung:** «Abstimmung prüfen» verifiziert künftig die Signatur. Das ändert die Prüfregeln und braucht darum eine Änderung der Verfassung (Art. 7) und von `abstimmungen/README.md` im selben Proposal.
- **`quittungen`:** Hash über die Liste aller Quittungs-Codes, die die App nach dem Ende veröffentlicht. So kann jedes Mitglied prüfen, ob sein Code dabei ist.

## 4. Ablauf einer Abstimmung

```mermaid
sequenceDiagram
    actor M as Mitglied
    participant GH as GitHub (dao-Repo)
    participant KI as KI-Sekretariat
    participant VA as Voting-App
    participant CI as Abstimmung prüfen

    M->>GH: Proposal (Pull Request)
    GH->>VA: Webhook: neues Proposal
    KI->>VA: Themenbereich, Zusammenfassung
    M->>VA: unterstützen
    VA->>VA: Schwelle erreicht, Abstimmung startet
    M->>VA: abstimmen (Stimme änderbar bis Ende)
    VA-->>M: Quittungs-Code
    VA->>VA: Ende, Delegationen auflösen, auszählen
    VA->>GH: pr-N.json signiert in den Pull Request
    GH->>CI: Prüfung startet
    CI-->>GH: grün bei «angenommen»
    KI->>GH: Merge (Verfassung Art. 7)
```

## 5. Architektur

```mermaid
flowchart LR
    U["Mitglieder<br/>Browser, Handy"] --> W["Web-App<br/>(PWA, kein App-Store nötig)"]
    W --> API["Backend"]
    EID["e-ID Wallet"] -- "Nachweis" --> API
    API --> DB[("Datenbank<br/>Pseudonyme, Delegationen,<br/>verschlüsselte Stimmen")]
    API --> HSM["Signaturschlüssel<br/>(Hardware-geschützt)"]
    API <--> GHA["GitHub-App"] <--> GH["Swiss-DePa/dao"]
    KI["KI-Sekretariat"] --> GH
    P["Prüfende"] -- "Ergebnisse, Quittungen, Code" --> GH
```

- **Offener Quellcode** im Repository `Swiss-DePa/voting-app` (wird angelegt, sobald jemand mit Stufe 1 beginnt), damit alle prüfen können, was die App tut.
- **Hosting in der Schweiz**, Daten nach Schweizer Datenschutzgesetz (DSG).
- **Technik:** entscheiden die Entwickelnden. Vorher wird geprüft, ob eine bestehende Open-Source-Lösung passt. Richtschnur: eine verbreitete, gut prüfbare Web-Technik, keine Blockchain für den ersten Betrieb. Die Ziele aus dem Subnet Governance Network (dezentral, ZK) folgen in Stufe 3.

## 6. Stimmgeheimnis und Sicherheit

| Bedrohung | Schutz |
|---|---|
| Doppelte Mitgliedschaft | e-ID-Pseudonym, gesperrte Pseudonyme nach Austritt |
| Betrieb sieht Stimmen | Stimmen verschlüsselt gespeichert; Schlüssel zum Entschlüsseln erst nach dem Ende und geteilt auf 5 Personen, von denen 3 zum Entschlüsseln nötig sind; sie werden per Abstimmung gewählt und sind nicht alle im Vorstand; in Stufe 3 ZK-Beweise |
| Betrieb fälscht Ergebnis | Quittungen, veröffentlichte Auszählungsdaten, offener Code, Nachrechnen durch Prüfende |
| Stimmenkauf, Druck | Stimme bis zum Ende änderbar, Quittung zeigt nicht die Wahl |
| Übernahme durch eine Gruppe | Unterschriftenschwelle, Obergrenze für Delegierte, Grundwert «Rechtsstaat und Grundrechte» |
| Gestohlener Signaturschlüssel | Hardware-Schutz, Schlüsselwechsel per Proposal, Not-Aus |
| Ausfall | Abstimmung verlängert sich um die Ausfallzeit; Daten täglich gesichert |

**Not-Aus:** Den Not-Aus auslösen darf jedes Vorstandsmitglied allein oder 1 % der Mitglieder, mindestens 3 (Verfassung Art. 8 Abs. 4). Er hält laufende Abstimmungen an. Angehaltene Abstimmungen werden wiederholt, nicht fortgesetzt.

**Daten, die die App speichert:** Pseudonym, Mitglied seit, Art des Nachweises (e-ID/Bürgschaft), Delegationen, verschlüsselte Stimmen, Quittungs-Codes. **Nicht** gespeichert: Name, Adresse, e-ID-Daten im Klartext, IP-Adressen über 7 Tage hinaus.

## 7. Ausbaustufen

| Stufe | Inhalt | Ersetzt |
|---|---|---|
| 0 – heute | Kein Tool. Merge mit Label `aufbauphase`, Entscheide nach Kollegialitätsprinzip (Verfassung Art. 10) | – |
| 1 – Testbetrieb | Mitgliedschaft per Bürgschaft, Typ 1 und Typ 2, Delegation, unsignierte Ergebnisse, nur Testabstimmungen | Stufe 0 für Testläufe |
| 2 – Betrieb | e-ID, signierte Ergebnisse, Quittungen, geteilter Entschlüsselungsschlüssel. Erste echte Abstimmung nimmt die Verfassung an; damit endet die Aufbauphase | Label `aufbauphase` |
| 3 – Dezentral | ZK-Beweise nach dem Drei-Claim-Modell (Subnet Governance Network 4.3), Betrieb auf mehreren Knoten, eigener Git-Server | zentraler Betrieb |

```mermaid
timeline
    title Ausbaustufen der Voting-App (relativ zu T0)
    Stufe 1 : T0 bis T+3 : Spezifikation bereinigen : Repository voting-app : Testbetrieb mit Bürgschaft
    Stufe 2 : T+3 bis T+9 : e-ID-Anbindung : Signierte Ergebnisse : Erste echte Abstimmung über die Verfassung
    Stufe 3 : ab T+24 : ZK-Beweise : Mehrere Knoten : Eigener Git-Server
```

## 8. Offene Fragen

- Welches e-ID-Attribut taugt für die Einmaligkeit, ohne die Person identifizierbar zu machen?
- Wie weist ein Mitglied den Wohnsitz in der Schweiz nach, wenn die e-ID ihn nicht belegt?
- Wer hält den Signaturschlüssel? (Die Teile des Entschlüsselungsschlüssels halten 5 per Abstimmung gewählte Personen.)
- Wer baut die App (Freiwillige, Auftrag, bestehende Open-Source-Lösung anpassen)? Vor dem Bau prüfen, ob sich eine bestehende Lösung für Liquid Democracy eignet.
- Wer bezahlt Hosting und Sicherheitsprüfung?

Siehe auch: [Partei](Partei.md) · [KI-Sekretariat](KI-Sekretariat.md) · [Roadmap](Roadmap.md) · [Verfassung der DAO](https://github.com/Swiss-DePa/dao/blob/main/verfassung/Verfassung.md)
