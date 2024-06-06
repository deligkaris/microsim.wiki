
### Outcomes and Person Objects

### Outcomes and Population Objects

### Add New Outcome

The new Outcome will need to be included in the OutcomeType Object.
The order of the outcomes in the OutcomeType Object does make a difference sometimes, so pay attention
to the relative position of the new outcome in the OutcomeType Object.
The new Outcome will also need to be included in the right position in the _order_ variable of the OutcomeType Object.

A new model repository for the new outcome will need to be created.
This new model repository for the outcome must include a function select_outcome_model_for_person.
This function takes a Person object as an argument and selects the appropriate OutcomeModel Object for that person.
Sometimes the same OutcomeModel Object is applied to all Person Objects so the select_outcome_model_for_person
function always returns the same model.
Sometimes there is complex logic that determines which model needs to be used for that Person Object and outcome.
That complex logic to determine the appropriate outcome model is included in the select_outcome_model_for_person function.

All the OutcomeModel Objects that are returned by the new outcome model repository will need to be implemented.
Each OutcomeModel Object will need to include functions get_next_outcome and generate_next_outcome.
The get_next_outcome function determines whether a new outcome will need to be returned to the Person Object.
For example the get_next_outcome function may determine if a stroke outcome will need to be returned to the Person Object or not.
If a new outcome is going to be returned to the Person Object, then the generate_next_outcome function will be called.
Sometimes an Outcome Object is straightforward to instantiate, sometimes a more complex outcome phenotype will need to be
determined.
In both cases, the new Outcome Object is instantiated in the generate_next_outcome function.

The new model repository will need to be included in the OutcomeModelRepository._repository dictionary. 
This is how a Person object will be able to link their outcome types to a way of obtaining the outcomes.

In most cases, currently, a new outcome instance is of type Outcome but sometimes a subclass of Outcome is used.