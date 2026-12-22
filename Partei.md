# Swiss DePa als Partei

Dieses Dokument beschreibt, wie Swiss DePa als politische Partei in der Schweiz funktionieren kann: welche Organe es gibt, wie ein Entscheid in die Politik gelangt, wo das Schweizer Recht Grenzen setzt und welche Wege zur ersten Wirkung möglich sind. Die Technik (Voting-App, Subnet Governance Network) ist hier nur Mittel zum Zweck.

> **Hinweis:** Die rechtlichen Angaben sind eine erste Einschätzung und vor der Vereinsgründung bzw. einer Kandidatur zu prüfen.

## Kern der Idee

Swiss DePa ist eine **Partei ohne festes Programm und ohne Vorstand mit Befehlsgewalt**. Die Mitglieder legen ihre Positionen per Liquid Democracy fest (Multi-Option mit Stichfrage, siehe [Verfassung](https://github.com/Swiss-DePa/dao/blob/main/verfassung/Verfassung.md) Art. 6) und erarbeiten fertige Lösungsvorschläge. Die Partei bringt diese Vorschläge in die Politik: über Vernehmlassungen, Petitionen, Initiativen und eigene Gewählte.

### Leitbild

> Swiss DePa gibt allen, die mitdenken wollen, eine Stimme in der Politik – nicht nur alle vier Jahre an der Urne, sondern bei jedem Geschäft, das sie betrifft. Wer sich auskennt, stimmt selbst ab; wer jemandem mehr vertraut, delegiert seine Stimme für dieses Thema. Was die Mitglieder gemeinsam beschliessen, bringt Swiss DePa als ausgearbeiteten Vorschlag in die Politik ein.

### Wofür Swiss DePa steht

Die Schweiz kennt mit Initiative und Referendum bereits viel direkte Demokratie. Zwischen den Abstimmungssonntagen entscheiden aber Parlamente, Verwaltungen und Parteigremien, und dort reden die meisten Menschen nicht mit. Wer sich einbringen will, muss einer Partei beitreten, an Versammlungen gehen und sich durch Gremien hocharbeiten. Swiss DePa senkt diese Hürde:

- **Mitreden ohne Ochsentour.** Jedes Mitglied kann jederzeit ein Anliegen einbringen und über jeden Vorschlag abstimmen, ohne Sitzungen und ohne Hierarchie.
- **Fachwissen statt Parteibuch.** Über die Delegation pro Themenbereich bekommt Gewicht, wer sich in einem Thema auskennt und das Vertrauen der anderen geniesst, nicht wer am längsten dabei ist.
- **Vorschläge statt Parolen.** Swiss DePa lehnt nicht einfach ab, sondern legt Alternativen vor. Die Abstimmungslogik sorgt dafür, dass auch ein Nein einen nächsten Schritt hat (neue Fassung auf Grundlage der Begründungen oder bewusste Sperrfrist).
- **Alles öffentlich.** Jede Regel, jede Abstimmung und jeder Franken sind nachvollziehbar. Wer wissen will, warum Swiss DePa eine Position vertritt, findet den ganzen Weg dorthin im Repository.

### Was Swiss DePa nicht ist

- **Keine Ein-Themen-Partei.** Swiss DePa nimmt zu allem Stellung, worüber die Mitglieder abstimmen wollen. Ob sie dabei eher links oder rechts landet, entscheiden die Mitglieder, nicht ein Programm.
- **Keine Technik-Partei.** Blockchain, DAO und KI-Sekretariat sind Werkzeuge. Wer mitmacht, muss davon nichts verstehen; abstimmen soll so einfach sein wie eine E-Banking-Zahlung.
- **Kein Ersatz für die Volksrechte.** Swiss DePa ergänzt Initiative und Referendum und nutzt sie, statt sie zu umgehen.
- **Keine Protestbewegung.** Ziel ist Mitarbeit in den Institutionen, nicht Fundamentalopposition.

### Grundwerte

Damit die Partei wählbar und berechenbar ist, braucht sie einige **Grundwerte**, die nicht bei jeder Abstimmung neu verhandelt werden. Sie stehen in der Verfassung (Art. 2a), gehen allen anderen Regeln vor und lassen sich nur mit drei Vierteln der Stimmen bei mindestens 30 % Beteiligung ändern (Art. 9):

1. **Transparenz:** Entscheide, Abstimmungsergebnisse und Finanzen sind öffentlich. Spenden werden ab dem ersten Franken offengelegt.
2. **Mitbestimmung:** Jedes Mitglied hat eine Stimme und kann sie pro Themenbereich selbst abgeben oder delegieren. Delegationen sind jederzeit widerrufbar.
3. **Datenschutz und digitale Souveränität:** Keine zentrale Stelle kontrolliert Identität oder Stimmen. Wie jemand abstimmt, bleibt geheim; nur Delegierte stimmen offen.
4. **Lösungen statt Protest:** Swiss DePa bringt Vorschläge, nicht nur Ablehnung.
5. **Rechtsstaat und Grundrechte:** Kein Beschluss der DAO darf die Grundrechte der Bundesverfassung verletzen. Ein Proposal, das dies tut, kommt nicht zur Abstimmung.

Der fünfte Grundwert schützt vor einer Übernahme der Partei durch eine organisierte Gruppe, die über die DAO extreme Positionen durchsetzen will.

## Organe

Die DAO entscheidet, der Verein führt aus. Der Vorstand ist nötig, weil das Vereinsrecht ihn verlangt (ZGB Art. 69), hat aber laut Statuten keinen eigenen Entscheidungsspielraum.

```mermaid
flowchart TB
    M["Mitglieder<br/>(identifiziert über die Voting-App)"]
    D["Delegierte<br/>pro Themenbereich"]
    DAO["DAO<br/>Repository Swiss-DePa/dao<br/>Verfassung, Proposals, Ergebnisse"]
    S["KI-Sekretariat<br/>ohne Stimme"]
    V["Verein Swiss DePa<br/>rechtliche Hülle"]
    VS["Vorstand<br/>führt nur aus"]
    G["Gewählte<br/>Gemeinde, Kanton, Bund"]
    P["Politik<br/>Parlamente, Vernehmlassungen,<br/>Initiativen, Referenden"]

    M -- "stimmen selbst ab" --> DAO
    M -- "delegieren pro Thema" --> D
    D -- "stimmen mit delegierten Stimmen" --> DAO
    S -. "prüft Anliegen, erstellt Proposals" .-> DAO
    DAO -- "Beschlüsse sind verbindlich für" --> VS
    VS --- V
    V -- "Listen, Unterschriften, Konto,<br/>Vernehmlassungsantworten" --> P
    DAO -. "Empfehlung, rechtlich nicht bindend" .-> G
    G --> P
    V -- "stellt Kandidierende auf" --> G
```

| Organ | Aufgabe | Grenze |
|---|---|---|
| Mitglieder | Abstimmen oder delegieren, Anliegen und Proposals einreichen | Eine Person, eine Stimme (Voting-App) |
| Delegierte | Stimmen pro Themenbereich bündeln | Delegation jederzeit widerrufbar |
| DAO | Alle internen Entscheide | Nur was angenommen ist, wird umgesetzt (Verfassung Art. 7) |
| KI-Sekretariat | Regeln anwenden, Proposals vorbereiten | Keine Stimme, keine eigene Auslegung |
| Vorstand | Konto, Unterschriften, Anmeldungen, Vertretung gegen aussen | Setzt nur DAO-Beschlüsse um; haftet nach Vereinsrecht |
| Gewählte | Politik in Parlamenten | Rechtlich frei (Instruktionsverbot, BV Art. 161) |

### Eckpunkte für die Statuten

1. Oberstes Organ ist die **Urabstimmung über die Voting-App**; die Vereinsversammlung findet nur statt, wo das Gesetz sie zwingend verlangt.
2. Der Vorstand ist an die Beschlüsse der DAO gebunden und hat keine eigenen Sachkompetenzen.
3. Mitglied des Vereins ist, wer Mitglied der DAO ist (Verfassung Art. 4); ein Register führt nur die Voting-App.
4. Vorstandsmitglieder werden per DAO-Abstimmung gewählt, mit kurzer Amtsdauer (Trial Phase) und jederzeit abwählbar.
5. Finanzen und Spenden sind öffentlich, auch unter den gesetzlichen Schwellen.

Ausformuliert im [Statuten-Entwurf](Statuten-Entwurf.md).

## Vom Anliegen zur politischen Wirkung

```mermaid
flowchart TD
    A["Anliegen eines Mitglieds<br/>(Issue)"] --> B{"Bereits geregelt?"}
    B -- "ja" --> B1["Sekretariat antwortet<br/>mit Verweis auf die Regel"]
    B -- "nein" --> C["Proposal<br/>(Pull Request)"]
    C --> D{"Unterschriftenschwelle<br/>erreicht?"}
    D -- "nein" --> D1["Proposal verfällt"]
    D -- "ja" --> E["Abstimmung in der Voting-App"]
    E --> F{"Ergebnis"}
    F -- "Ja (absolute Mehrheit)" --> G["Angenommen"]
    F -- "keine absolute Mehrheit" --> H["Neue Fassung aus<br/>den Begründungen"] --> C
    F -- "Keine Änderung nötig<br/>(absolute Mehrheit)" --> I["Thema gesperrt"]
    G --> J{"Art des Beschlusses"}
    J -- "intern" --> K["Merge: Regel gilt"]
    J -- "Position" --> L["Vernehmlassungsantwort,<br/>Medienmitteilung, Petition"]
    J -- "Vorstoss" --> M["Gewählte reichen<br/>Motion, Postulat, Anfrage ein"]
    J -- "Volksrecht" --> N["Initiative oder Referendum<br/>über den Verein"]
```

## Gewählte und Abweichungen

Gewählte stimmen ohne Weisungen (BV Art. 161; in den Kantonen meist gleich). Die DAO kann sie also nicht zwingen, sondern nur verpflichten, offen zu sein. Vorschlag: Wer kandidiert, unterschreibt eine **Selbstverpflichtung**, nach den DAO-Ergebnissen zu stimmen und Abweichungen öffentlich zu begründen.

```mermaid
flowchart LR
    A["Geschäft im Parlament"] --> B{"Gibt es ein<br/>DAO-Ergebnis?"}
    B -- "nein" --> C["Gewählte entscheiden selbst<br/>und legen offen, wie"]
    B -- "ja" --> D{"Stimmen Gewählte<br/>gleich?"}
    D -- "ja" --> E["Wird im Repository vermerkt"]
    D -- "nein" --> F["Begründung innert Frist<br/>im Repository"]
    F --> G{"DAO-Abstimmung:<br/>Begründung akzeptiert?"}
    G -- "ja" --> E
    G -- "nein" --> H["Vermerk; bei Wiederholung<br/>kein Listenplatz bei der nächsten Wahl"]
```

## Kandidieren für Swiss DePa

### Wer kandidieren kann

Kandidieren kann jedes Mitglied, das am Wahlort wählbar ist. Die Liste stellt die DAO auf: Wer kandidieren will, meldet sich mit einem kurzen Profil als Proposal. Über Listenplätze wird als Typ-2-Abstimmung entschieden (konkurrierende Vorschläge). Kandidierende sollen sich in mindestens einem Themenbereich als Delegierte bewährt haben, damit man ihr Abstimmungsverhalten schon kennt.

### Selbstverpflichtung

Weil die DAO Gewählte rechtlich nicht binden kann, unterschreiben alle Kandidierenden vor der Wahl diese Erklärung. Sie wird im Repository veröffentlicht.

> **Selbstverpflichtung für Kandidierende von Swiss DePa**
>
> Ich kandidiere für Swiss DePa für das Amt ____________. Werde ich gewählt, verpflichte ich mich:
>
> 1. bei Geschäften, zu denen ein Ergebnis der DAO vorliegt, nach diesem Ergebnis zu stimmen;
> 2. bei Geschäften ohne DAO-Ergebnis nach den Grundwerten von Swiss DePa zu entscheiden und meine Stimme im Repository offenzulegen;
> 3. jede Abweichung von einem DAO-Ergebnis innert sieben Tagen öffentlich zu begründen und mich einer Abstimmung über diese Begründung zu stellen;
> 4. wichtige Geschäfte so früh in die DAO einzubringen, dass rechtzeitig abgestimmt werden kann;
> 5. Spenden und Mandate, die mein Amt betreffen, offenzulegen.
>
> Mir ist bewusst, dass ich rechtlich frei bleibe (Instruktionsverbot) und dass Swiss DePa mich bei wiederholten, nicht akzeptierten Abweichungen nicht mehr aufstellt.

## Finanzen

Swiss DePa braucht wenig Geld für den Betrieb (Voting-App, Server, Domain) und mehr für Wahlkämpfe und Unterschriftensammlungen. Vorgesehen sind:

- **Mitgliederbeiträge:** freiwillig oder sehr tief, damit niemand aus finanziellen Gründen ausgeschlossen ist. Die Höhe legt die DAO fest.
- **Spenden:** ab dem ersten Franken mit Name veröffentlicht; anonyme Spenden werden abgelehnt.
- **Mandatsabgaben:** Gewählte geben einen Teil ihrer Entschädigung ab; die Höhe legt die DAO fest.
- **Budget per Abstimmung:** Jede Ausgabe über einer festen Schwelle braucht ein angenommenes Proposal. Die Buchhaltung ist öffentlich.

Ein Community Token oder NFT ([DAOmanagement](https://github.com/petter1/DAOmanagement)) ist bewusst nicht vorgesehen: Er würde den Eindruck erwecken, Stimmen liessen sich kaufen, und wirft rechtliche Fragen auf.

## Auftritt

Swiss DePa tritt mit dem auf, was sie unterscheidet: dem offenen Weg zu jedem Entscheid.

- **Jede Position mit Ergebnis.** Jede Medienmitteilung und jede Vernehmlassungsantwort nennt das Abstimmungsergebnis (Beteiligung, Stimmen pro Option) und verlinkt den Pull Request.
- **Kanäle:** Website mit den aktuellen Abstimmungen, Discord als Einstieg, Social Media für Ergebnisse (siehe [Puplic-Relation](https://github.com/Swiss-DePa/Puplic-Relation)).
- **Sprache:** Deutsch zuerst; Französisch und Italienisch, sobald Mitglieder aus diesen Landesteilen mitarbeiten. Das KI-Sekretariat kann Proposals übersetzen.
- **Gesichter:** Wer Swiss DePa gegen aussen vertritt, wird per DAO bestimmt, wie die Kandidierenden.

## Mitgliedschaft und Identität

Für «eine Person, eine Stimme» bietet sich die **staatliche e-ID** an (vom Volk im September 2025 angenommen, Einführung geplant 2026). Die [Voting-App](Voting-App.md) prüft damit nur die nötigen Eigenschaften (einmalig, in der Schweiz stimmberechtigt oder nicht), ohne den Namen in der DAO zu zeigen. IOTA DID bleibt eine Option für später (siehe [Identity-Verification](https://github.com/Swiss-DePa/Identity-Verification)).

```mermaid
flowchart LR
    A["Interessierte"] --> B["Discord<br/>Landing Area"]
    B --> C["Voting-App:<br/>Nachweis mit e-ID"]
    C --> D{"In der Schweiz<br/>stimmberechtigt?"}
    D -- "ja" --> E["Mitglied<br/>volles Stimmrecht"]
    D -- "nein" --> F["Mitglied<br/>Stimmrecht nach Verfassung Art. 4 (offen)"]
    E --> G["Abstimmen, delegieren,<br/>kandidieren"]
    F --> H["Abstimmen und delegieren<br/>(je nach Regel)"]
```

## Mögliche Roadmaps

Alle Zeitangaben sind relativ zum Start (T0), wie in der [Roadmap](Roadmap.md). Die echten Wahltermine (Gemeinde, Kanton, Bund) bestimmen, wann eine Kandidatur möglich ist; die Varianten müssen beim Start daran ausgerichtet werden.

### Übersicht der Varianten

```mermaid
flowchart LR
    S(["T0: Start"]) --> A["A: Wirkung zuerst"]
    S --> B["B: Gemeinde-Labor"]
    S --> C["C: Initiativ-Bewegung"]
    S --> D["D: Plattform für Gewählte<br/>anderer Parteien"]
    A --> Z(["Ziel: Swiss DePa wirkt<br/>als DAO in der Politik"])
    B --> Z
    C --> Z
    D --> Z
```

| | A: Wirkung zuerst | B: Gemeinde-Labor | C: Initiativ-Bewegung | D: Plattform |
|---|---|---|---|---|
| Idee | Ohne Sitze wirken, dann schrittweise kandidieren | Eine Gemeinde als Testfeld, dort kandidieren | Über Volksrechte wirken, keine Kandidaturen | Bestehende Gewählte binden sich an DAO-Ergebnisse |
| Erste Wirkung | T+3 Monate (Vernehmlassung) | Gemeindewahl (je nach Termin) | Erste Unterschriftensammlung | Erste Selbstverpflichtung |
| Verein nötig ab | T+6 Monate | sofort | sofort (Finanzen, Kampagne) | später |
| Mitglieder nötig | wenige, wachsend | 20–50 in einer Gemeinde | tausende für Unterschriften | wenige, aber gute Kontakte |
| Risiko | wirkt lange unsichtbar | lokal begrenzt | hoher Aufwand, Scheitern sichtbar | Gewählte springen ab |
| Passt zu | wenig Leute, viel Zeit | lokal verankerte Gruppe | starkes Einzelthema | gute Kontakte in die Politik |

### Variante A: Wirkung zuerst (empfohlen)

Swiss DePa zeigt ihren Nutzen, bevor sie kandidiert: mit gemeinsam erarbeiteten Antworten auf Vernehmlassungen und Vorschlägen an bestehende Parlamentsmitglieder. Dafür braucht es weder Verein noch Wahlerfolg.

```mermaid
timeline
    title Variante A: Wirkung zuerst
    section Ohne Verein
        T0 bis T+3 : Abstimmungen im dao-Repo (Label aufbauphase) : Grundwerte festlegen : Erste Vernehmlassung beantworten
        T+3 bis T+6 : Voting-App Testbetrieb mit e-ID : Vernehmlassungen beantworten : Petitionen
    section Mit Verein
        T+6 bis T+12 : Verein gründen (Statuten nach diesem Dokument) : Verfassung per Voting-App annehmen : Ende der Aufbauphase
        T+12 bis T+24 : Liste für ein Gemeindeparlament : Selbstverpflichtung der Kandidierenden
        T+24 bis T+48 : Kantonsratsliste : Vorstösse über eigene Gewählte
        ab T+48 : Nationalratsliste : Eintrag ins Parteiregister anstreben
```

### Variante B: Gemeinde-Labor

Eine Gruppe in einer Gemeinde mit Parlament gründet sofort den Verein und richtet alles auf die nächste Gemeindewahl aus. Dort wird das Modell im Kleinen erprobt; andere Gemeinden können es später übernehmen (Fork).

```mermaid
timeline
    title Variante B: Gemeinde-Labor
    section Vorbereitung
        T0 bis T+2 : Verein gründen : Gemeinde wählen (mit Parlament, nächste Wahl in Reichweite)
        T+2 bis T+6 : Lokale Themen sammeln : Erste Abstimmungen zu Gemeindegeschäften
    section Wahl
        bis Wahltermin : Kandidierende per DAO bestimmen : Liste einreichen : Wahlkampf mit Abstimmungsergebnissen
    section Nach der Wahl
        mit Sitz : Jedes Parlamentsgeschäft als DAO-Abstimmung : Abweichungen öffentlich begründen
        ohne Sitz : Positionen zu Gemeindegeschäften veröffentlichen : Nächste Wahl vorbereiten
        danach : Weitere Gemeinden gründen Ableger : Dachorganisation (Verfassung Art. 11)
```

### Variante C: Initiativ-Bewegung

Swiss DePa kandidiert vorerst nicht, sondern wirkt über Initiativen und Referenden. Die DAO wählt Thema und Text, der Verein trägt Kampagne und Finanzen. Eine eidgenössische Initiative braucht 100'000 Unterschriften in 18 Monaten, ein Referendum 50'000 in 100 Tagen; kantonale Hürden sind tiefer und eignen sich als Einstieg.

```mermaid
timeline
    title Variante C: Initiativ-Bewegung
    section Aufbau
        T0 bis T+3 : Verein gründen : Themenwahl per DAO (Typ 2, konkurrierende Themen)
        T+3 bis T+6 : Initiativtext per DAO ausarbeiten : Bündnispartner suchen
    section Kantonal
        T+6 bis T+12 : Kantonale Initiative lancieren : Unterschriften sammeln
    section Eidgenössisch
        T+12 bis T+30 : Eidgenössische Initiative oder Referendum : Kampagne
        danach : Entscheid per DAO, ob Swiss DePa kandidiert (weiter mit A oder B)
```

### Variante D: Plattform für Gewählte anderer Parteien

Swiss DePa stellt keine eigenen Listen, sondern bietet die Abstimmungsplattform an. Gewählte aus beliebigen Parteien verpflichten sich, in bestimmten Themen nach den DAO-Ergebnissen zu stimmen. Swiss DePa empfiehlt diese Personen zur Wahl.

```mermaid
timeline
    title Variante D: Plattform
    section Aufbau
        T0 bis T+6 : Voting-App mit e-ID : Selbstverpflichtung formulieren : Themenbereiche festlegen
    section Partner
        T+6 bis T+12 : Gewählte ansprechen (Gemeinde, Kanton) : Erste Selbstverpflichtung
        T+12 bis T+24 : Regelmässige Abstimmungen zu Parlamentsgeschäften : Wahlempfehlungen
    section Ausbau
        danach : Verein für Finanzen und Empfehlungen : Entscheid per DAO über eigene Listen
```

### Welche Variante passt?

```mermaid
flowchart TD
    A{"Wie viele aktive<br/>Leute gibt es?"} -- "unter 10" --> B{"Gute Kontakte<br/>in die Politik?"}
    A -- "10 bis 50" --> C{"Lokal an einem Ort<br/>verankert?"}
    A -- "über 50" --> E{"Gibt es ein Thema,<br/>das viele bewegt?"}
    B -- "ja" --> VD["Variante D: Plattform"]
    B -- "nein" --> VA["Variante A: Wirkung zuerst"]
    C -- "ja" --> VB["Variante B: Gemeinde-Labor"]
    C -- "nein" --> VA
    E -- "ja" --> VC["Variante C: Initiativ-Bewegung"]
    E -- "nein" --> VA
```

Die Varianten schliessen sich nicht aus: A lässt sich jederzeit mit B (sobald eine Ortsgruppe entsteht) oder C (sobald ein Thema trägt) ergänzen.

## Hürden im Schweizer Recht

| Thema | Regel | Folge für Swiss DePa |
|---|---|---|
| Rechtsform | Parteien sind in der Regel Vereine (ZGB Art. 60 ff.); ein Vorstand ist Pflicht | Vorstand nur ausführend, an DAO gebunden |
| Gewählte | Instruktionsverbot (BV Art. 161) | Selbstverpflichtung statt Weisung |
| Nationalratslisten | Ohne Eintrag im Parteiregister braucht jede Liste je nach Kanton 100–400 Unterschriften | Bis zum Registereintrag Unterschriften einplanen |
| Parteiregister | Verein und mindestens ein Nationalratssitz oder je ein Sitz in drei Kantonsparlamenten | Erst nach ersten Wahlerfolgen erreichbar |
| Volksinitiative | 100'000 Unterschriften in 18 Monaten; Initiativkomitee aus Stimmberechtigten | Nur mit vielen Mitgliedern oder Bündnispartnern |
| Referendum | 50'000 Unterschriften in 100 Tagen | Kurze Frist, Abstimmung in der DAO muss schnell gehen |
| Transparenz | Offenlegung von Spenden über den gesetzlichen Schwellen (Bund und einige Kantone) | Ohnehin alles offenlegen (Grundwert) |

## Vorbilder

| Projekt | Land | Was daraus zu lernen ist |
|---|---|---|
| Demoex | Schweden (Vallentuna) | Online-Partei mit Gemeinderatssitz ab 2002: Das Gemeinde-Labor (Variante B) funktioniert im Kleinen |
| Piratenpartei mit LiquidFeedback | Deutschland, Schweiz | Wenig Beteiligung, Stimmen sammeln sich bei wenigen Delegierten, Streit um Anonymität |
| Flux | Australien | Gewählte sollen nach Online-Abstimmungen stimmen; schwer, Wählende zu überzeugen |
| Partido de la Red | Argentinien | Kandidatur mit dem Versprechen, nach Online-Abstimmungen zu stimmen |
| DecentralizedAutonomousParty | – | Ähnliches Projekt, bot 2024 einen Austausch an (Issue [Concept#1](https://github.com/Swiss-DePa/Concept/issues/1)); vermutlich nicht mehr aktiv. Swiss DePa baut eigenständig weiter (Entscheid Dezember 2026) |

## Offene Fragen

- Bestätigen die Mitglieder die fünf Grundwerte, und wie hoch ist das erhöhte Mehr für ihre Änderung (Verfassung Art. 9)?
- Wie hoch sind Mitgliederbeitrag, Mandatsabgabe und die Ausgabenschwelle für ein Budget-Proposal?
- Haben Mitglieder ohne Schweizer Stimmrecht ein Stimmrecht in der DAO (Verfassung Art. 4)?
- Wie lange darf eine DAO-Abstimmung zu einem Parlamentsgeschäft dauern, damit das Ergebnis rechtzeitig vorliegt?
- Wer haftet im Vorstand, und wie wird das Risiko abgefedert (Versicherung, Rotation)?
- Welche Variante wählt Swiss DePa zum Start?

Siehe auch: [Concept](README.md) · [Voting-App](Voting-App.md) · [Roadmap](Roadmap.md) · [KI-Sekretariat](KI-Sekretariat.md) · [Kategorien](Kategorien.md)
