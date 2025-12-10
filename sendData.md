basierend auf den aktuellen Tests haben wir einen stabilen Weg ermittelt, um die Fall-Bundles über das Data Sharing Framework (DSF) zu versenden. Nachfolgend die Anleitung und die technischen Voraussetzungen.

# 1. Voraussetzungen

Damit das Referenzieren mehrerer Ressourcen funktioniert, müssen zwingend folgende Versionen installiert sein:

DSF: v1.8.0

DSF Data Transfer Prozess Plugin: Mindestens v1.1.0.1

# 2. Vorgehensweise

Wir nutzen das Referenzieren von Transaction Bundles in einer DocumentReference. Hinweis: Es sollten maximal ca. 100 Bundles pro DocumentReference verlinkt werden. Bei größeren Mengen kann es sonst zu Timeouts beim Abholen der Daten auf der Empfängerseite kommen.

## Schritt 1: Bundles auf dem FHIR-Store ablegen Die einzelnen Bundles (Transaction Bundles) müssen zunächst per PUT oder POST auf den Bundle-Endpunkt geladen werden:

```PUT {{baseurl}}/Bundle/bundle-id``` oder ```POST {{baseurl}}/Bundle/```

## Schritt 2: DocumentReference erstellen Die URLs der hochgeladenen Bundles werden hier im content-Array gesammelt.

 ```json
{
  "resourceType": "DocumentReference",
  "id": "RPP-dr",
  "masterIdentifier": {
    "system": "http://medizininformatik-initiative.de/sid/project-identifier",
    "value": "RPP"
  },
  "status": "current",
  "docStatus": "final",
  "date": "2025-10-29T09:55:00+02:00",
  "author": [
    {
      "type": "Organization",
      "identifier": {
        "system": "http://dsf.dev/sid/organization-identifier",
        "value": "charite.de"
      }
    }
  ],
  "content": [
    { "attachment": { "contentType": "application/fhir+json","url": "Bundle/bundle-rpp-1" }},
    { "attachment": { "contentType": "application/fhir+json","url": "Bundle/bundle-rpp-2" }},
    // ... hier weitere Bundles referenzieren (max ca. 100) ...
    { "attachment": { "contentType": "application/fhir+json","url": "Bundle/bundle-rpp-100" }}
  ]
}
 ```
## Schritt 3: Prozess starten (Task Ressource)
Zum Starten des Versands wird die folgende Task-Ressource benötigt. Wichtig: Der ```project-identifier``` muss mit dem ```masterIdentifier``` der DocumentReference übereinstimmen ("RPP"). Achten Sie zudem auf den korrekten ```dms-identifier``` der Zielorganisation (z. B. "highmed.org").

 ```json
{
    "resourceType": "Task",
    "meta": {
        "profile": [
            "http://medizininformatik-initiative.de/fhir/StructureDefinition/task-data-send-start|1.1"
        ]
    },
    "instantiatesCanonical": "http://medizininformatik-initiative.de/bpe/Process/dataSend|1.1",
    "status": "requested",
    "intent": "order",
    "authoredOn": "2025-10-16",
    "requester": {
        "type": "Organization",
        "identifier": {
            "system": "http://dsf.dev/sid/organization-identifier",
            "value": "charite.de"
        }
    },
    "restriction": {
        "recipient": [
            {
                "type": "Organization",
                "identifier": {
                    "system": "http://dsf.dev/sid/organization-identifier",
                    "value": "charite.de"
                }
            }
        ]
    },
    "input": [
        {
            "type": {
                "coding": [
                    { "system": "http://dsf.dev/fhir/CodeSystem/bpmn-message", "code": "message-name" }
                ]
            },
            "valueString": "dataSendStart"
        },
        {
            "type": {
                "coding": [
                    { "system": "http://medizininformatik-initiative.de/fhir/CodeSystem/data-transfer", "code": "dms-identifier" }
                ]
            },
            "valueReference": {
                "type": "Organization",
                "identifier": {
                    "system": "http://dsf.dev/sid/organization-identifier",
                    "value": "highmed.org"
                }
            }
        },
        {
            "type": {
                "coding": [
                    { "system": "http://medizininformatik-initiative.de/fhir/CodeSystem/data-transfer", "code": "project-identifier" }
                ]
            },
            "valueIdentifier": {
                "system": "http://medizininformatik-initiative.de/sid/project-identifier",
                "value": "RPP"
            }
        }
    ]
}
 ```
