All Measurements should be encoded as an object who's class extends the measurement interface. This will provides a higher level of type safety for measurements and provide for convince when converting from one type of units to another.   A measurement is a number that implements (add,subtract,multiply, and divide) but keeps track of the unit types after the operation.

For example adding a distance and a distance gives you a distance but multiplying a distance and a distance will result in an area.  

Each measurement type has an internal representation of what units it uses.  Each measurement class will have a series of static constructors for creating that type of measurement, each constructor will convert the passed in value to the internal representation units. 

TODO add some examples 