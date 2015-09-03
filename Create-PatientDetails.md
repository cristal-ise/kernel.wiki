### Sequence of actions using the Cristalise GUI to create `PatientDetails` OutcomeDesc (Schema) 

1. Create an XSD in a text editor containing 3 elements - eg: [[PatientDetailsXSD]]
    - InsuranceNumber of type string
    - Gender of type string
    - DateOfBirth of type string

1. Use `SchemaFactory` Item to execute `CreateNewSchema` Activity ![SchemaFactory](SchemaFactor_CreateNewSchema.png)
    1. In the tree browser open the `desc` folder then the `dev` folder to reveal the `SchemaFactory` Item
    1. Right-click on `SchemaFactory` and select Activity `CreateNewSchema`
    1. Type `PatientDetails` into input field `ObjectName` 
    1. Type `tutorial` into input field `SubFolder`
    1. Push `Done` button 

1. Use `PatientDetails` Item to execute `EditDefinition` Activity ![PatientDetails](PatientDetails_EditDefinition.png)
    1. Select `/desc/OutcomeDesc/tutorial/PatientDetails` in the tree browser
    1. Right-click on the icon and select Activity `EditDefinition`
    1. Copy the content of [[PatientDetailsXSD]] to the textbox
    1. Push `Done` button 

1. Create the version 0 of the Schema ![PatientDetails](PatientDetails_AssignNewSchemaVersionFromLast.png)
    1. Select `/desc/OutcomeDesc/tutorial/PatientDetails` in the tree browser
    1. Right-click on the icon and select `AssignNewSchemaVersionFromLast` 
    1. Push `Done` button
	1. Select `Data Viewer` tab
	1. Select `Outcome type = Schema` and check (last, 0) properites of Event 3. Text box shall show the XSD text. ![PatientDetails](PatientDetails_DataViewer.png)

- **Next:** [Create `SetPatientDetails` Activity Description Item](Create SetPatientDetails)
- **Top:**  [Main page](Basic-Tutorial)