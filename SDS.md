* #SDS - Software Design Specification
## Document Goals

### Main Product Features
* Easy Management of a big data of teachers and students.
* Create easy connections between coordinators and teachers.
* Easy way to stay up to date about teachers hours.
* Easy way to get important reports and download them.

## UML Diagrams

#Flow of the system
![Flow](https://i.imgsafe.org/9aad17e595.jpg)
### Deployment Diagrams

### CRC Cards & Class Diagrams

### Behavior : Sequence and/or State Diagrams
#Login Diagram
![LoginDiagram](https://i.imgsafe.org/9b4ba30476.jpg)

### Persistence
Website (UI) - Our website based on MySQL database, all of functionality on database
implements in MySQL SP (Stored Procedures) and connect to the web by connector in C#.
The API is the controller that get all data from the UI and validates it before sending to the DAL (Data Access Layer). 

### Initial Test Plan
Finish the System a month before to let the organization test it.
