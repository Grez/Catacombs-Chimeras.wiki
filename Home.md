# Catacombs-Chimeras D&D Troops project
This is a school project on FI MUNI for class PA165. UML diagrams, which analyses this project can be found on [[Project Analysis|Project Analysis]] page. 

## Team members
Tom Bartoň - team leader  
David Osička  
Ondřej Benkovský  


## Official assignment
Through Forgotten realms are wandering various troops of several heros trying to complete assigned mission (mission is not an entity, it is just text attribute). Hero has a name, role, experience level. Troop has a name, mission and amount of golden money. Role contains name, description and other suitable information. Example of a role is "elf magician". Every hero could belong to up to one group and have assigned multiple roles. Administrator should be able to manage (CRUD) all entities. Hero could assign himself to some group and also can assign himself some role.


## Project description
This is a school project with point to learn how to work with Java technologies and frameworks. It uses [[Maven|https://maven.apache.org/]] for project management.

This project implements three basic entities Hero, Role and Troop. These three entities are also provided with Data Access Objects. Data Access Objects are implemented according to JPA using [[Hibernate|http://hibernate.org/]].
For these entities are implemented also DTO objects, services and facades. Those provide API for web interface. [[Spring boot|https://projects.spring.io/spring-boot/]] was used to implement the interface.
The application has REST interface too. How to use it is described in README file.