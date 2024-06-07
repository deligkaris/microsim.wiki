Treatment strategies are treatment interventions, deviations from the standard of care.

### Treatment Strategies and Person Objects

When a Person object is initialized, a treatment strategies dictionary is passed as an argument.
The dictionary is stored as an attribute on the Person object _treatmentStrategies.
Because the Person object does not store any models, in the Person advance function, the models for 
obtaining the future treatment strategy values need to be provided.

There is a significant difference currently on how the simulation uses treatment strategies and default treatments.
Default treatments affect risk factors indirectly, through the risk factor predictive models.
Treatment strategies on the other hand affect directly, instantaneously, risk factors of the Person object.
This is why the Person object advance function includes the call to the function advance_treatment_strategies_and_update_risk_factors.
Once a treatment strategy for the next time step is obtained, the simulation needs to update, that is modify, the risk factors
that were obtained from the risk factor models.

Every Person object stores its status of the application of each treatment strategy.
The status is an attribute of the TreatmentStrategyStatus class.
Each Person object needs to know if it is the beginning, the middle, or the end of a treatment strategy application because at each step,
depending on the status, risk factors are affected differently.
For example, if at the beginning of a treatment strategy the blood pressure of a Person object is lowered, then in the middle of
this strategy the blood pressure will no longer be affected by the strategy but if the strategy is ended at some point in time,
then the blood pressure of the Person object will increase.

### Treatment Strategies and Population Objects

### Treatment Strategies and Trial Objects

### Add New Treatment Strategy