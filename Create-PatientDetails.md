Sequence of actions using the Cristalise GUI
--------------------------------------------

### Create PatientDetails Schema (OutcomeDesc) 

1. Open /dev/SchemaFactory Item
1. Excecute `CreateNewSchema ObjectName:PatientDetails SubFolder:tutorial`

![Cristalise GUI of SchemaFactory](SchemaFactory.png)

    1. Select Job `CreateNewSchema`
    1. Set `ObjectName` inputfield to PatientDetails
    1. Set `SubFolder` inputfield to tutorial

1. Open /desc/OutcomeDesc/tutorial/PatientDetails Item
1. Execute `EditDefinition` and copy the content of PatientDetails.xsd to the textbox
1. Execute `AssignNewSchemaVersionFromLast` - this creates the version 0 of the Schema
1. Check (last, 0) properites of Event 1 for Outcome type Schema in Data Viewer


Create PatientDetails Schema using the SchemaFactory Item
XSD with 3 fields
- Insurance Number
- Sex
- Date of Birth 
