# Konzept der lokalen UStVA-Vorprüfung

## Ziel

Die Anwendung soll Daten für die Umsatzsteuer-Voranmeldung lokal erfassen und vorprüfen können, ohne Daten an die Finanzverwaltung zu übermitteln.

## Prüfungsebenen

### Ebene 1: technische Strukturprüfung

- Struktur des internen Objekts oder XML-Dokuments;
- Datentypen;
- Datums- und Zahlenformate;
- Pflichtknoten;
- zulässige Werte;
- Versionskompatibilität.

### Ebene 2: fachliche Konsistenzprüfung

- rechnerische Konsistenz;
- Umsatzsteuersatz und Steuerbetrag;
- Bedingungen für Pflichtfelder;
- sich gegenseitig ausschließende Felder;
- abhängige Felder;
- Zeitraum- und Korrekturlogik;
- Hinweise bei widersprüchlichen Angaben.

### Ebene 3: offizielle Prüfung

Nach Erhalt des offiziellen ERiC-Zugangs wird der erzeugte Datensatz zusätzlich über den offiziellen Adapter geprüft. Diese offizielle Prüfung ist von der lokalen Vorprüfung getrennt.

## Geplanter Benutzerablauf

1. Der Benutzer gibt Daten ein oder importiert Geschäftsvorgänge.
2. TaxBridge ordnet die Vorgänge steuerlichen Kategorien zu.
3. Die Anwendung bildet die Daten auf das UStVA-Modell ab.
4. Die lokale Vorprüfung startet sofort.
5. Fehler und Warnungen werden mit Feldbezug und Erklärung angezeigt.
6. Der Benutzer korrigiert den Entwurf.
7. Der Entwurf kann beliebig oft erneut geprüft werden.
8. Die Übermittlung ist eine getrennte, ausdrücklich auszulösende Aktion.

## Synthetisches Beispiel

```json
{
  "gueltig": false,
  "fehler": [
    {
      "feld": "Kz66",
      "schweregrad": "Fehler",
      "meldung": "Der angegebene Betrag stimmt nicht mit dem berechneten Betrag überein."
    }
  ],
  "warnungen": []
}
```

Dieses Beispiel ist vollständig synthetisch und stellt kein offizielles ELSTER-Prüfungsergebnis dar.

## Klare Abgrenzung

Eine vor dem ERiC-Zugang entwickelte lokale Prüfung ist eine Vorprüfung. Sie darf nicht als offizielle ELSTER-Prüfung bezeichnet werden. Nach der offiziellen Integration ist das Ergebnis der offiziellen Komponente für die abschließende technische Prüfung maßgeblich.
