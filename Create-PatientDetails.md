### Sequence of actions using the Cristalise GUI to create PatientDetails Schema (OutcomeDesc) 

1. Open /dev/SchemaFactory Item and excecute `CreateNewSchema` Activity ![SchemaFactory](SchemaFactor_CreateNewSchema.png)
    1. Select Activity `CreateNewSchema`
    1. Type `PatientDetails` into input field `ObjectName` 
    1. Type `tutorial` into input field `SubFolder`
    1. Push `Done` button 
1. Open /desc/OutcomeDesc/tutorial/PatientDetails Item
1. Execute `EditDefinition` and copy the content of PatientDetails.xsd to the textbox
1. Execute `AssignNewSchemaVersionFromLast` - this creates the version 0 of the Schema
1. Check (last, 0) properites of Event 1 for Outcome type Schema in Data Viewer


Create PatientDetails Schema using the SchemaFactory Item
XSD with 3 fields
- Insurance Number
- Sex
- Date of Birth 