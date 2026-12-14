# Bundle de Exemplo do Registro de Atendimento Clínico (RAC) - Modalidade de Teleconsulta - Guia de Implementação do Registro de Atendimento Clínico (RAC) da RNDS v1.0.0

## Exemplo Bundle: Bundle de Exemplo do Registro de Atendimento Clínico (RAC) - Modalidade de Teleconsulta



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "bundle-example-rac-tc",
  "meta" : {
    "lastUpdated" : "2022-05-09T18:11:18.946402Z"
  },
  "identifier" : {
    "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-1",
    "value" : "4629213170263-312915-F461111112-IF46111112M312915.EUT-82313"
  },
  "type" : "document",
  "timestamp" : "2022-05-09T18:11:19.005486Z",
  "entry" : [{
    "fullUrl" : "urn:uuid:c00ecc54-c916-4742-b1bf-1e4f3f923ec2",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "c00ecc54-c916-4742-b1bf-1e4f3f923ec2",
      "meta" : {
        "lastUpdated" : "2022-05-09T17:28:34.132629Z",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRRegistroAtendimentoClinico"]
      },
      "status" : "final",
      "type" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoDocumento",
          "code" : "RAC"
        }]
      },
      "category" : [{
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRModalidadeAssistencial",
          "code" : "04"
        }]
      }],
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "819217217061851"
        }
      },
      "date" : "2022-05-09",
      "author" : [{
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "3191384"
        }
      }],
      "title" : "Registro de Atendimento Clínico",
      "section" : [{
        "entry" : [{
          "reference" : "urn:uuid:7db94a69-d121-4e3a-b1c5-3b29ebae2d33"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:06c738c6-b2f4-4033-bc86-04a5dadd8c20"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:678e0a9b-78a7-4a76-a2a5-44c909946959"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:d1680430-c75a-47e4-9100-d3143c91d9e2"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:af912e91-3dcd-43ff-95ef-b7714d485984"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:3b67927b-ef7a-4200-adba-b97079af4838"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:0fd5906a-8ddc-415a-8089-77f3ff8b791f"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:59340d9a-db48-4c03-9249-b96e4ddc9720"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:2a679e81-a31a-40fd-b56a-621f2b41bc85"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:25870525-85b0-47a5-bfab-e966e1cb647f"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:a6dc327a-c758-478c-a0fc-e2ef7257d494"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:a6580f9e-8e31-435b-a822-42b97021ef39"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:c5514b37-a6db-4bea-8b90-7b2bf96b151a"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:c4b4db11-1e3d-42fb-95c6-413688979aa2"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:98d75d94-1fd2-47cf-8486-d4cbd9cbaccb"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:a3231380-8c09-4caf-a441-c62c0706459c"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:23b1cb0b-2aaa-437b-b4c0-68d444abff75"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:74b56c5d-ab2e-42a3-b5ec-e4fc61273f0f"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:7db94a69-d121-4e3a-b1c5-3b29ebae2d33",
    "resource" : {
      "resourceType" : "Encounter",
      "id" : "7db94a69-d121-4e3a-b1c5-3b29ebae2d33",
      "meta" : {
        "lastUpdated" : "2022-05-09T17:31:16.551205Z",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRContatoAssistencial-1.0"]
      },
      "status" : "finished",
      "class" : {
        "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRModalidadeAssistencial",
        "code" : "04"
      },
      "type" : [{
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRModalidadeTelessaude",
          "code" : "teleconsulta"
        }]
      }],
      "priority" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCaraterAtendimento",
          "code" : "01"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "819217217061851"
        }
      },
      "participant" : [{
        "extension" : [{
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BROcupacao-1.0",
          "valueCodeableConcept" : {
            "coding" : [{
              "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
              "code" : "223505"
            }]
          }
        },
        {
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIdentificacaoEquipe-1.0",
          "valueInteger" : 2
        }],
        "type" : [{
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRResponsabilidadeParticipante",
            "code" : "solicitante"
          }]
        }],
        "individual" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRLotacaoProfissional-1.0",
            "value" : "815113499149874-3191384"
          }
        }
      }],
      "period" : {
        "start" : "2022-04-09",
        "end" : "2022-05-09"
      },
      "reasonReference" : [{
        "reference" : "urn:uuid:e2fc3d3b-d6b8-4d21-a1a5-4110b6e6a3e6"
      }],
      "diagnosis" : [{
        "condition" : {
          "reference" : "urn:uuid:06c738c6-b2f4-4033-bc86-04a5dadd8c20"
        },
        "use" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRPapelProblemaDiagnostico",
            "code" : "NAD"
          }]
        },
        "rank" : 1
      },
      {
        "condition" : {
          "extension" : [{
            "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRFinanciamento-1.0",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRFinanciamento",
                "code" : "01"
              }]
            }
          }],
          "reference" : "urn:uuid:678e0a9b-78a7-4a76-a2a5-44c909946959"
        }
      }],
      "hospitalization" : {
        "extension" : [{
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BROutrasInformacoes",
          "valueAnnotation" : {
            "time" : "2022-05-09",
            "text" : "Paciente se queixando da presença de sangue na saliva."
          }
        }],
        "admitSource" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRProcedencia",
            "code" : "99"
          }]
        },
        "dischargeDisposition" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRMotivoDesfecho",
            "code" : "06"
          }]
        }
      },
      "location" : [{
        "location" : {
          "reference" : "urn:uuid:d56d2712-b9b7-412f-a7f0-21c8249518a3"
        }
      }],
      "serviceProvider" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "162338254590005"
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:06c738c6-b2f4-4033-bc86-04a5dadd8c20",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "06c738c6-b2f4-4033-bc86-04a5dadd8c20",
      "meta" : {
        "lastUpdated" : "2022-05-09T17:37:55.000322Z",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProblemaDiagnostico"]
      },
      "clinicalStatus" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/condition-clinical",
          "code" : "active"
        }]
      },
      "category" : [{
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/condition-category",
          "code" : "encounter-diagnosis"
        }]
      }],
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCID10",
          "code" : "I859"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "819217217061851"
        }
      },
      "note" : [{
        "text" : "Varizes esofagianas sem sangramento."
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:678e0a9b-78a7-4a76-a2a5-44c909946959",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "678e0a9b-78a7-4a76-a2a5-44c909946959",
      "meta" : {
        "lastUpdated" : "2022-05-09T17:39:08.701859Z",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProcedimentoRealizado-1.0"]
      },
      "extension" : [{
        "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRQuantidade-1.0",
        "valuePositiveInt" : 23
      }],
      "identifier" : [{
        "type" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoIdentificador",
            "code" : "AUTH"
          }]
        },
        "value" : "462921313170263"
      }],
      "status" : "completed",
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTabelaSUS",
          "code" : "0301010048"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "819217217061851"
        }
      },
      "performedDateTime" : "2022-05-09",
      "performer" : [{
        "extension" : [{
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIdentificacaoEquipe-1.0",
          "valueInteger" : 2
        }],
        "function" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCBO",
            "code" : "223605"
          }]
        },
        "actor" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRLotacaoProfissional-1.0",
            "value" : "815113499149874-3191384"
          }
        },
        "onBehalfOf" : {
          "identifier" : {
            "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
            "value" : "162338254590005"
          }
        }
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:e2fc3d3b-d6b8-4d21-a1a5-4110b6e6a3e6",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "e2fc3d3b-d6b8-4d21-a1a5-4110b6e6a3e6",
      "meta" : {
        "lastUpdated" : "2022-05-09T17:37:55.000322Z",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRObservacaoDescritiva-1.0"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "https://loinc.org/",
          "code" : "48767-8"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "819217217061851"
        }
      },
      "issued" : "2022-05-09T17:39:08.701859Z",
      "valueString" : "Varizes esofagianas sem sangramento."
    }
  },
  {
    "fullUrl" : "urn:uuid:d56d2712-b9b7-412f-a7f0-21c8249518a3",
    "resource" : {
      "resourceType" : "Location",
      "id" : "d56d2712-b9b7-412f-a7f0-21c8249518a3",
      "meta" : {
        "lastUpdated" : "2022-05-09T17:37:55.000322Z",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRLocalAtendimento-1.0"]
      },
      "status" : "active",
      "name" : "Estabelecimento de saúde",
      "mode" : "kind"
    }
  },
  {
    "fullUrl" : "urn:uuid:d1680430-c75a-47e4-9100-d3143c91d9e2",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "d1680430-c75a-47e4-9100-d3143c91d9e2",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "extension" : [{
        "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BROrigemMedida",
        "valueCodeableConcept" : {
          "coding" : [{
            "system" : "http://loinc.org",
            "code" : "3137-7"
          }]
        }
      }],
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "https://loinc.org/",
          "code" : "29463-7"
        }]
      },
      "valueQuantity" : {
        "value" : 1.83,
        "system" : "https://www.hl7.org/fhir/valueset-ucum-common.html",
        "code" : "m"
      },
      "method" : {
        "coding" : [{
          "system" : "http://loinc.org",
          "code" : "LA11870-5"
        }]
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:af912e91-3dcd-43ff-95ef-b7714d485984",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "af912e91-3dcd-43ff-95ef-b7714d485984",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "https://loinc.org/",
          "code" : "8280-0"
        }]
      },
      "valueQuantity" : {
        "value" : 135.5,
        "system" : "https://www.hl7.org/fhir/valueset-ucum-common.html",
        "code" : "cm"
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:3b67927b-ef7a-4200-adba-b97079af4838",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "3b67927b-ef7a-4200-adba-b97079af4838",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "https://loinc.org/",
          "code" : "8665-2"
        }]
      },
      "valueDateTime" : "2022-05-23"
    }
  },
  {
    "fullUrl" : "urn:uuid:0fd5906a-8ddc-415a-8089-77f3ff8b791f",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "0fd5906a-8ddc-415a-8089-77f3ff8b791f",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "https://loinc.org/",
          "code" : "56832-9"
        }]
      },
      "effectiveTiming" : {
        "code" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRFrequenciaUsoSubstancia",
            "code" : "uma-ou-duas"
          }]
        }
      },
      "valueCodeableConcept" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoSubstanciaUso",
          "code" : "alcool"
        }]
      },
      "note" : [{
        "text" : "Uso ocasional de cannabis."
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:59340d9a-db48-4c03-9249-b96e4ddc9720",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "59340d9a-db48-4c03-9249-b96e4ddc9720",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "https://loinc.org/",
          "code" : "11885-1"
        }]
      },
      "valueQuantity" : {
        "value" : 3.5,
        "system" : "https://www.hl7.org/fhir/valueset-ucum-common.html",
        "code" : "wk"
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:2a679e81-a31a-40fd-b56a-621f2b41bc85",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "2a679e81-a31a-40fd-b56a-621f2b41bc85",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "https://loinc.org/",
          "code" : "9843-4"
        }]
      },
      "valueQuantity" : {
        "value" : 45.5,
        "system" : "https://www.hl7.org/fhir/valueset-ucum-common.html",
        "code" : "cm"
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:25870525-85b0-47a5-bfab-e966e1cb647f",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "25870525-85b0-47a5-bfab-e966e1cb647f",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "extension" : [{
        "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BROrigemMedida",
        "valueCodeableConcept" : {
          "coding" : [{
            "system" : "http://loinc.org",
            "code" : "3138-5"
          }]
        }
      },
      {
        "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRRoupasUsadasMedicao",
        "valueCodeableConcept" : {
          "coding" : [{
            "system" : "http://loinc.org",
            "code" : "LA11873-9"
          }]
        }
      }],
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "https://loinc.org/",
          "code" : "29463-7"
        }]
      },
      "valueQuantity" : {
        "value" : 88.15,
        "system" : "https://www.hl7.org/fhir/valueset-ucum-common.html",
        "code" : "kg"
      },
      "method" : {
        "coding" : [{
          "system" : "http://loinc.org",
          "code" : "LA11870-5"
        }]
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:a6dc327a-c758-478c-a0fc-e2ef7257d494",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "a6dc327a-c758-478c-a0fc-e2ef7257d494",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "https://loinc.org/",
          "code" : "8480-6"
        }]
      },
      "valueQuantity" : {
        "value" : 0.15,
        "system" : "https://www.hl7.org/fhir/valueset-ucum-common.html",
        "code" : "mm[Hg]"
      },
      "bodySite" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRLocalAfericao",
          "code" : "6"
        }]
      },
      "method" : {
        "coding" : [{
          "system" : "http://loinc.org",
          "code" : "LA11868-9"
        }]
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:a6580f9e-8e31-435b-a822-42b97021ef39",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "a6580f9e-8e31-435b-a822-42b97021ef39",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "https://loinc.org/",
          "code" : "11612-9"
        }]
      },
      "valueQuantity" : {
        "value" : 1
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:c5514b37-a6db-4bea-8b90-7b2bf96b151a",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "c5514b37-a6db-4bea-8b90-7b2bf96b151a",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "https://loinc.org/",
          "code" : "11996-6"
        }]
      },
      "valueQuantity" : {
        "value" : 2
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:c4b4db11-1e3d-42fb-95c6-413688979aa2",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "c4b4db11-1e3d-42fb-95c6-413688979aa2",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "https://loinc.org/",
          "code" : "11996-6"
        }]
      },
      "valueCodeableConcept" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoAleitamentoMaterno",
          "code" : "predominante"
        }]
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:98d75d94-1fd2-47cf-8486-d4cbd9cbaccb",
    "resource" : {
      "resourceType" : "AllergyIntolerance",
      "id" : "98d75d94-1fd2-47cf-8486-d4cbd9cbaccb",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRAlergiaReacaoAdversa-1.0"]
      },
      "clinicalStatus" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/allergyintolerance-clinical",
          "code" : "active"
        }]
      },
      "verificationStatus" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/allergyintolerance-verification",
          "code" : "confirmed"
        }]
      },
      "category" : ["food"],
      "criticality" : "low",
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRImunobiologico",
          "code" : "2"
        }],
        "text" : "SAT"
      },
      "patient" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "819217217061851"
        }
      },
      "onsetDateTime" : "2022-06-01",
      "note" : [{
        "text" : "Soro antitetânico"
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:a3231380-8c09-4caf-a441-c62c0706459c",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "a3231380-8c09-4caf-a441-c62c0706459c",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRRegistroPrescricaoMedicamento"]
      },
      "status" : "final",
      "type" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoDocumento",
          "code" : "RPM"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "819217217061851"
        }
      },
      "date" : "2022-03-04T14:59:51-03:00",
      "author" : [{
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "3191384"
        }
      }],
      "title" : "Registro de Prescrição de Medicamento",
      "section" : [{
        "entry" : [{
          "reference" : "urn:uuid:d55e0b57-6764-43f4-b405-9ea170b4a36d"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:d55e0b57-6764-43f4-b405-9ea170b4a36d",
    "resource" : {
      "resourceType" : "MedicationRequest",
      "id" : "d55e0b57-6764-43f4-b405-9ea170b4a36d",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRPrescricaoMedicamento"]
      },
      "status" : "completed",
      "intent" : "order",
      "medicationReference" : {
        "reference" : "urn:uuid:08a36392-efd8-4850-9df7-8c632d58ac82"
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "819217217061851"
        }
      },
      "authoredOn" : "2022-03-04",
      "requester" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BREstabelecimentoSaude-1.0",
          "value" : "3191384"
        }
      },
      "recorder" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRProfissional-1.0",
          "value" : "162338254590005"
        }
      },
      "note" : [{
        "authorString" : "Dr. Getúlio",
        "time" : "2022-03-04",
        "text" : "Medicamento necessário para tratamento da febre devido à gripe."
      }],
      "dosageInstruction" : [{
        "patientInstruction" : "Tomar uma vez ao dia via oral.",
        "timing" : {
          "repeat" : {
            "extension" : [{
              "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRTurno",
              "valueCode" : "3"
            },
            {
              "extension" : [{
                "url" : "periodUnit",
                "valueCode" : "min"
              },
              {
                "url" : "period",
                "valuePositiveInt" : 1
              }],
              "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIntervaloDoses"
            }],
            "count" : 1,
            "countMax" : 10,
            "frequency" : 12
          }
        },
        "asNeededBoolean" : true,
        "route" : {
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRViaAdministracao",
            "code" : "10907"
          }]
        },
        "doseAndRate" : [{
          "type" : {
            "coding" : [{
              "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
              "code" : "13"
            }]
          },
          "doseQuantity" : {
            "value" : 10
          }
        }],
        "maxDosePerAdministration" : {
          "value" : 10
        }
      }],
      "dispenseRequest" : {
        "validityPeriod" : {
          "start" : "2022-02-24",
          "end" : "2022-03-03"
        },
        "quantity" : {
          "value" : 10
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:08a36392-efd8-4850-9df7-8c632d58ac82",
    "resource" : {
      "resourceType" : "Medication",
      "id" : "08a36392-efd8-4850-9df7-8c632d58ac82",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedicamento"]
      },
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRObmCATMAT",
          "code" : "BR0352317"
        }],
        "text" : "Terminologia segundo CATMAT"
      },
      "form" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRUnidadeMedida",
          "code" : "2"
        }]
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:23b1cb0b-2aaa-437b-b4c0-68d444abff75",
    "resource" : {
      "resourceType" : "CarePlan",
      "id" : "23b1cb0b-2aaa-437b-b4c0-68d444abff75",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRPlanoCuidados-1.0"]
      },
      "status" : "active",
      "intent" : "plan",
      "description" : "Repouso pós-medicação intramuscular",
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "819217217061851"
        }
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:74b56c5d-ab2e-42a3-b5ec-e4fc61273f0f",
    "resource" : {
      "resourceType" : "CarePlan",
      "id" : "74b56c5d-ab2e-42a3-b5ec-e4fc61273f0f",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRAtestado"]
      },
      "status" : "active",
      "intent" : "plan",
      "category" : [{
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRTipoDocumento",
          "code" : "ATM"
        }]
      }],
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "819217217061851"
        }
      },
      "addresses" : [{
        "reference" : "urn:uuid:3e4c9a13-9c67-4417-a4aa-47229d7220ae"
      }],
      "activity" : [{
        "detail" : {
          "status" : "unknown",
          "scheduledTiming" : {
            "event" : ["2022-07-25T18:11:19.005486Z"],
            "repeat" : {
              "count" : 1
            }
          },
          "description" : "Nada digno de nota."
        }
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:3e4c9a13-9c67-4417-a4aa-47229d7220ae",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "3e4c9a13-9c67-4417-a4aa-47229d7220ae",
      "meta" : {
        "lastUpdated" : "2022-05-09T17:37:55.000322Z",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRCID10Avaliado-1.0"]
      },
      "clinicalStatus" : {
        "coding" : [{
          "system" : "http://terminology.hl7.org/CodeSystem/condition-clinical",
          "code" : "active"
        }]
      },
      "category" : [{
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCategoriaDiagnostico",
          "code" : "01"
        }]
      }],
      "code" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCID10",
          "code" : "I859"
        }]
      },
      "subject" : {
        "identifier" : {
          "system" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuo-1.0",
          "value" : "819217217061851"
        }
      },
      "note" : [{
        "text" : "Varizes esofagianas sem sangramento."
      }]
    }
  }]
}

```
