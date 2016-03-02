# Architecture of directories and files

*_Bold words indicate packages and words between brackets indicate suffix for the class name._

***co.lateralview***."applicationname" (Package name)

* ***application*** [Application]
  - Class that extends from Application
  
    _Managers that are going to be used in all the application should be initialized here._
* ***domain***

  Entities related to business logic.

  - ***model***
    
    Classes from the application domain (Busineess Objects).
  - ***dto***

    Data Transfer Objects used to adapt domain classes (Busineess Objects) to a particular problem.
  - ***manager*** [Manager]

    Managers that are going to be used inside the application to keep static variables in memory during the application's life cycle.

* ***infrastructure***

  Functionality related to communication and services independent of the application.

  - ***communication***

    Functionality related to the communication with other systems.

    * ***rest***

      Functionality related to a REST server communication.
In the case of multiple servers a package for each of those should be created, following the same internal architecture.

          - ***request*** [Request]

            Requests organized by resources: e.g. UserRequest, containing all endpoints related to the user.

          - ***responseDTO*** [DTO]

            DTOs required to convert an API model to an application one.
      * ***bluetooth***
      * ***gps***
  - ***manager*** [Manager]
    
    Managers related to functionalities independent from the business logic.
  - ***util*** [Utils]
    
    Classes that supports all the functionalities from the infrastructure package.
* ***ui***
  - ***activity*** [Activity]
  - ***adapter*** [Adapter]
  - ***broadcast*** [Receiver]
  - ***component*** 
  - ***dialog*** [DialogFragment]
  - ***fragment*** [Fragment]
  - ***util*** [Utils]