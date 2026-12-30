# TaxBridge ELSTER

**Deutsche Steuersoftware für Datenerfassung, Formularlogik, Plausibilitätsprüfung und eine spätere ELSTER-/ERiC-Integration**

> **Projektstatus:** aktive Produktentwicklung, derzeit vor der ERiC-Integration.  
> **Wichtiger Hinweis:** TaxBridge ELSTER ist kein offizielles ELSTER-Produkt und behauptet derzeit keinen Zugang zum ELSTER-Produktionssystem.

## Produktidee

TaxBridge soll steuerlich relevante Unternehmensdaten einmal strukturiert erfassen und anschließend nachvollziehbar auf die benötigten deutschen Steuerformulare abbilden.

Der geplante Ablauf:

1. Unternehmens-, Rechnungs- und Transaktionsdaten erfassen oder importieren.
2. Daten steuerlich klassifizieren und den relevanten Formularfeldern zuordnen.
3. Abhängigkeiten zwischen Feldern und Formularen verständlich darstellen.
4. Daten lokal vorprüfen und widersprüchliche Angaben anzeigen.
5. Fehler, Warnungen und fehlende Angaben mit einer verständlichen Begründung ausgeben.
6. Den endgültigen Datensatz durch den Benutzer freigeben lassen.
7. Nach offizieller Freigabe die ERiC-Komponente für die abschließende Prüfung und Übermittlung verwenden.

## Erster Produktumfang

Der erste Entwicklungsschritt konzentriert sich auf:

- Umsatzsteuer-Voranmeldung (UStVA);
- Einnahmenüberschussrechnung (EÜR);
- strukturierte Rechnungs- und Transaktionsdaten;
- ein versioniertes Formular- und Feldregister;
- Abhängigkeiten zwischen Formularfeldern;
- jahresbezogene Datenmodelle;
- lokale Vorprüfung ohne Übermittlung;
- Prüfberichte und nachvollziehbare Änderungsprotokolle;
- eine versionierte XML-Abbildung.

Später kann das Produkt um Einkommensteuer-, Gewerbesteuer-, Körperschaftsteuer- und Lohnsteuer-Prozesse sowie professionelle Mehrmandantenfunktionen erweitert werden. Es wird ausdrücklich nicht behauptet, dass alle Formulare bereits umgesetzt sind.

## Technische Architektur

```text
Benutzeroberfläche
        |
Internes TaxBridge-Datenmodell
        |
Formularregister und Prüfungslogik
        |
Versionierte XML-Abbildung
        |
Lokale Vorprüfung / simulierte ERiC-Schnittstelle
        |
Offizielle ERiC-Schnittstelle (Entwicklerzugang erforderlich)
        |
ELSTER-Prüfung und Übermittlung
```

Die Benutzeroberfläche, das interne Datenmodell, die Erklärungen und der Prüfprozess werden von TaxBridge entwickelt. ERiC ist als offizielle technische Komponente für die abschließende Prüfung und Übermittlung vorgesehen, nicht als Ersatz für das gesamte Produkt.

## Entwicklung ohne offiziellen Zugang

Vor dem Erhalt offizieller ERiC-Unterlagen können unabhängig entwickelt werden:

- ein versioniertes Formular- und Feldregister;
- Datenstrukturen und XML-Abbildungen;
- Feldabhängigkeiten und eigene Konsistenzprüfungen;
- verständliche Fehlererklärungen;
- synthetische Testfälle;
- eine klar abgegrenzte simulierte Übertragungsschnittstelle.

Es werden keine ERiC-Bibliotheken, Zugangsdaten oder vertraulichen Entwicklerunterlagen in dieses öffentliche Repository eingestellt.

## Zielgruppen

- Freiberufler und Einzelunternehmen;
- kleine und mittlere Unternehmen;
- Steuerkanzleien und Buchhaltungsdienstleister;
- Finanz- und Lohnabrechnungsabteilungen;
- Softwareanbieter mit deutschen Steuerprozessen.

## Sicherheitsgrundsätze

- keine echten Steuerdaten im öffentlichen Repository;
- ausschließlich synthetische Testdaten;
- keine ELSTER-Zertifikate, Passwörter oder API-Schlüssel im Quellcode;
- ausdrückliche Benutzerbestätigung vor jeder Übermittlung;
- getrennte Entwicklungs-, Test- und Produktionsumgebungen;
- Protokollierung wichtiger Änderungen und Übertragungsschritte;
- Datenminimierung sowie Export- und Löschmöglichkeiten;
- kein Reverse Engineering;
- keine Behauptung einer offiziellen ELSTER-Zugehörigkeit.

## Dokumentation

- [Produktumfang](docs/PRODUCT-SCOPE.md)
- [Technische Architektur](docs/TECHNICAL-ARCHITECTURE.md)
- [Erklärung zur ELSTER-Entwicklerregistrierung](docs/ELSTER-REGISTRATION.md)
- [Konzept der lokalen UStVA-Vorprüfung](docs/USTVA-OFFLINE-VALIDATION.md)
- [Sicherheit und Datenschutz](docs/SECURITY.md)
- [Entwicklungsplan](ROADMAP.md)

## Haftungshinweis

TaxBridge ELSTER befindet sich in der Entwicklung. Das Projekt stellt keine Steuer- oder Rechtsberatung dar und ersetzt keine qualifizierte steuerliche Beratung. Eine offizielle Übermittlung hängt von der erfolgreichen Registrierung, der technischen Integration und der jeweiligen Freigabe im ELSTER-Entwicklerprozess ab.
