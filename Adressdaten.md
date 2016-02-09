Diese Seite beschreibt das Format der Rohdaten, die in verschiedenen Bereichen der App verwendet werden (Ärzte, Orte, ÖPNV, usw.). Alle in Großbuchstaben angegebenen Datenfelder sind abhängig vom jeweiligen Einsatzort der App (siehe 'Kategorien und Ortschaften' in diesem Wiki). Weiterhin sind **ALLE** Datenfelder wie _id, title, etc._ Pflichtfelder und dürfen nicht _leer/null_ sein.

## Orte
### places.json

Die innerhalb der App verwendeten Adressdaten für **Orte** liegen ebenfalls im **JSON-Format** vor und sind folgendermaßen strukturiert:

    {
      "NAME_DER_STADT_ODER_ORTSCHAFT": {
        "ID_DER_KATEGORIE": [
          {
            "id": "1",
            "title": "Alsfelder Tafel e.V.",
            "address": "Georg-Dietrich-Bücking Straße 20",
            "logo": "tafel",
            "free": 0,
            "postal": "36304",
            "city": "Alsfeld"
          },
          {
             NEUER DATENSATZ
          }
        ]
      }
    }

