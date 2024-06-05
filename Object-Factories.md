### Motivation

Object factories help accomplish two goals:
- Help organize the information needed to create Person and Population objects
- Help easily create one or more Person or Population objects

For example, in order to create a Person object, the initial state of that object needs to be provided to the Person class in an organized way
and the person factory helps in organizing that information.
The same applies for creating a Population object.
In addition, there is a need for a Population object to create several Person objects, most often hundreds of thousands Person objects,
and for a Trial object to create one or more Population objects.
Object factories, one for Person objects and one for Population objects, were created.

Currently, there is no need to simultaneously create a large number of Trial objects, so a Trial object factory does not exist.

