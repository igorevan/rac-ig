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
    "fullUrl" : "urn:uuid:transient-0",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "transient-0",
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
          "reference" : "urn:uuid:transient-1"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-2"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-3"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-6"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-7"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-8"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-9"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-10"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-11"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-12"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-13"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-14"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-15"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-16"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-17"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-18"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-21"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:transient-22"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:transient-1",
    "resource" : {
      "resourceType" : "Encounter",
      "id" : "transient-1",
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
        "reference" : "urn:uuid:transient-4"
      }],
      "diagnosis" : [{
        "condition" : {
          "reference" : "urn:uuid:transient-2"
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
          "reference" : "urn:uuid:transient-3"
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
          "reference" : "urn:uuid:transient-5"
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
    "fullUrl" : "urn:uuid:transient-2",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "transient-2",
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
    "fullUrl" : "urn:uuid:transient-3",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "transient-3",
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
    "fullUrl" : "urn:uuid:transient-4",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "transient-4",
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
    "fullUrl" : "urn:uuid:transient-5",
    "resource" : {
      "resourceType" : "Location",
      "id" : "transient-5",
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
    "fullUrl" : "urn:uuid:transient-6",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "transient-6",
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
    "fullUrl" : "urn:uuid:transient-7",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "transient-7",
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
    "fullUrl" : "urn:uuid:transient-8",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "transient-8",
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
    "fullUrl" : "urn:uuid:transient-9",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "transient-9",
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
    "fullUrl" : "urn:uuid:transient-10",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "transient-10",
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
    "fullUrl" : "urn:uuid:transient-11",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "transient-11",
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
    "fullUrl" : "urn:uuid:transient-12",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "transient-12",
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
    "fullUrl" : "urn:uuid:transient-13",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "transient-13",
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
    "fullUrl" : "urn:uuid:transient-14",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "transient-14",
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
    "fullUrl" : "urn:uuid:transient-15",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "transient-15",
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
    "fullUrl" : "urn:uuid:transient-16",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "transient-16",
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
    "fullUrl" : "urn:uuid:transient-17",
    "resource" : {
      "resourceType" : "AllergyIntolerance",
      "id" : "transient-17",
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
    "fullUrl" : "urn:uuid:transient-18",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "transient-18",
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
          "reference" : "urn:uuid:transient-19"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:transient-19",
    "resource" : {
      "resourceType" : "MedicationRequest",
      "id" : "transient-19",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRPrescricaoMedicamento"]
      },
      "status" : "completed",
      "intent" : "order",
      "medicationReference" : {
        "reference" : "urn:uuid:transient-20"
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
    "fullUrl" : "urn:uuid:transient-20",
    "resource" : {
      "resourceType" : "Medication",
      "id" : "transient-20",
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
    "fullUrl" : "urn:uuid:transient-21",
    "resource" : {
      "resourceType" : "CarePlan",
      "id" : "transient-21",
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
    "fullUrl" : "urn:uuid:transient-22",
    "resource" : {
      "resourceType" : "CarePlan",
      "id" : "transient-22",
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
        "reference" : "urn:uuid:transient-23"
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
    "fullUrl" : "urn:uuid:transient-23",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "transient-23",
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
