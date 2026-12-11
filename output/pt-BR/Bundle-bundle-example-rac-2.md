# Bundle de Exemplo do Registro de Atendimento Clínico (RAC) - Paciente Não Identificado - Guia de Implementação do Registro de Atendimento Clínico (RAC) da RNDS v1.0.0

## Exemplo Bundle: Bundle de Exemplo do Registro de Atendimento Clínico (RAC) - Paciente Não Identificado



## Resource Content

```json
{
  "resourceType" : "Bundle",
  "id" : "bundle-example-rac-2",
  "meta" : {
    "lastUpdated" : "2022-05-09T18:11:18.946402Z"
  },
  "identifier" : {
    "system" : "http://www.saude.gov.br/fhir/r4/NamingSystem/BRRNDS-18602",
    "value" : "94641731211"
  },
  "type" : "document",
  "timestamp" : "2022-05-09T18:11:19.005486Z",
  "entry" : [{
    "fullUrl" : "urn:uuid:5df38718-3047-4e95-8a90-413ec48e741a",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "5df38718-3047-4e95-8a90-413ec48e741a",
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
        "extension" : [{
          "extension" : [{
            "url" : "gender",
            "valueCode" : "male"
          },
          {
            "url" : "birthYear",
            "valueDate" : "2000"
          },
          {
            "url" : "reason",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRJustificativaIndividuoNaoIdentificado",
                "code" : "01"
              }]
            }
          }],
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"
        }]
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
          "reference" : "urn:uuid:d12070e4-3461-4fa0-95a6-76fd435cb403"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:2af3c6c9-87ed-4f01-afec-ee8dc7df9951"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:1031de4c-be76-48d3-85de-75274dba036c"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:bd2466a4-18af-4c3b-899c-b6cccc51acff"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:84e657cc-159f-4271-b0a1-38a76e28c624"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:5302c1a3-2190-44aa-a9a2-382d27fe9230"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:8264b367-cce0-4a76-b8d4-f9dcea39ee3d"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:0509d090-3594-4f07-b32c-2a97da6a6fed"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:059208f1-0083-4f81-a472-87b32140b31d"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:98b0e992-9c95-464a-a661-6c42a4bd310c"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:efcce484-7226-435f-8c7c-b1d703079444"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:d78c1159-1473-4bef-9096-5ba98384e950"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:32e99ca6-4e7d-4d56-8f25-612dd1c51a71"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:19011496-44a1-4048-8e1b-558b82b1caf1"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:34fe98d3-e5fc-491e-a125-c90ab2abb83a"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:48e799d2-1087-4461-af34-8ecdd5bce316"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:d2176159-0427-42da-a727-636bbb042d97"
        }]
      },
      {
        "entry" : [{
          "reference" : "urn:uuid:22f0baea-50d7-429b-8767-3b07c9a8120e"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:d12070e4-3461-4fa0-95a6-76fd435cb403",
    "resource" : {
      "resourceType" : "Encounter",
      "id" : "d12070e4-3461-4fa0-95a6-76fd435cb403",
      "meta" : {
        "lastUpdated" : "2022-05-09T17:31:16.551205Z",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRContatoAssistencial-1.0"]
      },
      "status" : "finished",
      "class" : {
        "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRModalidadeAssistencial",
        "code" : "04"
      },
      "priority" : {
        "coding" : [{
          "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRCaraterAtendimento",
          "code" : "01"
        }]
      },
      "subject" : {
        "extension" : [{
          "extension" : [{
            "url" : "gender",
            "valueCode" : "male"
          },
          {
            "url" : "birthYear",
            "valueDate" : "2000"
          },
          {
            "url" : "reason",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRJustificativaIndividuoNaoIdentificado",
                "code" : "01"
              }]
            }
          }],
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"
        }]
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
        "reference" : "urn:uuid:c9f83c17-3081-4233-b1e4-f629c58d6813"
      }],
      "diagnosis" : [{
        "condition" : {
          "reference" : "urn:uuid:2af3c6c9-87ed-4f01-afec-ee8dc7df9951"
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
          "reference" : "urn:uuid:1031de4c-be76-48d3-85de-75274dba036c"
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
          "reference" : "urn:uuid:6f2180c5-32aa-49cf-8b66-b2581465513c"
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
    "fullUrl" : "urn:uuid:2af3c6c9-87ed-4f01-afec-ee8dc7df9951",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "2af3c6c9-87ed-4f01-afec-ee8dc7df9951",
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
        "extension" : [{
          "extension" : [{
            "url" : "gender",
            "valueCode" : "male"
          },
          {
            "url" : "birthYear",
            "valueDate" : "2000"
          },
          {
            "url" : "reason",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRJustificativaIndividuoNaoIdentificado",
                "code" : "01"
              }]
            }
          }],
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"
        }]
      },
      "note" : [{
        "text" : "Varizes esofagianas sem sangramento."
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:1031de4c-be76-48d3-85de-75274dba036c",
    "resource" : {
      "resourceType" : "Procedure",
      "id" : "1031de4c-be76-48d3-85de-75274dba036c",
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
        "extension" : [{
          "extension" : [{
            "url" : "gender",
            "valueCode" : "male"
          },
          {
            "url" : "birthYear",
            "valueDate" : "2000"
          },
          {
            "url" : "reason",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRJustificativaIndividuoNaoIdentificado",
                "code" : "01"
              }]
            }
          }],
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"
        }]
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
    "fullUrl" : "urn:uuid:c9f83c17-3081-4233-b1e4-f629c58d6813",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "c9f83c17-3081-4233-b1e4-f629c58d6813",
      "meta" : {
        "lastUpdated" : "2022-05-09T17:37:55.000322Z",
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRObservacaoDescritiva-1.0"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "http://loinc.org",
          "code" : "48767-8"
        }]
      },
      "subject" : {
        "extension" : [{
          "extension" : [{
            "url" : "gender",
            "valueCode" : "male"
          },
          {
            "url" : "birthYear",
            "valueDate" : "2000"
          },
          {
            "url" : "reason",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRJustificativaIndividuoNaoIdentificado",
                "code" : "01"
              }]
            }
          }],
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"
        }]
      },
      "issued" : "2022-05-09T17:39:08.701859Z",
      "valueString" : "Varizes esofagianas sem sangramento."
    }
  },
  {
    "fullUrl" : "urn:uuid:6f2180c5-32aa-49cf-8b66-b2581465513c",
    "resource" : {
      "resourceType" : "Location",
      "id" : "6f2180c5-32aa-49cf-8b66-b2581465513c",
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
    "fullUrl" : "urn:uuid:bd2466a4-18af-4c3b-899c-b6cccc51acff",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "bd2466a4-18af-4c3b-899c-b6cccc51acff",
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
          "system" : "http://loinc.org",
          "code" : "8302-2"
        }]
      },
      "valueQuantity" : {
        "value" : 1.83,
        "system" : "http://unitsofmeasure.org",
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
    "fullUrl" : "urn:uuid:84e657cc-159f-4271-b0a1-38a76e28c624",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "84e657cc-159f-4271-b0a1-38a76e28c624",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "http://loinc.org",
          "code" : "8280-0"
        }]
      },
      "valueQuantity" : {
        "value" : 135.5,
        "system" : "http://unitsofmeasure.org",
        "code" : "cm"
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:5302c1a3-2190-44aa-a9a2-382d27fe9230",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "5302c1a3-2190-44aa-a9a2-382d27fe9230",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "http://loinc.org",
          "code" : "8665-2"
        }]
      },
      "valueDateTime" : "2022-05-23"
    }
  },
  {
    "fullUrl" : "urn:uuid:8264b367-cce0-4a76-b8d4-f9dcea39ee3d",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "8264b367-cce0-4a76-b8d4-f9dcea39ee3d",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "http://loinc.org",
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
    "fullUrl" : "urn:uuid:0509d090-3594-4f07-b32c-2a97da6a6fed",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "0509d090-3594-4f07-b32c-2a97da6a6fed",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "http://loinc.org",
          "code" : "11885-1"
        }]
      },
      "valueQuantity" : {
        "value" : 3.5,
        "system" : "http://unitsofmeasure.org",
        "code" : "wk"
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:059208f1-0083-4f81-a472-87b32140b31d",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "059208f1-0083-4f81-a472-87b32140b31d",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "http://loinc.org",
          "code" : "9843-4"
        }]
      },
      "valueQuantity" : {
        "value" : 45.5,
        "system" : "http://unitsofmeasure.org",
        "code" : "cm"
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:98b0e992-9c95-464a-a661-6c42a4bd310c",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "98b0e992-9c95-464a-a661-6c42a4bd310c",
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
          "system" : "http://loinc.org",
          "code" : "29463-7"
        }]
      },
      "valueQuantity" : {
        "value" : 88.15,
        "system" : "http://unitsofmeasure.org",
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
    "fullUrl" : "urn:uuid:efcce484-7226-435f-8c7c-b1d703079444",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "efcce484-7226-435f-8c7c-b1d703079444",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "http://loinc.org",
          "code" : "8480-6"
        }]
      },
      "valueQuantity" : {
        "value" : 0.15,
        "system" : "http://unitsofmeasure.org",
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
    "fullUrl" : "urn:uuid:d78c1159-1473-4bef-9096-5ba98384e950",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "d78c1159-1473-4bef-9096-5ba98384e950",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "http://loinc.org",
          "code" : "11612-9"
        }]
      },
      "valueQuantity" : {
        "value" : 1
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:32e99ca6-4e7d-4d56-8f25-612dd1c51a71",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "32e99ca6-4e7d-4d56-8f25-612dd1c51a71",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "http://loinc.org",
          "code" : "11996-6"
        }]
      },
      "valueQuantity" : {
        "value" : 2
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:19011496-44a1-4048-8e1b-558b82b1caf1",
    "resource" : {
      "resourceType" : "Observation",
      "id" : "19011496-44a1-4048-8e1b-558b82b1caf1",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRMedidaObservada"]
      },
      "status" : "final",
      "code" : {
        "coding" : [{
          "system" : "http://loinc.org",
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
    "fullUrl" : "urn:uuid:34fe98d3-e5fc-491e-a125-c90ab2abb83a",
    "resource" : {
      "resourceType" : "AllergyIntolerance",
      "id" : "34fe98d3-e5fc-491e-a125-c90ab2abb83a",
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
        "extension" : [{
          "extension" : [{
            "url" : "gender",
            "valueCode" : "male"
          },
          {
            "url" : "birthYear",
            "valueDate" : "2000"
          },
          {
            "url" : "reason",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRJustificativaIndividuoNaoIdentificado",
                "code" : "01"
              }]
            }
          }],
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"
        }]
      },
      "onsetDateTime" : "2022-06-01",
      "note" : [{
        "text" : "Soro antitetânico"
      }],
      "reaction" : [{
        "manifestation" : [{
          "coding" : [{
            "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRMedDRA",
            "code" : "10037087"
          }]
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:48e799d2-1087-4461-af34-8ecdd5bce316",
    "resource" : {
      "resourceType" : "Composition",
      "id" : "48e799d2-1087-4461-af34-8ecdd5bce316",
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
        "extension" : [{
          "extension" : [{
            "url" : "gender",
            "valueCode" : "male"
          },
          {
            "url" : "birthYear",
            "valueDate" : "2000"
          },
          {
            "url" : "reason",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRJustificativaIndividuoNaoIdentificado",
                "code" : "01"
              }]
            }
          }],
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"
        }]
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
          "reference" : "urn:uuid:6d607d4c-18f4-4647-be8c-d3b40e1659bb"
        }]
      }]
    }
  },
  {
    "fullUrl" : "urn:uuid:6d607d4c-18f4-4647-be8c-d3b40e1659bb",
    "resource" : {
      "resourceType" : "MedicationRequest",
      "id" : "6d607d4c-18f4-4647-be8c-d3b40e1659bb",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRPrescricaoMedicamento"]
      },
      "status" : "completed",
      "intent" : "order",
      "medicationReference" : {
        "reference" : "urn:uuid:8bea4fe3-0769-4318-b5a8-7d3a8c6f04bd"
      },
      "subject" : {
        "extension" : [{
          "extension" : [{
            "url" : "gender",
            "valueCode" : "male"
          },
          {
            "url" : "birthYear",
            "valueDate" : "2000"
          },
          {
            "url" : "reason",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRJustificativaIndividuoNaoIdentificado",
                "code" : "01"
              }]
            }
          }],
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"
        }]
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
    "fullUrl" : "urn:uuid:8bea4fe3-0769-4318-b5a8-7d3a8c6f04bd",
    "resource" : {
      "resourceType" : "Medication",
      "id" : "8bea4fe3-0769-4318-b5a8-7d3a8c6f04bd",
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
    "fullUrl" : "urn:uuid:d2176159-0427-42da-a727-636bbb042d97",
    "resource" : {
      "resourceType" : "CarePlan",
      "id" : "d2176159-0427-42da-a727-636bbb042d97",
      "meta" : {
        "profile" : ["http://www.saude.gov.br/fhir/r4/StructureDefinition/BRPlanoCuidados-1.0"]
      },
      "status" : "active",
      "intent" : "plan",
      "description" : "Repouso pós-medicação intramuscular",
      "subject" : {
        "extension" : [{
          "extension" : [{
            "url" : "gender",
            "valueCode" : "male"
          },
          {
            "url" : "birthYear",
            "valueDate" : "2000"
          },
          {
            "url" : "reason",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRJustificativaIndividuoNaoIdentificado",
                "code" : "01"
              }]
            }
          }],
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"
        }]
      }
    }
  },
  {
    "fullUrl" : "urn:uuid:22f0baea-50d7-429b-8767-3b07c9a8120e",
    "resource" : {
      "resourceType" : "CarePlan",
      "id" : "22f0baea-50d7-429b-8767-3b07c9a8120e",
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
        "extension" : [{
          "extension" : [{
            "url" : "gender",
            "valueCode" : "male"
          },
          {
            "url" : "birthYear",
            "valueDate" : "2000"
          },
          {
            "url" : "reason",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRJustificativaIndividuoNaoIdentificado",
                "code" : "01"
              }]
            }
          }],
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"
        }]
      },
      "addresses" : [{
        "reference" : "urn:uuid:6f057e45-34ab-43d6-8fd5-53c1d3aa73b2"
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
    "fullUrl" : "urn:uuid:6f057e45-34ab-43d6-8fd5-53c1d3aa73b2",
    "resource" : {
      "resourceType" : "Condition",
      "id" : "6f057e45-34ab-43d6-8fd5-53c1d3aa73b2",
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
        "extension" : [{
          "extension" : [{
            "url" : "gender",
            "valueCode" : "male"
          },
          {
            "url" : "birthYear",
            "valueDate" : "2000"
          },
          {
            "url" : "reason",
            "valueCodeableConcept" : {
              "coding" : [{
                "system" : "http://www.saude.gov.br/fhir/r4/CodeSystem/BRJustificativaIndividuoNaoIdentificado",
                "code" : "01"
              }]
            }
          }],
          "url" : "http://www.saude.gov.br/fhir/r4/StructureDefinition/BRIndividuoNaoIdentificado-1.0"
        }]
      },
      "onsetDateTime" : "2023-06-16",
      "note" : [{
        "text" : "Varizes esofagianas sem sangramento."
      }]
    }
  }]
}

```
