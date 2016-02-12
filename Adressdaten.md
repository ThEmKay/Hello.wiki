Diese Seite beschreibt das Format der Rohdaten, die in verschiedenen Bereichen der App verwendet werden (Ärzte, Orte, ÖPNV, usw.). Alle in Großbuchstaben angegebenen Datenfelder sind abhängig vom jeweiligen Einsatzort der App (siehe 'Kategorien und Ortschaften' in diesem Wiki). Weiterhin sind **ALLE** Datenfelder wie _id, title, etc._ Pflichtfelder und dürfen nicht _leer/null_ sein.

## Orte
### doctors.json

Die innerhalb der App verwendeten Adressdaten für **Ärzte** liegen im **JSON-Format** vor und sind folgendermaßen strukturiert:

    {
      "NAME DER STADT ODER ORTSCHAFT": [
        {
          "id":"1",
          "title":"Jochen Müller",
          "address":"Alicestaße 17",
          "postal":"36304",
          "location":"Alsfeld",
          "phone":"(06631) 53 59",
          "geo": [50.7507624, 9.265958],
          "openhours":["08:00 - 12:00 & 17:30 - 18:30", "08:00 - 12:00", "-", "08:00 - 12:00 & 17:30 - 18:30", "08:00 - 12:00"],
          "languages":["uk", "ru", "fr"]
        },
        {
          NEUER DATENSATZ
        }
      ],
      "NEUER NAME EINER STADT ODER ORTSCHAFT": [
        {
          DATENSATZ
        }
      ]
    }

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
            "city": "Alsfeld",
            "geo": [50.7507624, 9.265958],
          },
          {
             NEUER DATENSATZ
          }
        ]
      }
    }

