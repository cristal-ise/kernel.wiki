Purpose
-------
This is an advanced tutorial for developers and architects. It is expected that you are familiar with the concepts of 'Description-Driven Approach'. It is advisable to read the [[Technical Introduction]] and additionally papers listed in [Further Reading section](Introduction#further-reading) before attempting the tutorial. Prior knowledge of Java, XML and XSD is required.

Brief Summary
-------------
This Patient Tracking tutorial demonstrates the advantage of Description-Driven Approach for a Hospital application. The application is able to schedule check-ups, track Patient's progress and collect all types of data to build the required Medical History for Patients.

Specifications
--------------
The functionalities of the system is described in the form of one long scenario. This has the advantage to define all major actions in the system, and it also provides the data which is required to setup our final testing. 

### Main Scenario

1. Joe the Patient reserves an appointment with the Physician using a self-service interface
2. Jean the Physician examines Joe, checks his blood pressure and updates his medical records
3. Jean prescribes the following medical check-ups and Specialist analysis:
   * ECG
   * Blood Biochemical analysis
   * Urinalysis
   * Comprehensive eye examination
4. Joe reserves an appointment with the different Specialists
5. Joe visits the laboratory to give blood for the Blood Biochemical analysis. The results are automatically added to his medical records.
6. Joe visits the laboratory to give urine for the Urinalysis. The results are automatically added to his medical records.
7. Joe visits Sam the Cardiologist who carries out an ECG, adding the results and his diagnosis to Joe's records.
8. Joe visits Steve the Optometrist who examines his eye, adding the results and his diagnosis to Joe's records.
9. Joe reserves an appointment with his Physician using a self-service interface.
10. During Joe's appointment Jean accesses and reads his medical records and discusses the results, diagnoses and medical options with him.


Class Diagram
-------------
The diagram below should be considered as an analysis diagram that could for the blueprint to create the full design. It does not show all the details, but rather it represents the major domain objects and their relationships within a Patient Tracking application.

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

