__Import Verzeichnisse von Verarbeitungstätigkeiten:__

Es ist wichtig, dass die Import Dateien vor dem Import korrekt signiert wurden. Ohne Signatur funktioniert der Import nicht.
```
{
  "table": "VVT",
  "signature": "empty",
  "author": "Andreas Holzmann - H2 invent",
  "uid": "Unique ID for the import",
  "amount": "number of imports",
  "entry": [
    {
      "nummer": null
      "name": "Name der Verarbeitung",
      "grundlage": [
        "§ 99 BetrVG",
        "Art. 88 Abs. 1",
        "Gesetzliche Verpflichtung: Art. 6 Abs. c) EU-DSGVO"
      ],
      "zweck": "Das ist der Zweck der Verarbeitung",
      "personen": [
        "Besucher/Gäste",
        "Abonnenten"
      ],
      "datenCategorie": [
        "Planungsdaten",
        "Videoaufzeichnung"
      ],
      "status": "Erster Import der VVT",
      "risiko": [
        "Irritation",
        "Identitätsdiebstahl"
      ],
      "beurteilungEintritt": "1",
      "beurteilungSchaden": "1",
      "informationspflicht": "Informationen zu diesem VVT",
      "speicherung": "",
      "loeschfrist": "6 Monate",
      "weitergabe": "",
      "hinweisTom": "",
      "dsbKommentar": "",
      "dsfa": "true",
      "dsfaData": {
        "beschreibung": "Beschreibung der DSFA",
        "notwendigkeit": "Notwendigkeit der Verarbeitung",
        "risiko": "Risiko bei der Verarbeitung",
        "abhilfe": "Abhilfe zu Minderung der Risiken",
        "standpunkt": "Standpunkt des BRs",
        "dsbKommentar": "DSB Kommentar",
        "ergebnis": "Allgemeines Ergebnis der DSFA"
      }
    }
  ]
}
```


__Import Verzeichnisse von Auditfragen:__

Es ist wichtig, dass die Import Dateien vor dem Import korrekt signiert wurden. Ohne Signatur funktioniert der Import nicht.
```
{
  "table": "Audit",
  "signature": "empty",
  "author": "Andreas Holzmann - H2 invent",
  "uid": "Unique ID for the import",
  "amount": "number of imports",
  "entry": [
    {
      "nummer": null
      "frage": "Haben Sie einen DSB benannt?",
      "bemerkung": "Bemerkung zur Antwort und zum Status",
      "empfehlung": "Unsere Empfehlung zur Umsetzung der Aufitgrage",
      "ziel": [
        "integrität",
        "vertraulichkeit"
      ],
      "categorie": "Integrität",
      "status": "unbearbeitet"
    },
    {
      "frage": "wie heißt du?",
      "bemerkung": "bemerkung",
      "empfehlung": "meine empfehlung",
      "ziel": [
        "verfügbarkeit",
        "vertraulichkeit"
      ],
      "categorie": "Verfügbarkeit",
      "status": "unbearbeitet"
    },
    {
      "frage": "wie heißt du?",
      "bemerkung": "bemerkung",
      "empfehlung": "meine empfehlung",
      "ziel": [
        "verfügbarkeit",
        "vertraulichkeit"
      ],
      "categorie": "Verfügbarkeit",
      "status": "unbearbeitet"
    },
    {
      "frage": "wie heißt du?",
      "bemerkung": "bemerkung",
      "empfehlung": "meine empfehlung",
      "ziel": [
        "integrität",
        "vertraulichkeit"
      ],
      "categorie": "Integrität",
      "status": "unbearbeitet"
    }
  ]
}
```