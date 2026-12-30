# Erklärung zur ELSTER-Entwicklerregistrierung

## Produkt

TaxBridge ELSTER ist eine geplante deutsche Steuersoftware für Freiberufler, Einzelunternehmen, kleine und mittlere Unternehmen sowie professionelle Buchhaltungs- und Steuerdienstleister.

Das Produkt soll Geschäftsdaten strukturiert erfassen, auf deutsche Steuerformulare abbilden, fachlich plausibilisieren und – nach erfolgreicher Registrierung und technischer Freigabe – über die offiziellen ELSTER/ERiC-Komponenten übertragen.

## Begründung der Anmeldung

Für die Entwicklung des Produkts werden die offiziellen Entwicklerunterlagen benötigt. Insbesondere sollen die Datenmodelle, XML-Schemata, Feldzuordnungen, Jahresversionen und Plausibilitätsregeln in eine eigene, benutzerfreundliche Steuerdaten- und Validierungsarchitektur integriert werden.

Der erste konkrete Anwendungsfall ist die Umsatzsteuer-Voranmeldung. Weitere Anwendungsfälle sollen schrittweise folgen:

- Einnahmenüberschussrechnung;
- Einkommensteuer-bezogene Daten;
- Gewerbesteuer;
- Körperschaftsteuer;
- Lohnsteuer- und Payroll-Workflows;
- professionelle Mehrmandanten- und Kanzleifunktionen.

## Entwicklungsstand

Das Projekt befindet sich in der aktiven Produkt- und Architekturentwicklung. Bereits definiert sind:

- Produktvision und Zielgruppen;
- UStVA-zentrierter erster Funktionsumfang;
- ERiC-unabhängige Systemarchitektur;
- Versionierungs- und Sicherheitskonzept;
- Offline-Vorprüfung und XML-Mapping als Entwicklungsziele;
- eine klare Grenze zwischen eigener Anwendung und offizieller ERiC-Komponente.

Nach Erhalt des Entwicklerzugangs sollen die offiziellen ERiC-Releaseunterlagen und Testmöglichkeiten verwendet werden. Die Integration wird nicht durch Reverse Engineering erfolgen.

## Geplante Nutzung der offiziellen Komponenten

Die offizielle ERiC-Komponente soll ausschließlich für die vorgesehenen Aufgaben eingesetzt werden:

1. Erstellung eines offiziellen XML-Datensatzes aus dem internen TaxBridge-Datenmodell;
2. Schema- und Plausibilitätsprüfung;
3. Anzeige von Fehlern und Hinweisen in der Benutzeroberfläche;
4. Übermittlung erst nach ausdrücklicher Benutzerbestätigung;
5. Speicherung des offiziellen Übertragungsprotokolls.

Die Benutzeroberfläche, das interne Datenmodell, die Erklärungen, der Prüfworkflow und die Audit-Funktionen werden von TaxBridge entwickelt.

## Datenschutz und Sicherheit

- Es werden keine echten Steuerdaten im öffentlichen Repository gespeichert.
- Entwicklung und Tests verwenden ausschließlich synthetische Daten.
- ELSTER-Zertifikate, Passwörter und Zugangsdaten werden nicht im Quellcode gespeichert.
- Test-, Entwicklungs- und Produktionsumgebung werden getrennt.
- Übertragungen werden protokolliert und erst nach Benutzerfreigabe ausgelöst.
- Die Anwendung soll Datenminimierung, Export und Löschung unterstützen.

## Webseite und technische Dokumentation

Das öffentliche Repository dokumentiert Produktumfang, Architektur, Sicherheitskonzept und Entwicklungsfortschritt:

https://github.com/start0036/TaxBridge-ELSTER

Das Repository ist ein Entwicklungsnachweis und keine Behauptung, bereits als ELSTER-Produkt gelistet oder freigegeben zu sein.

## Aktuelle Einschränkung

Die Registrierung als Entwickler wird als Antrag auf Prüfung verstanden. Der Zugang zum Entwicklerbereich und die weitere Nutzung der offiziellen Komponenten hängen von der Prüfung und den jeweils geltenden ELSTER-Bedingungen ab.
