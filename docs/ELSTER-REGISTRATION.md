# Erklärung zur ELSTER-Entwicklerregistrierung

## Produktbeschreibung

TaxBridge ELSTER ist eine geplante deutsche Steuersoftware für Freiberufler, Einzelunternehmen, kleine und mittlere Unternehmen sowie professionelle Buchhaltungs- und Steuerdienstleister.

Das Produkt soll Unternehmens- und Buchhaltungsdaten strukturiert erfassen, auf deutsche Steuerformulare abbilden, fachlich plausibilisieren und – nach erfolgreicher Registrierung und technischer Freigabe – über die offiziellen ELSTER-/ERiC-Komponenten verarbeiten.

## Zweck der Registrierung

Für die Entwicklung werden die offiziellen Entwicklerunterlagen und Testmöglichkeiten benötigt. Die Anwendung soll insbesondere Datenmodelle, XML-Schemata, Feldzuordnungen, Jahresversionen und Plausibilitätsregeln in eine eigene, benutzerfreundliche Daten- und Prüfungsarchitektur integrieren.

Der erste konkrete Anwendungsfall ist die Umsatzsteuer-Voranmeldung. Weitere Anwendungsfälle sollen schrittweise folgen:

- Einnahmenüberschussrechnung;
- einkommensteuerbezogene Prozesse;
- Gewerbesteuer;
- Körperschaftsteuer;
- Lohnsteuer- und Lohnabrechnungsprozesse;
- professionelle Mehrmandanten- und Kanzleifunktionen.

## Aktueller Entwicklungsstand

Das Projekt befindet sich in der aktiven Produkt- und Architekturentwicklung. Bereits festgelegt sind:

- Produktvision und Zielgruppen;
- ein UStVA-zentrierter erster Funktionsumfang;
- eine von ERiC getrennte Systemarchitektur;
- ein Versions- und Sicherheitskonzept;
- lokale Vorprüfung und XML-Abbildung als Entwicklungsziele;
- eine klare technische Grenze zwischen eigener Anwendung und offizieller ERiC-Komponente.

Nach Erhalt des Entwicklerzugangs sollen ausschließlich die offiziellen ERiC-Unterlagen und vorgesehenen Testmöglichkeiten verwendet werden. Die Integration erfolgt nicht durch Reverse Engineering.

## Geplante Nutzung der offiziellen Komponenten

Die offizielle ERiC-Komponente soll nur für die vorgesehenen technischen Aufgaben verwendet werden:

1. Erstellung des offiziellen XML-Datensatzes aus dem internen TaxBridge-Datenmodell;
2. Schema- und Plausibilitätsprüfung;
3. verständliche Anzeige von Fehlern und Hinweisen;
4. Übermittlung erst nach ausdrücklicher Benutzerbestätigung;
5. Speicherung des offiziellen Ergebnisses und Übertragungsprotokolls.

Benutzeroberfläche, internes Datenmodell, Erklärungen, Prüfworkflow und Protokollfunktionen werden von TaxBridge entwickelt.

## Datenschutz und Sicherheit

- Im öffentlichen Repository werden keine echten Steuerdaten gespeichert.
- Entwicklung und Tests verwenden ausschließlich synthetische Daten.
- ELSTER-Zertifikate, Passwörter und Zugangsdaten werden nicht im Quellcode gespeichert.
- Entwicklungs-, Test- und Produktionsumgebung werden getrennt.
- Übertragungen werden protokolliert und erst nach Benutzerfreigabe ausgelöst.
- Die Anwendung soll Datenminimierung, Export und Löschung unterstützen.

## Öffentliche Projektdokumentation

Das öffentliche Repository dokumentiert Produktumfang, Architektur, Sicherheitskonzept und Entwicklungsfortschritt:

https://github.com/start0036/TaxBridge-ELSTER

Das Repository dient als nachvollziehbarer Entwicklungsnachweis. Es ist keine Behauptung, bereits als ELSTER-Produkt gelistet oder freigegeben zu sein.

## Verständnis des Antrags

Die Entwicklerregistrierung wird als Antrag auf Prüfung und auf Zugang zu den jeweils vorgesehenen Entwicklerressourcen verstanden. Ein Zugang oder eine spätere Freigabe wird nicht vorweggenommen.
