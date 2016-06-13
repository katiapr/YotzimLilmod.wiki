#SDS - Software Design Specification

## Introduction
This document created for us as a development team to specified and make clear about the main goals of this project.
more over its contains the  implementation method that we will use to achive this goal. 
this method is basically a list of actions whose existence is necessary to maintain the product's characteristics.
all attached diagrams are designed to guide the implementation.

## Main Product Features
* Easy Management of a big data of teachers and students.
* Create easy connections between coordinators and teachers.
* Easy way to stay up to date about teachers hours.
* Easy way to get important reports and download them.

## Document Goals
* login and exit function- registered user may login/exit to the system.
* update personal details- for coordinators and teachers.
* coordinator add a new student- student has not yet been assigned to a teacher.
* coordinator add a new teacher and create a new user for him.
* reported houres by teacher- monitoring by the coordinators.
* receive report hours by coordinator- keep track of hours teachers.

###Flow of the system
![Flow](https://i.imgsafe.org/9aad17e595.jpg)
### Deployment Diagrams
![Deployment](https://i.imgsafe.org/e9d474d917.jpg)
### UML Diagrams
![UML](https://i.imgsafe.org/e9c96f3584.jpg)
## CRC Cards & Class Diagrams
### CRC Cards:
![CRC](https://i.imgsafe.org/e9dcd80112.jpg)
### Class Diagram:
![Class](https://i.imgsafe.org/e9e4564383.jpg)
## Behavior : Sequence and/or State Diagrams
###Login Diagram
![LoginDiagram](https://i.imgsafe.org/9b4ba30476.jpg)

## Persistence
Website (UI) - Our website based on MySQL database, all of functionality on database
implements in MySQL SP (Stored Procedures) and connect to the web by connector in C#.
The API is the controller that get all data from the UI and validates it before sending to the DAL (Data Access Layer). 

## Initial Test Plan
### DB Test Plan: 
* Add, delete, and update data.
* Interfacing system.

### Login Test Plan:
* Identifying permissions.

### Management Test Plan:
* Assigning students by teachers and coordinators.
* Creating, viewing and Update Report hours.
   
  