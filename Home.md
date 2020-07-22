Welcome to the Design-Patterns wiki!

**Factory Design Pattern (creational pattern) **
- In Factory pattern, we create an object without exposing the creation logic to the client and refer to newly created object using a common interface.
- Check Code example, Create one class OperatingSystemFactory > getInstace("Open"). Based on passed value in getInstace() , it will return an object.

**Builder Pattern (creational pattern)**
- A Builder pattern builds a complex object using simple objects.
- Check code example, We don't want to instantiate Phone object by passing all params in Phone constructor. Instead, create PhoneBuilder and setter methods and return PhoneBuilder Object and in client program after setting values call getPhone()





