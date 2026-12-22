# Offene Werte mit Vorschlägen

Diese Liste sammelt alle Stellen, die in [Verfassung](https://github.com/Swiss-DePa/dao/blob/main/verfassung/Verfassung.md), [Statuten-Entwurf](Statuten-Entwurf.md), [Voting-App](Voting-App.md), [Partei](Partei.md) und [Subnet Governance Network](https://github.com/Swiss-DePa/technical-system/blob/main/Subnet%20Governance%20Network.md) noch mit **[offen]** oder als Annahme markiert sind, und schlägt für jede einen Wert vor.

**So wird entschieden:** In der Aufbauphase (Verfassung Art. 10) entscheiden die Leads nach dem Kollegialitätsprinzip. Pro Gruppe (A bis E) ein Pull Request mit Label `aufbauphase`, der die gewählten Werte in das jeweilige Dokument einsetzt. Mit der ersten Abstimmung über die Voting-App werden alle Werte zusammen mit der Verfassung bestätigt.

**Stand:** Gruppen A und B sind entschieden und in der Verfassung eingesetzt ([dao#3](https://github.com/Swiss-DePa/dao/pull/3)); Art. 11 Abs. 2 (B6) bleibt bewusst offen. E1 (Grundwerte): [dao#4](https://github.com/Swiss-DePa/dao/pull/4). Gruppe C ist in den [Statuten-Entwurf](Statuten-Entwurf.md) und in [Partei](Partei.md) eingesetzt; Sitz (C1) und Datum/Ort (C11) werden an der Gründung eingetragen, C10 (Versicherung) wird geprüft, sobald der Verein Geld verwaltet. Gruppe D ist in die [Voting-App](Voting-App.md) eingesetzt; D1 (e-ID-Merkmal, dazu der Nachweis des Wohnsitzes) wird technisch abgeklärt, sobald die e-ID verfügbar ist. Gruppe E: Variante A als Start (E2, Partei), Themenbereiche in der Voting-App (E3), Subnet Governance Network v0.8 ([technical-system#3](https://github.com/Swiss-DePa/technical-system/pull/3), E4 und E5). Damit sind alle Gruppen entschieden; offen bleiben nur Verfassung Art. 11 Abs. 2 (B6), Sitz, Datum und Ort der Gründung (C1, C11), die Versicherung (C10) und die technischen Abklärungen zur e-ID (D1). Die Tabellen zeigen die Vorschläge, wie sie übernommen wurden.

**Leitlinien für die Vorschläge:**
- **Klein anfangen:** Schwellen wachsen mit der Mitgliederzahl (Prozent mit Mindestwert), damit sie bei 20 wie bei 2000 Mitgliedern funktionieren.
- **Schweizer Vorbilder:** Fristen und Mehrheiten orientieren sich an Volksrechten und Vereinspraxis.
- **Schutz vor Übernahme:** Wo eine kleine, organisierte Gruppe viel bewirken könnte, gilt ein höheres Mehr oder eine Mindestbeteiligung.

## A. Abstimmen (Verfassung) – entschieden

| # | Was | Wo | Vorschlag | Begründung |
|---|---|---|---|---|
| A1 | Unterstützungsschwelle | Verfassung Art. 5 Abs. 2; Voting-App 3.3 | **1 % der Mitglieder, mindestens 3** | Filtert Einzelanliegen, ohne kleine Gruppen zu blockieren |
| A2 | Frist für die Unterstützung | Art. 5 Abs. 2 | **30 Tage** | Lange genug für Gelegenheitsmitglieder; danach verfällt das Proposal |
| A3 | Abstimmungsdauer | Art. 6 Abs. 5; Voting-App 3.4 | **14 Tage** | Zwei Wochenenden; üblich bei Urabstimmungen |
| A4 | Verkürzte Dauer bei fester Frist (Vernehmlassung, Parlamentsgeschäft) | Voting-App 3.4 | **5 Tage**, nur wenn eine externe Frist es verlangt und das KI-Sekretariat dies im Proposal begründet | Sonst verpasst Swiss DePa Fristen |
| A5 | Dauer der zweiten Runde (Stichfrage, Typ 2) | Art. 6 Abs. 3 | **7 Tage** | Nur noch zwei Optionen, weniger Aufwand |
| A6 | Neue Abstimmung, wenn keine Option die absolute Mehrheit erreicht | Art. 6 Abs. 2 | **innert 3 Monaten** | Hält das Thema lebendig, gibt Zeit für eine echte Überarbeitung |
| A7 | Sperrfrist, wenn «keine Änderung nötig» die absolute Mehrheit erreicht | Art. 6 Abs. 2 | **6 Monate** | Beispielwert aus dem Subnet Governance Network 4.2 |
| A8 | Vorzeitige Entsperrung | Art. 6 Abs. 2 | **doppelte Unterstützungsschwelle** (2 %, mindestens 6) | Wie eine «Initiative» gegen die Sperre |
| A9 | Zahl neuer Fassungen ohne absolute Mehrheit | Art. 6 Abs. 2 | **unbegrenzt** (geändert mit dao#4, vorher 2) | Abgestimmt wird so lange, bis «Ja» oder «keine Änderung nötig» die absolute Mehrheit erreicht |
| A10 | Absolute Mehrheit als Grundsatz; Begründung bei B Pflicht; ohne absolute Mehrheit neue Abstimmung auf Grundlage der Begründungen (ersetzt die Regel «Gleichstand zählt als C») | Art. 6 Abs. 1–2 | **geändert mit dao#4** | Weder ein klares Ja noch ein klares Nein: Die Gründe zeigen, wie die nächste Fassung aussehen muss |
| A11 | Typ 2 in zwei Runden statt einem Stimmzettel | Art. 6 Abs. 3 (Annahme) | **bestätigen** | Die DAO ist nicht an das Bundesrecht für amtliche Abstimmungen gebunden; zwei Runden sind klarer |

## B. Verfassung: Rechte, Schutz, Änderung – entschieden

| # | Was | Wo | Vorschlag | Begründung |
|---|---|---|---|---|
| B1 | Wer liest, schreibt, abstimmt | Art. 4 Abs. 4 | **Lesen:** alle (öffentlich). **Anliegen und Proposals:** alle Mitglieder. **Abstimmen, unterstützen, delegieren:** alle Mitglieder | Einfach und offen; Schreibrechte auf GitHub hat nur das KI-Sekretariat, Mitglieder arbeiten über Issues, Pull Requests von Forks und die Voting-App |
| B2 | Stimmrecht ohne Schweizer Staatsangehörigkeit | Art. 4; Statuten Art. 4 Abs. 4; Voting-App 3.1 | **Volles Stimmrecht in der DAO** für alle volljährigen Mitglieder mit Wohnsitz in der Schweiz; kandidieren nur, wer am Wahlort wählbar ist | Interne Parteientscheide sind keine amtlichen Abstimmungen; viele Parteien kennen Mitglieder ohne Stimmrecht. Variante: nur beratend |
| B3 | Erhöhtes Mehr für Verfassungsänderungen | Art. 9 | **Zwei Drittel der abgegebenen Stimmen** und **Beteiligung mindestens 20 %** | Schützt vor Änderungen durch eine kleine Minderheit bei tiefer Beteiligung |
| B4 | Erhöhtes Mehr für Grundwerte und Auflösung | Art. 9; Statuten Art. 7 Abs. 3 | **Drei Viertel der abgegebenen Stimmen** und **Beteiligung mindestens 30 %** | Grundwerte sollen stabil sein (Partei, «Grundwerte») |
| B5 | Not-Aus des KI-Sekretariats | Art. 8 Abs. 4; Voting-App 6 | **Jedes Vorstandsmitglied allein oder 1 % der Mitglieder (mindestens 3)**; der Not-Aus gilt sofort und muss innert **14 Tagen** per Abstimmung bestätigt oder aufgehoben werden | Muss schnell wirken; die Bestätigung verhindert Missbrauch |
| B6 | Verhältnis zu abgespaltenen Gruppen | Art. 11 Abs. 2 | **Vorerst offen lassen**; Regel erst, wenn eine Spaltung absehbar ist | Ohne konkreten Fall lässt sich keine sinnvolle Dachorganisation entwerfen |

## C. Verein (Statuten, vor der Gründung) – entschieden

| # | Was | Wo | Vorschlag | Begründung |
|---|---|---|---|---|
| C1 | Sitz | Statuten Art. 1 | **Wohngemeinde eines Gründungsmitglieds**, an der Gründung festlegen | Formell nötig, inhaltlich ohne Bedeutung |
| C2 | Einladungsfrist Vereinsversammlung | Art. 8 Abs. 2 | **20 Tage** | Übliche Vereinspraxis |
| C3 | Grösse des Vorstands | Art. 9 Abs. 1 | **3** | Minimum für Kollektivunterschrift zu zweien plus Stellvertretung |
| C4 | Amtsdauer, Wiederwahl | Art. 9 Abs. 2 | **1 Jahr, höchstens dreimal wiederwählbar** (4 Jahre total) | Trial Phase und Rotation |
| C5 | Ausgabenschwelle ohne eigenes Proposal | Art. 9 Abs. 3 | **CHF 500 im Einzelfall** | Laufende Kosten (Hosting, Domain) ohne Abstimmung, alles Grössere per Proposal |
| C6 | Frist für die Bestätigung vorsorglicher Handlungen | Art. 9 Abs. 6 | **7 Tage** | Kurz, damit der Vorstand nicht auf Vorrat handelt |
| C7 | Zahl der Rechnungsprüfenden | Art. 10 Abs. 1 | **2** | Vier-Augen-Prinzip |
| C8 | Mitgliederbeitrag | Art. 11 Abs. 2; Partei, «Finanzen» | **freiwillig, Richtwert CHF 30 pro Jahr** | Niemand wird ausgeschlossen, Richtwert gibt Orientierung |
| C9 | Mandatsabgabe von Gewählten | Partei, «Finanzen» | **10 % der Entschädigung** | Üblicher Rahmen bei Schweizer Parteien |
| C10 | Haftung des Vorstands | Partei, «Offene Fragen» | **Vereinshaftpflichtversicherung prüfen**, sobald der Verein Geld verwaltet | Senkt die Hürde, ein Vorstandsamt zu übernehmen |
| C11 | Datum und Ort der Gründung | Art. 17 | **An der Gründung eintragen** | – |

## D. Voting-App (vor Stufe 2) – entschieden

| # | Was | Wo | Vorschlag | Begründung |
|---|---|---|---|---|
| D1 | e-ID-Merkmal für die Einmaligkeit | Voting-App 3.1 | **Technisch abklären**, sobald die e-ID verfügbar ist; Bedingung: dauerhaft, eindeutig, nicht öffentlich | Hängt von der e-ID ab, nicht von einem Entscheid |
| D2 | Frist zum Nachholen des e-ID-Nachweises nach Bürgschaft | Voting-App 3.1 | **12 Monate nach Start von Stufe 2** | Genug Zeit für alle, die erst eine e-ID beziehen müssen |
| D3 | Maximale Delegationskette | Voting-App 3.2 | **5 Stufen** | Lange Ketten sind kaum nachvollziehbar |
| D4 | Obergrenze für Delegierte | Voting-App 3.2 | **5 % der Stimmberechtigten, mindestens 10 Stimmen** | Der Mindestwert verhindert, dass bei wenigen Mitgliedern gar nicht delegiert werden kann |
| D5 | Aufbewahrung von IP-Adressen | Voting-App 6 | **7 Tage** | Genug für Missbrauchsabwehr, sonst Datensparsamkeit |
| D6 | Teilung des Entschlüsselungsschlüssels | Voting-App 6 | **3 von 5 Personen**, per Abstimmung gewählt, nicht alle im Vorstand | Keine Einzelperson kann Stimmen vorzeitig entschlüsseln |
| D7 | Repository `Swiss-DePa/voting-app` | Voting-App 5 | **anlegen, sobald jemand mit Stufe 1 beginnt** | Kein leeres Repository auf Vorrat |
| D8 | Technik | Voting-App 5 | **Entscheiden die Entwickelnden**, vorher prüfen, ob eine bestehende Open-Source-Lösung passt | Wer baut, soll die Werkzeuge wählen |

## E. Weitere Entscheide – entschieden

| # | Was | Wo | Vorschlag | Begründung |
|---|---|---|---|---|
| E1 | Grundwerte | Partei, «Grundwerte» | **Die fünf vorgeschlagenen Grundwerte in die Verfassung aufnehmen** (Art. 2a, [dao#4](https://github.com/Swiss-DePa/dao/pull/4)) | Erste inhaltliche Weichenstellung |
| E2 | Start-Variante | Partei, «Mögliche Roadmaps» | **Variante A: Wirkung zuerst** | Passt zu wenigen aktiven Leuten, braucht weder Verein noch Wahlerfolg |
| E3 | Themenbereiche für die Delegation | Voting-App 3.2 | **Finanzen, Umwelt und Energie, Bildung, Digitales, Gesellschaft, Organisation** (Organisation = interne Regeln von Swiss DePa) | Wenige, breite Bereiche, damit Delegationen überschaubar bleiben |
| E4 | Subnet Governance Network, Annahmen A1–A4, A6, A7 (Abschnitt 7.3) | technical-system | **bestätigen**; A1 an die absolute Mehrheit angepasst (wie A10 oben) | Die übrigen sind technische Arbeitsannahmen |
| E5 | Subnet Governance Network, Annahme A5 (Autor) | technical-system, Kopf | **«Swiss DePa»** | Vom Autor festgelegt |

## Überblick

| Gruppe | Anzahl | Wann nötig | Wer entscheidet |
|---|---|---|---|
| A Abstimmen | 11 | vor dem ersten Testlauf der Voting-App | Leads, per PR in `dao` |
| B Rechte, Schutz, Änderung | 6 | vor dem ersten Testlauf | Leads, per PR in `dao` |
| C Verein | 11 | vor der Gründung | Gründungsmitglieder |
| D Voting-App | 8 | vor Stufe 2 | Leads und Entwickelnde |
| E Weitere | 5 | so bald wie möglich | Leads |

Siehe auch: [Partei](Partei.md) · [Statuten-Entwurf](Statuten-Entwurf.md) · [Voting-App](Voting-App.md) · [Roadmap](Roadmap.md)
