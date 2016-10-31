# Catacombs-Chimeras D&D Troops project
This is a school project on FI MUNI for class PA165. UML diagrams, which analyses this project can be found on [[Project Analysis|Project Analysis]] page. 

## Team members
Tom Bartoň - team leader  
David Osička  
Ondřej Benkovský  


## Official assignment
Through Forgotten realms are wandering various troops of several heros trying to complete assigned mission (mission is not an entity, it is just text attribute). Hero has a name, role, experience level. Troop has a name, mission and amount of golden money. Role contains name, description and other suitable information. Example of a role is "elf magician". Every hero could belong to up to one group and have assigned multiple roles. Administrator should be able to manage (CRUD) all entities. Hero could assign himself to some group and also can assign himself some role.


## Project description
This is a school project with point to learn how to work with Java technologies and frameworks. It is based on [[Maven|https://maven.apache.org/]] project management.

So far this project implements three basic classes Hero, Role and Troop. These three classes are also provided with Data Access Objects interface for saving these classes as data. The interfaces are implemented with JPA with use of [[Hibernate|http://hibernate.org/]] responsible for persisting them as entities in a database.

More functionalities, frameworks and classes will be provided later.