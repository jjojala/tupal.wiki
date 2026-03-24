# Deployment

```mermaid
---
title: Typical Deployment
config:
  class:
    hideEmptyMembersBox: true
---
classDiagram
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

  FinishLineClient "0..*" ..> tupald
  EnrollmentClient "0..*" ..> tupald
  BackOfficeClient "0..*" ..> tupald
  tupald ..> Database

```