# QCC – zentrale Projektakte

**Stand der Projektakte:** 01.12.2026<br>
**Status:** Arbeitsgrundlage für neue ChatGPT-Chats; keine technische Abnahme  
**Repository:** `Vmerkelqcc/QCC-Konfigurator` (öffentlich)

> **Wichtig:** Diese Datei enthält ausschließlich nichtvertrauliche Projektinformationen. Keine geheimen Preisformeln, internen Kalkulationsregeln, Kundendaten, Zugangsdaten, Schlüssel oder Sicherheitsdetails eintragen. Vertrauliche technische Dokumentation gehört später an einen geschützten Ort.

## 1. Ziel und Grundsätze

QCC ist ein bereits bestehender Konfigurator mit Eingaben, Zeichnungen, Berechnungen und PDF-Ausgabe. Er soll langfristig an Geschäftskunden bzw. Großhändler vermarktet werden. **Kein Neubau:** Vorhandene Funktionen sollen erhalten und gezielt abgesichert und erweitert werden.

Der Betreiber hat keine Programmiererfahrung und benötigt einen nachvollziehbaren, möglichst wartungsarmen Arbeitsablauf. Änderungen sollen nicht dazu führen, dass zuvor funktionierende Bereiche unbemerkt kaputtgehen.

## 2. Bestätigter Entwicklungs- und Veröffentlichungsstand

