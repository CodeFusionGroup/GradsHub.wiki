# Software Architecture

This document describes the high level architecture of our system. We decided to use the 4+1 View Model ,by Philippe Kruchten, to describe the architecture of our system. We chose this architectural style because it contains multiple views for different stakeholders. It contains the development view, logical view, process view, physical view and the scenario(use case view).

### Logical View
This diagram depicts the functionality of the system for the end-users. It is essentially the object model design of the system. We decided to use a class diagram because it easily translates into object orientated design principles.

[[/images/Architecture-Diagrams/Architecture Diagrams-Class Diagram.jpg|Class Diagram]]

### Development View
This diagram depicts the system as components from a programmers point of view. It is used to show the structure of the software and how each component can be developed and tested. It illustrates how the various components of the system interact with each other.

[[/images/Architecture-Diagrams/Architecture Diagrams-Component Diagram.jpg|Component Diagram]]

### Process View
This diagram depicts the business logic and the flow of activities in the system. It provides us with an idea of how a user would navigate a process within the system.

[[/images/Architecture-Diagrams/Architecture Diagrams-Activity Diagram.jpg|Activity Diagram]]

### Physical View
This diagram is used to describe how we map the software onto hardware. It shows the system's hardware topology and the physical connections they use to communicate with each other.

[[/images/Architecture-Diagrams/Architecture Diagrams-Deployment diagram.jpg|Deployment Diagram]]

### Scenario (Use Case View)
This diagram is used to show the high level requirement of a system. It essentially allows us to encompass the use cases that describe the behavior of our system in our end users and stakeholders views.

[[/images/Architecture-Diagrams/Architecture Diagrams-Use-Case Diagram.jpg|Use-Case Diagram]]

**Lastly we decided to include an Entity Relationship Diagram so that we could design a database schema using the diagram**

### Entity Relationship Diagram (ERD)
This diagram depicts the relationships between the entities stored in our database. An entity in the database depicts an object which have attributes that define their properties. Thus an ERD defines the logical structure of our database.

[[/images/Architecture-Diagrams/Architecture Diagrams-ERD.jpg|Entity Relationship Diagram]]