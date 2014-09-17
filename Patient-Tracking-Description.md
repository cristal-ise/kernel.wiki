Purpose
-------
This is an advanced tutorial for developers and architects. It is expected that you are familiar with the concepts of Description-Driven Approach so please read the [[Introduction]] first and potentially papers listed in [Further Reading section](Introduction#further-reading). Also knowledge of Java, XML and XSD is required.

Brief Summary
-------------
This Patient Tracking tutorial demonstrates the advantage of Description-Driven Approach for a Hospital application. The application shall be able to schedule check-ups, track their progress and collect all types of data to build the required Medical History for Patients.

Specifications
--------------
The functionalities of the system is described in the form of one long scenario. This has the advantage to define all major actions in the system, and it also provides the data is required to setup for our final testing. 

### Main Scenario

1. Joe the Patient reserves an appointment with the Physician using self-service interface
2. Jean the Physician examines Joe, measures his blood pressure and updates his medial records
3. The Jean prescribes the following medical check-ups and Specialist analysis:
   * ECG
   * Blood Biochemical analysis
   * Urinalysis
   * Comprehensive eye examination
4. The Joe reserves an appointment with the different Specialists
5. Joe visit the laboratory to give blood for the required tests. The results are automatically added to his medical records
6. Joe visit the laboratory to give urine for the required tests. The results are automatically added to his medical records
7. Joe visits Sam the Cardiologist who makes the ECG measurements, adds the results to Joe's records together with his analysis
8. Joe visits Steve the Optometrist who examines his eye and adds his analysis to Joe's records
9. Joe reserves an appointment with his Physician using self-service interface
10. During the appointment Jean reads medical records of Joe to discuss with him the conclusions ...



Class Diagram
-------------
The diagram bellow could be considered as Analysis diagram that could be used to create the full design. Which means it does not meant to show all the details, but it shall show all the major domain objects and their relationships of a Patient Tracking application.

![Patient Record](https://api.genmymodel.com/projects/_Tz-G0C9QEeSxYsF3O4XI1g/diagrams/_Tz-t4i9QEeSxYsF3O4XI1g/svg)


### Patient

- MedicalHistory
- CheckList
- Checkup

### Resource

- Physician
- Specialist
- Equipment
- Calendar
- Appointment

### Protocol

- SpecialistType
- EquipmentType