- **QCC 8.79, freigegebener Teststand 45** wurde am **01.12.2026** an der unveränderten [Händleradresse](https://vmerkelqcc.github.io/QCC-Konfigurator/haendler.html) veröffentlicht. [Veröffentlichungscommit](https://github.com/Vmerkelqcc/QCC-Konfigurator/commit/1a9e661e8e6254a9d16e3e3463110fcc5ea9bb18). Übertragen wurden die vom Betreiber akzeptierte Korrektur des Händleraufschlags in den Händlerrechnern sowie die optionale Doppelneigung ausschließlich im eigenständigen Wangenrechner. Andere Anwendungen, insbesondere die Schnellkalkulation, blieben unverändert.
- **Schutz beibehalten:** bestehendes Passwort und bestehender Link unverändert; vollständige verschlüsselte Nutzlast mit frischen Zufallsparametern, bisherige Login-/Sitzungshülle unverändert. Abmeldung parsergestützt am tatsächlichen Dokumentende eingefügt, exakt einmal und außerhalb aller Programmskripte. Alle 113 Skriptblöcke der freigegebenen Anwendung unverändert übernommen. Im Releasecommit wurde ausschließlich `haendler.html` ersetzt.
- **Technisch bestätigt:** Preisprüfungen, Wangen-/Kontur-/Speicherprüfungen und kontrollierte Sitzungsmodellprüfungen bestanden; Verschlüsselung und Entschlüsselung über zwei Schnittstellen bytegenau bestätigt, falsches Passwort kryptografisch abgewiesen. Der Betreiber hatte die Wangenfunktion im privaten TEST persönlich akzeptiert und bestätigte die Preiskorrektur vor der ausdrücklichen LIVE-Freigabe.
- **Auslieferung 01.12.2026, 20:03 MEZ:** bestehender LIVE-Link, zusätzlicher Cache-Prüfabruf und Datei aus dem Releasecommit liefern HTTP 200 und exakt dieselbe geprüfte verschlüsselte Datei (SHA-256 `c654de5cd019c3ebbc092ea420c523bff85e2b25ec7463055c0292f0c5a9d6d5`). Auch die tatsächlich abgerufene Datei wurde mit dem unveränderten Passwort erfolgreich entschlüsselt und mit der freigegebenen Anwendung abgeglichen. [GitHub-Pages-Build erfolgreich](https://github.com/Vmerkelqcc/QCC-Konfigurator/actions/runs/46721576366).
- **Prüfgrenzen:** Keine neue echte Browserbedienungs-, Login-/Historien-/Tab-Duplikat-/Wiederherstellungsprüfung und keine visuelle PDF-/Druckabnahme in dieser Runde wegen der bestehenden Browserzugriffsgrenze. Die technischen Sitzungsmodelle ersetzen diese praktischen Tests nicht. Kein tatsächlicher Acht-Stunden-Browserlauf behauptet. Die bestehende Freigabe zur Übernahme der beiden akzeptierten Funktionen und die unveränderte Hülle sind dokumentiert; die praktische Nachprüfung am LIVE-Link bleibt offen.
- **Rückweg:** vorheriger Stand über Commit `6e4ab4e8ab5581b31027a777f2a7aa078022f308` bzw. Branch `backup/live-2026-12-01-before-test45`. Vertrauliche Quell- und Prüfdetails liegen ausschließlich in der privaten Entwicklungsakte.

- **QCC 8.79, freigegebene private Testfassung 43** wurde am 29.11.2026 an der unveränderten [Händleradresse](https://vmerkelqcc.github.io/QCC-Konfigurator/haendler.html) veröffentlicht. [Veröffentlichungscommit](https://github.com/Vmerkelqcc/QCC-Konfigurator/commit/b83dd3d7fc07c8b46702d38272b60fbfc6143775). Die Händlerdatei bleibt vollständig verschlüsselt; bestehendes Passwort und Anmelde-/Sitzungshülle wurden beibehalten. In diesem Commit wurde ausschließlich `haendler.html` geändert.
- Vorprüfung: Quellstand und Ausgangs-LIVE gesichert, Einfügestelle der Abmeldung parsergestützt am tatsächlichen Dokumentende geprüft, alle 111 ursprünglichen Skriptblöcke unverändert, Verschlüsselung/Entschlüsselung bytegenau über zwei Schnittstellen abgeglichen, falsches Passwort kryptografisch abgelehnt. Acht kontrollierte Modellprüfungen der nativen Sitzungsvalidierung bestanden. Der Betreiber bestätigte Anmeldung und Abmeldung an der vorbereiteten verschlüsselten Datei; ein Zugang über Vorwärts wurde nicht beobachtet, Vorwärts war nicht verfügbar.
- **Offene praktische Prüfungen und ausdrückliche Betreiberfreigabe:** Browser-Neuladen, Tab-Duplikat, Browser-Wiederherstellung und echter Acht-Stunden-Ablauf wurden in dieser Runde nicht praktisch bestätigt. Die Browserautomation wurde wegen nicht zuverlässig ermittelbarer Browseradresse beendet. Der Betreiber wurde über diese konkreten Lücken informiert und hat den Upload ausdrücklich dennoch freigegeben. Keine vollständige Browser- oder Funktionsabnahme behauptet; browserseitige Nachprüfung am LIVE-Link bleibt offen.
- Auslieferung am 29.11.2026 um 20:29 MEZ bestätigt: unveränderter LIVE-Link, zusätzlicher Cache-Buster und Datei aus dem Veröffentlichungscommit liefern HTTP 200 und bytegenau dieselbe geprüfte verschlüsselte Datei. GitHub-Pages-Build erfolgreich. Bereits geöffnete Seiten können ein Neuladen benötigen. Vorheriger Stand wiederherstellbar über Commit `0a2c4e49704cbb4d5db181f850eaa5aa0e332d5d` und Branch `backup/live-2026-11-29-before-private-test43`.
- **Nachfolgender Nutzertest am LIVE-Link:** Der Betreiber bestätigte erfolgreiche Anmeldung und die sichtbaren Zugänge zu Rechnern, Angeboten und Projektmappe und akzeptierte diesen sichtbaren Stand. Das ist eine bestätigte LIVE-Sichtprüfung; daraus wird keine vollständige Prüfung von Berechnungen, PDFs oder den oben genannten noch offenen Sitzungsszenarien abgeleitet.


- **QCC 8.79, freigegebener Teststand 22** wurde am 22.11.2026 an der bestehenden Händleradresse veröffentlicht. Die Aktualisierung umfasst unter anderem Kantteile mit Gruppenauswahl und Konturanschlag, die zugeordneten Excel-Kilopreise, kompakte Sammel-PDFs mit bemaßten Profilskizzen sowie Zoom, Verschieben und gemeinsame Längeneingabe in der Draufsicht der Mauerabdeckung. Zentimetermaße im PDF werden mit höchstens einer Nachkommastelle angezeigt. [Händlerseite](https://vmerkelqcc.github.io/QCC-Konfigurator/haendler.html) · [Veröffentlichungscommit](https://github.com/Vmerkelqcc/QCC-Konfigurator/commit/dbeab4349d4e9bab97a9b9dc58bb623539794493)
- Vor dem Upload wurden die verschlüsselte Datei und ihre HTML-Struktur sowie die Browserabläufe für Anmeldung, Neuladen, Navigation, kopierte Sitzungsdaten in einem zweiten Tab, Browser-Wiederherstellung, Zeitablauf und Abmelden geprüft. Kantteilzeichnung, eine Excel-Preisreferenz und ein PDF mit zwei Positionen wurden geprüft. Die Händleradresse lieferte bytegenau die geprüfte Datei aus. Anmeldung, Neuladen und Abmelden wurden mit dieser ausgelieferten Datei in Chromium bestätigt.

- **Vorheriger veröffentlichter Stand 8.79** wurde am 19.11.2026 auf der bestehenden Händlerseite bereitgestellt. [Händlerseite](https://vmerkelqcc.github.io/QCC-Konfigurator/haendler.html) · [Veröffentlichungscommit 8.79](https://github.com/Vmerkelqcc/QCC-Konfigurator/commit/1c7455e0ec11def58fa3f6cbfaa94c1c9aac27d3)
- Die gemeinsame Projektmappe nimmt jetzt auch Kantteile auf. Mauerabdeckung und Kantteile zeigen beim Zeichnen am nächstgelegenen Konturende eine gestrichelte Vorschau. Bei der Mauerabdeckung stehen „Zeichnen“ und „Bearbeiten“ für Profil und Draufsicht zur Verfügung. Bei Giebelfenstern bleiben die Maße zunächst eingeklappt. Sichtbar sind zwei Abstände nach oben und einer zur unteren Giebelkante.
- Die geschützte Datei hat 16 Browserprüfungen bestanden, einschließlich Einzelpreisprüfung, Zeichnen, Giebelfenster und gemeinsamer Projektmappe. Am Live-Link wurden Dateistand, Anmeldung, Start des Konfigurators, Neuladen und Abmelden bestätigt.

- **Vorheriger veröffentlichter Stand 8.78** wurde am 19.11.2026 auf der bestehenden Händlerseite bereitgestellt. [Händlerseite](https://vmerkelqcc.github.io/QCC-Konfigurator/haendler.html) · [Veröffentlichungscommit 8.78](https://github.com/Vmerkelqcc/QCC-Konfigurator/commit/6340c779c34b590d7158da30c54ea556ac6a7765)
- Der Stand enthält den erweiterten Kantteilrechner mit Sammelbestellung, eigenständig aufklappbarer Einzelpreisprüfung und Kunden-PDF. Schritt-für-Schritt-Hilfen stehen bei Mauerabdeckung und Kantteilen zur Verfügung. Die Flächenrechner enthalten unter anderem die Korrekturen am Fugenkreuz und an der Falzeinteilung.
- Die geschützte Fassung hat 13 Browserprüfungen bestanden. Dazu gehörten Anmeldung, Sitzungsdauer, Neuladen, Zurück und Vorwärts, Tab-Duplikat, Wiederherstellung, Abmelden sowie repräsentative Preis- und PDF-Prüfungen. Die ausgelieferte Händlerseite wurde anschließend im Browser auf Dateistand, Anmeldung, Start, Neuladen und Abmelden geprüft.

- **Vorheriger veröffentlichter Stand 8.71** war ab dem 18.11.2026 aktiv.
- Die geschützte Datei von 8.71 ist im [Veröffentlichungscommit `409556950eb0`](https://github.com/Vmerkelqcc/QCC-Konfigurator/commit/409556950eb0f851b6626827ce7af230441a3680). Der [vorherige Stand 8.69](https://github.com/Vmerkelqcc/QCC-Konfigurator/commit/1e4dd70479efababeb8c5bbf2e45b8d25bf7be98) ist über die GitHub-Historie wiederherstellbar.
- Änderungen in 8.71 betreffen die Mauerabdeckung, Schornstein, Flächenrechner, Giebel und Gauben sowie die PDF-Ausgabe.
- Die geschützte Datei wurde vor dem Upload in Chrome unter anderem mit Anmeldung, Tab-Duplikat, Wiederherstellung, Abmelden, zeitlichem Ablauf und PDF-Export geprüft. Am Live-Link wurden Dateistand, Anmeldung, Start des Konfigurators, Reload und Abmelden bestätigt.
- Automatisierte Regressionstests werden weiter ausgebaut. Server-Migration und Lizenzverwaltung stehen noch aus.

## 3. Aktuelle Priorität: Stabilisierung

Vor neuen Funktionen werden bekannte Fehler in bestehenden Programmabläufen und in PDF-Ausgaben behoben. Es gibt noch Probleme, deren genaue Liste und Reproduktionsschritte aus dem aktuellen Code bzw. den bisherigen Entwicklungschats erhoben werden müssen.

**Nächster technischer Schwerpunkt:** Ein separates automatisiertes Testsystem, das bereits funktionierende Abläufe nach jeder Änderung kontrolliert (Regressionstests). Dazu gehören – schrittweise und mit verifizierten Soll-Ergebnissen – Produktauswahl, Eingaben, Rechenergebnisse, Zeichnungen, PDF-Inhalte und die tatsächlich veröffentlichte geschützte HTML-Version. Ein Werkzeug wie Playwright ist eine Möglichkeit, aber noch keine beschlossene Implementierung.

Alte fehlerhafte Ergebnisse dürfen nicht unkritisch als Sollwerte übernommen werden.

## 4. Geplante Erweiterungen (noch nicht implementiert)

### Geführte Hilfe für Einsteiger

Ein einfacher **regelbasierter** Assistent im bestehenden QCC, zunächst für Gauben:
1. Nutzer wählt ein Vorhaben, beispielsweise Gaube und Gaubenform.
2. Der Guide markiert jeweils das benötigte vorhandene Eingabefeld und erläutert es knapp.
3. Nach gültiger Eingabe geht er zum nächsten Schritt; Zurück/Beenden bleiben möglich.
4. Nach Maßen und Konturen erklärt er relevante Leistenpositionen und zeigt nur fachlich begründete, situationsabhängige Profilvorschläge.
5. Abschlusskontrolle und Übergang zur vorhandenen Berechnung/PDF-Ausgabe.

Keine künstliche Intelligenz erforderlich; die eigentlichen Rechenfunktionen sollen davon unabhängig bleiben. Umsetzung erst nach der Stabilisierung.

### Geplantes kommerzielles System

Später sind Anmeldungen, Lizenzen und eine Verlagerung vertraulicher Preisberechnungen auf einen Server vorgesehen; **Supabase** ist als mögliche Plattform geplant. Details, Aufwand und Migration sind noch zu prüfen. GitHub kann dabei weiterhin der Code- und Versionsverwaltung dienen; es muss nicht dauerhaft die gesamte Anwendung ausliefern.

## 5. Feste Arbeitsregeln für Browser und Desktop-App

- **Vor jeder Codeänderung:** aktuelle Version, betroffene Dateien und funktionierende Ausgangsbasis feststellen. Nicht auf ältere Chat-Annahmen zurückfallen.
- **Sicherung:** Vor riskanten Eingriffen einen wiederherstellbaren Stand erhalten; Änderungen möglichst klein halten.
- **Fehlerursachen beheben,** statt immer weitere Reparatur-Schnipsel über alte Lösungen zu schichten.
- **Prüfen vor Veröffentlichen:** Erst geeignete Tests ausführen, bekannte Abweichungen offenlegen und danach freigeben; keine ungetesteten Änderungen als fehlerfrei bezeichnen.
- **GitHub-Arbeitsweise:** Wenn im jeweiligen Chat/Modus eine autorisierte GitHub-Schreibfunktion vorhanden ist, soll ChatGPT die vereinbarten Änderungen möglichst selbst übertragen. Wenn nicht, offen benennen, welche Funktion oder Berechtigung fehlt.
- **Browser/Desktop:** Dieselbe Projektakte und derselbe Versionsstand dienen als Grundlage. Ein Dokument kann fehlende Desktop-App-Funktionen nicht freischalten; Unterschiede der verfügbaren Werkzeuge müssen gesondert geprüft werden.
- **Kein automatischer Dauerbetrieb:** ChatGPT kann bei konkreten Sitzungen helfen, überwacht den QCC jedoch nicht ohne ausdrücklich eingerichtete Überwachung.
- **Protokoll:** Nach relevanten Änderungen Versionsstand, Ergebnis, offene Fehler, nächste Schritte hier knapp aktualisieren. Die jeweils aktuelle ausführbare HTML-Datei bleibt die maßgebliche technische Quelle.

## 5a. Verbindliche Upload-Arbeitsanweisung

Für neue verschlüsselte Händler-Veröffentlichungen gilt zusätzlich die [QCC-Upload-Arbeitsanweisung](./QCC_UPLOAD_ARBEITSANWEISUNG.md). Sie enthält die verbindlichen Regeln für Passwortabfrage im jeweiligen Chat, AES-256-GCM/PBKDF2-SHA256, die tabgebundene maximale Acht-Stunden-Freigabe, Abmelden, Schutz vor falscher HTML-Einfügeposition, Tests vor und nach dem Upload, Sicherung und GitHub-Rückweg. **Kein Upload ohne nachgewiesene erforderliche Prüfungen.** Diese Regeln gelten für Browser und Desktop-App, soweit dort die nötigen Werkzeuge tatsächlich verfügbar sind. Niemals Passwort oder geheime Codeinhalte dokumentieren.

## 6. Offene Aufgaben

1. Vorhandene Entwicklungschats / Zusammenfassungen nach weiteren **bestätigten** Projektentscheidungen und offenen Fehlern durchsehen; Akte danach aktualisieren.
2. Neueste HTML-Datei und tatsächliches Verhalten prüfen; Fehler nach Bereich, Reproduktionsschritten und Priorität erfassen.
3. Regressionstests zunächst für einige verlässlich funktionierende Kernabläufe anlegen; Tests nach Fehlerbehebungen ausbauen.
4. Unterschiede bei GitHub-Schreibzugriff zwischen Browser und Desktop-App anhand des verwendeten Arbeitsmodus und der Verbindung untersuchen.
5. Erst danach den geführten Gauben-Assistenten planen und umsetzen.
6. Später private Ablage für vertrauliche Unterlagen sowie Architektur der Serverberechnungen und Lizenzierung entscheiden.

## 7. Übergabe an einen neuen Chat

Für einen neuen Chat möglichst diesen Einstieg verwenden:

> Wir arbeiten am bestehenden QCC-Konfigurator. Lies bitte zuerst die aktuelle Datei `QCC_PROJEKTAKTE.md` im GitHub-Repository `Vmerkelqcc/QCC-Konfigurator`, prüfe den neuesten Code- und Versionsstand und frage nur nach fehlenden entscheidenden Informationen. Nichts auf Grundlage veralteter Versionen überschreiben. Vorrang: bestehende Fehler beheben und Regressionstests aufbauen; neue Funktionen erst danach. Beachte, dass das Repository öffentlich ist.

**Hinweis:** Nicht jeder Chat bzw. jede Desktop-App-Sitzung hat automatisch GitHub-Zugriff. Dann muss die Akte über eine verfügbare Verbindung gelesen oder manuell bereitgestellt werden.


## 13.12.2026 – Freigegebene VMX-Testfassung als verschlüsselte Händlerfassung

Die vom Betreiber geprüfte private Testfassung wurde ausdrücklich für die öffentliche Aktualisierung freigegeben. Der bestehende Pfad haendler.html und das bisherige Passwort bleiben erhalten. Die Öffnungsseite trägt VMX und Anmelden ohne Versionsnummer; auch der Anwendungstitel enthält keine Versionsnummer.

Enthalten sind die übersichtlichere Navigation mit Projektmappe und lokalen Projektdateien, Bauteil-/Profilbearbeitung, optionale Zuschnittansichten und Deckmaßansicht sowie Mauerlängen direkt in der Zeichnung mit gemeinsamem OK. Die freigegebenen Berechnungs-, Excel-, PDF- und Speicherskripte bleiben unverändert.

Verschlüsselung weiterhin AES-256-GCM mit PBKDF2-SHA256 und600000 Iterationen, frischem Salt und IV. Der gesamte Anwendungscode liegt ausschließlich in verschlüsselter Nutzlast. Passwort und entschlüsselte Quelle werden nicht veröffentlicht. Parsergestützte Einfügung der Abmeldung am tatsächlichen Body-Ende geprüft; sämtliche115 ursprünglichen Skriptblöcke bytegleich übernommen.

Die bei der Vorprüfung nach Navigation entdeckte Schwäche der Tab-Kopiersperre wurde mit einer zusätzlichen exklusiven Browser-Sperre korrigiert. Acht-Stunden-Limit, nicht exportierbarer Sitzungsschlüssel und Abmeldung bleiben erhalten.

Prüfungen:83 private Funktionsgruppen und8 Sitzungsmodellfälle bestanden; unabhängige WebCrypto-Entschlüsselung, falsches/richtiges Passwort, Reload, Zurück/Vorwärts, nach Navigation kopierte Sitzung, Abmeldung/Wiederanzeige, kontrollierter Acht-Stunden-Ablauf und Uhr-Rückstellung im Browser geprüft. Abgelaufene kopierte Wiederherstellung bleibt gesperrt. Die Sitzungskopie wurde kontrolliert mit kopiertem Sitzungsdatensatz und Tabkennung geprüft; keine Behauptung einer manuell angeklickten Browser-Duplizieren-Funktion oder echter Browser-Neustartwiederherstellung. Ein isolierter MutationObserver-Hinweis trat in einem früheren Frame-History-Test auf und war in der abschließenden gesonderten Reload-/Navigationsprüfung nicht reproduzierbar; bestehende Anwendungsskripte wurden deswegen nicht geändert.

Verifizierter Trapez-Sollfall ergibt unverändert971,94 Euro; Kunden-PDF-Ausgabe meldet Download gestartet. Die Download-Ereignisabnahme des Test-Frames war nicht verfügbar; PDF-Erzeugung ist zusätzlich durch die bestehenden automatischen Prüfungen abgedeckt.

Vorheriger öffentlicher Commit:4008e06ba16c037670388eae10c8086604dbcc0a. Dieser Stand bleibt über Git wiederherstellbar. Freigegebener privater Quellcommit:a87e4c57acb02d5278e57b26518123aad0efcf83. Verschlüsselte Datei SHA-256:355e1d270205a1de88d1da35ebeeae74948a3d2237106d59d8db7c0fef2c55f3.

Auslieferungsabgleich und Nachprüfung werden nach dem Push getrennt dokumentiert.

### Bestätigte Nachprüfung der Veröffentlichung

GitHub Pages liefert die neue verschlüsselte Datei bytegleich aus. Tatsächlicher öffentlicher Händler-Link im Browser geprüft: VMX-Anmeldung ohne Versionsnummer, korrektes Passwort, Reload mit gültiger Sitzung, neuer Rechneraufbau, unveränderter Trapez-Sollpreis971,94 Euro, PDF-Ausgabe mit Abschlussmeldung sowie Abmeldung und erneuter Reload mit Anmeldeseite. Keine Browserfehler in diesem abschließenden öffentlichen Ablauf. Veröffentlichungscommit4e70c3c0126a50e4b5061a6e2bc7e2723c1445b4.

## 25.12.2026 – Aktualisierte verschlüsselte Händlerfassung

Der [Blechkonfigurator](https://vmerkelqcc.github.io/QCC-Konfigurator/haendler.html) enthält die überarbeitete Winkeldarstellung und Zuordnung des Schnittversatzes im Wangen-PDF sowie die Korrekturen am Fenstersteg und am vorderen Gaubenkranz. Die Preistabelle und das Anmeldeverfahren bleiben unverändert.

Die [Veröffentlichung](https://github.com/Vmerkelqcc/QCC-Konfigurator/commit/2d9a0d50fb3cb6367bd5fda97f66c448eba2e957) hat ausschließlich die verschlüsselte Händlerdatei aktualisiert. Der [vorherige Stand](https://github.com/Vmerkelqcc/QCC-Konfigurator/commit/b11927ed529590b85ae77004e74791eaac157cda) bleibt über die Versionshistorie wiederherstellbar.

Vor dem Upload wurden Anmeldung, Neuladen, Abmeldung, die simulierte Sitzungsgrenze und ein Wangenbeispiel lokal im Browser geprüft. GitHub Pages lieferte die geprüfte Datei bytegleich aus. Am öffentlichen Link wurde die Anmeldesperre beim Öffnen und Neuladen bestätigt. Eine erneute Anmeldung am öffentlichen Link war nicht Teil der Nachprüfung.
