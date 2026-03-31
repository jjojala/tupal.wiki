# Data Model

```mermaid
---
title: Data Model
config:
  class:
    hideEmptyMembersBox: true
---
classDiagram
  class Competition {
    +title: string
    +date: date_time
  }

  class StartGroup {
    +title: string
    +first_start_time: date_time
    +first_bib: int
  }

  class CompetitionClass {
    +title: string
  }

  class Competitor {
    +bib: int
    +name: string
    +start_time_offset: duration
    +date_time finish_time: date_time
    +status: competitor_status
  }

  class competitor_status {
    <<enumeration>>
    NA
    DNS
    DNF
    DSQ
  }

  Competition <-- "*" StartGroup
  Competition <-- "*" CompetitionClass
  Competition <-- "*" Competitor
  StartGroup <-- "*" CompetitionClass
  CompetitionClass <-- "*" Competitor
  
```

# Deployment

One potential, perhaps typical deployment depicted below. In some very small and slow paced events, everything can be run within a single laptop. In  intense events, there could be perhaps bunch finish line officials each having their own mobile devices, several enrollment officials to type in competitors, and tupald and Database can be hosted by a SaaS cloud.

Few requirements about the clients:
* FinishLineClient must be usable from officials' own devices, preferrably without app installations (e.g. webapp)
* EnrollmentClient and BackOfficeClient must be usable with keyboard

These requirements give room for different implementaiton scenarious, such as making a single webapp for all, with responsive SPA. 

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
      <<gui>>
    }
  }

  namespace backoffice_device {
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

  FinishLineClient "0..*" ..> tupald : rest
  EnrollmentClient "0..*" ..> tupald : rest
  BackOfficeClient "0..*" ..> tupald : rest
  tupald ..> Database

```