### Default Treatments and Person Objects

During initialization of a Person object a default treatments dictionary is provided.
The keys are of DefaultTreatmentsType and the values are the initial values of those treatments (as the 0 index element of a list).
Every default treatment is then added as an attribute on the Person object.
For example, if the default treatments dictionary has a key "statin", then the Person object will have an attribute _statin.
These default treatments are of list type because they are updated with every time step.
Therefore, for a Person object to advance to the future, it requires models for each default treatment.
As mentioned in the Objects wiki page, Person objects do not store any predictive models, therefore to use the
advance function of a Person object, default treatment predictive models must be provided as arguments.

### Default Treatments and Population Objects




### Add New Default Treatment
