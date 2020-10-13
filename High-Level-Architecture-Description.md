# Software Architecture

This document describes the high level architecture of our system. We decided to use the 4+1 View Model ,by Philippe Kruchten, to describe the architecture of our system. We chose this architectural style because it contains multiple views for different stakeholders. It contains the development view, logical view, process view, physical view and the scenario(use case view).

## Quick Navigation
1. [Logical View](#1-logical-view)
2. [Development View](#2-development-view)
3. [Process View](#3-process-view)
4. [Physical View](#4-physical-view)
5. [Scenario (Use Case View)](#5-scenario-use-case-view)
6. [Additional View](#1-entity-relationship-diagram-erd)


## 1. Logical View

The two main diagrams which we used are:

- ###  Class Diagram:

    A class diagram depicts the functionality of the system for the end-users. It is essentially used to  construct and visualize the object model design of the system. It depicts the classes , their attributes, their methods and the relatonships among the classes.

    [[/images/Architecture-Diagrams/Architecture Diagrams-Class Diagram.jpg|Class Diagram]]

    *The diagram above depicts the system's classes. It is useful as it easily translates into object orientated design principles. It gives a blueprint (classes) for each object.*

- ###  State Diagram:

    A state diagram depicts the state-dependent behaviour of an object. An 0bject in a system may behave differently to the same input based on its current state.

    - Authentication:
        [[/images/Architecture-Diagrams/Architecture Diagrams-State Diagram(Authentication).jpg|State Machine Diagram]]

        *The diagram above depicts the authentication states of a user's account.The state of the user's account will determine how the user will interact with the system and how the system will respond to the user.*

    - User:
        [[/images/Architecture-Diagrams/Architecture Diagrams-State Diagram(User).jpg|State Machine Diagram]]

        *The diagram above depicts the states of a user.The state of the user will determine how the user will interact with the system, the system's other users and how the system will respond to the user.*

## 2. Development View

- ###  Component Diagram:

    A component diagram depicts the system as components from a programmers point of view. It is used to show the structure of the software and how each component can be developed and tested. It illustrates how the various components of the system interact with each other.

    [[/images/Architecture-Diagrams/Architecture Diagrams-Component Diagram.jpg|Component Diagram]]

    *The diagram above depicts the system's components. Our system imteracts with 3 outside components. The android application interacts with the mysql database through the webserver.*

## 3. Process View

The two main diagrams which we used are:

- ###  Activity Diagram:

    An activity diagram depicts the business logic and the flow of activities in the system. It provides us with an idea of how a user would navigate a process within the system.

    - Authentication:
        [[/images/Architecture-Diagrams/Activity Diagram-Authentication.jpg|Activity Diagram]]

        *The diagram above depicts the system's components. The diagram shows the authentication process of a user.*

    - Research Group:
        [[/images/Architecture-Diagrams/Activity Diagram-Research Group.jpg|Activity Diagram(Group)]]

        *The diagram above depicts the system's components. The diagram shows the process a user would perform to create a research group.*

    - Group Post:
        [[/images/Architecture-Diagrams/Activity Diagram-Group Post.jpg|Activity Diagram(GroupPost)]]

        *The diagram above depicts the system's components. The diagram shows the process a user would perform to create a post within a research group.*
    
    - Messaging:
        [[/images/Architecture-Diagrams/Activity Diagram-Messaging.jpg|Activity Diagram(Messaging)]]

        *The diagram above depicts the system's components. The diagram shows the process a user would perform to start a chat and send messages.*

- ###  Sequence Diagram:

    A sequence diagram depicts how objects in the system interact in a sequential order. It also shows the high-level interactions between a user and the system.

    - Authentication:
        [[/images/Architecture-Diagrams/Sequence Diagram-Authentication.jpg|Sequence Diagram]]

        *The diagram above depicts the sequence to authentication a user. The diagram describes ,visually, how a user would sequentially authenticate themselves on the system.*

    - Research Group:
        [[/images/Architecture-Diagrams/Sequence Diagram-Research Group.jpg|Sequence Diagram]]

        *The diagram above depicts the sequence to create and join a research group. The diagram describes ,visually, how a user would sequentially join an existing research group or to create a new research group.*
    
    - Direct Messaging:
        [[/images/Architecture-Diagrams/Sequence Diagram-Direct Messaging.jpg|Sequence Diagram]]

        *The diagram above depicts the sequence to send a message to another user. The diagram describes ,visually, how a user would sequentially send a message to another user registered on the application.*

## 4. Physical View

- ###  Deployment Diagram:

    A deployment diagram is used to describe how we map the software onto hardware. It shows the system's hardware topology and the physical connections they use to communicate with each other.

    [[/images/Architecture-Diagrams/Architecture Diagrams-Deployment diagram.jpg|Deployment Diagram]]

    *The diagram above depicts the system's hardware. We use it to model the physical aspects of our object orientated system. Our system is comprised of 4 connected hardware systems.*

## 5. Scenario (Use Case View)

- ###  Use Case Diagram:

    This diagram is used to show the high level requirement of a system. It essentially allows us to encompass the use cases that describe the behavior of our system for our end users and stakeholders views.

    [[/images/Architecture-Diagrams/Architecture Diagrams-Use-Case Diagram.jpg|Use-Case Diagram]]

    *The diagram above depicts the entire systems use cases. We used CRUD to help define the major use cases for the system.*

**Lastly we decided to include an Entity Relationship Diagram so that we could design a database schema using the diagram**

## 1. Entity Relationship Diagram (ERD)

This diagram depicts the relationships between the entities stored in our database. An entity in the database depicts an object which has attributes that define its properties. Thus an ERD defines the logical structure of our database.

[[/images/Architecture-Diagrams/Architecture Diagrams-ERD.jpg|Entity Relationship Diagram]]