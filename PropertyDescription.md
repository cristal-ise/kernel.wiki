The [[Properties|Property]] of an Item are defined in its [[ItemDescription]] in a PropertyDescription outcome. Each Property description defines the following:

 * The name of the Property
 * Its default value on creation, if any
 * Whether the property is read-only after Item initialization, i.e. whether the WriteProperty [[predefined step|PredefinedStep]] may write to it.
 * Whether the property is a class identifier of the Item type. Items with these properties set to their default values are considered to be of the type defined by this PropertyDescription. 

If the property 'Name' is not defined by the Property description, then it is automatically included as a writable property that is not a class identifier.