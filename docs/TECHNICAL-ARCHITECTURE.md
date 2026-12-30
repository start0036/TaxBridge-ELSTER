# Technische Architektur

## Komponenten

### Internes Datenmodell

Ein versioniertes internes Modell repräsentiert Unternehmen, Steuerzeiträume, Geschäftsvorgänge, Rechnungen, steuerliche Klassifizierungen und Übermittlungsentwürfe.

### Formularregister

Das Formularregister soll enthalten:

- Formular- und Datentypkennungen;
- Steuerjahr und Version;
- Feldkennungen;
- Bezeichnungen und Beschreibungen;
- Datentypen und zulässige Werte;
- Bedingungen für Pflichtfelder;
- Beziehungen zu anderen Feldern;
- Quellen- und Versionsangaben.

### Prüfungsengine

Die Prüfung wird in drei Ebenen getrennt:

1. technische Typ- und Formatprüfung;
2. deterministische Geschäfts-, Summen- und Abhängigkeitsregeln;
3. offizielle ERiC-Prüfung nach Verfügbarkeit der offiziellen Komponente.

Jedes Ergebnis enthält mindestens Feldkennung, Schweregrad, verständliche Erklärung und Regelquelle.

### XML-Abbildung

Die Abbildung transformiert das interne Modell in eine versionsbezogene XML-Struktur. Dadurch kann ein neues Steuerjahr ergänzt werden, ohne die Benutzeroberfläche vollständig neu zu entwickeln.

### Grenze zur ERiC-Komponente

Nur ein klar abgegrenzter Adapter darf ERiC aufrufen. Dieser Adapter soll:

- einen geprüften internen Datensatz erhalten;
- Datentyp und Version auswählen;
- die offizielle Übertragungsstruktur erzeugen;
- offizielle Prüfungsfunktionen aufrufen;
- strukturierte Fehler und Hinweise zurückgeben;
- erst nach ausdrücklicher Freigabe übermitteln;
- offizielles Ergebnis und Protokoll speichern.

## Lokale Entwicklung

Der erste Prototyp soll mit folgenden Mitteln lauffähig sein:

- synthetische Testdaten;
- simuliertem ERiC-Adapter;
- deterministischen Tests;
- lokaler Prüfung ohne Netzwerkverbindung;
- keinen Produktionszugangsdaten.

Damit kann die Produktlogik entwickelt werden, bevor offizielle Entwicklerressourcen verfügbar sind.

## Versionsverwaltung

Steuerregeln und XML-Schemata werden versioniert. Jede Veröffentlichung muss mindestens ausweisen:

- unterstütztes Steuerjahr;
- unterstützten Datentyp;
- Schemaversion;
- Version der Prüfungsregeln;
- Version der Feldabbildung;
- Version der Testdaten.

Ein bereits angelegter Übermittlungsentwurf darf sich durch ein späteres Versionsupdate nicht unbemerkt in seiner Bedeutung ändern.
