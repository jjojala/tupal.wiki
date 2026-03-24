# Deployment

One potential, perhaps typical deployment depicted below. In some very small and slow paced events, everything can be run within a single laptop. In  intense events, there could be perhaps bunch finish line officials each having their own mobile devices, several enrollment officials to type in competitors, and tupald and Database can be hosted by a SaaS cloud. 

```mermaid
---
title: Typical Deployment
config:
  class:
    hideEmptyMembersBox: true
---
classDiagram
  class FinishLineOfficial {
    <<user role>>
  }
  note for FinishLineOfficial "Enter finishing competitors' bib's<br>and finish times"

  class EnrollmentOfficial {
    <<user role>>
  }
  note for EnrollmentOfficial "Add, modify and remove enrolled<br>competitors"

  class ResultsServiceOfficial {
    <<user role>>
  }
  note for ResultsServiceOfficial "Establish the competition and competition<br>classes; publish results during and<br>after the competition"

  namespace finish_officials_device {
    class FinishLineClient {
      <<webapp>>
    }
  }

  namespace desktop_device {
    class EnrollmentClient {
      <<ui>>
    }

    class BackOfficeClient {
      <<app>>
    }

    class tupald {
      <<daemon>>
    }

    class Database {
    }
  }

  FinishLineOfficial ..> FinishLineClient
  EnrollmentOfficial ..> EnrollmentClient
  ResultsServiceOfficial ..>BackOfficeClient

  FinishLineClient "0..*" ..> tupald
  EnrollmentClient "0..*" ..> tupald
  BackOfficeClient "0..*" ..> tupald
  tupald ..> Database

```