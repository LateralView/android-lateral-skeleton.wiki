*_Bold words indicate packages and words between brackets indicate suffix for the class name._

***co.lateralview***."applicationname" (Package name)

* ***application*** [Application]
  - Class that extends from Application
  
    _Managers that are going to be used in all the application should be initialized here._
* ***domain***

  Entities related to business logic.

  - ***model***
    
    Classes from the application domain (Business Objects).
  - ***dto***

    DTO's are used as a model for specific situations where the business model doesn't fit to solve this.
  - ***manager*** [Manager]

    This Managers keep variables (related to bussines logic) in memory during the application's life cycle to have centralized information for quick access. Nevertheless, this variables could be lost before the app is killed due to the GC.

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