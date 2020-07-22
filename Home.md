Welcome to the Design-Patterns wiki!

**Factory Design Pattern (creational pattern)**
- In the Factory pattern, we create an object without exposing the creation logic to the client and refer to a newly created objects using a common interface.
- Check Code example, Create one class OperatingSystemFactory > getInstace("Open"). Based on passed value in getInstace() , it will return an object.

**Builder Pattern (creational pattern)**
- A Builder pattern builds a complex object using simple objects.
- Check code example, We don't want to instantiate Phone object by passing all params in Phone constructor. Instead, create PhoneBuilder and setter methods and return PhoneBuilder Object and in client program after setting values call getPhone()

**Singleton Pattern (creational pattern)**
- The single object of a class created, One and only one time
- Creating database connection pool using DataSource is the example of a singleton pattern.
- To create singleton class : 
- Declare private constructor ( so, no one can instantiate it ) 
- Declare static method and return class type
- Declare static member of same class time
- Handle the code when multiple threads execute at the same time - synchronized ( thread-safe ) 
- Handle Serializable and Deserialization case of singleton 



**Adapter Pattern (structural pattern)**
- Adapter pattern works as a bridge between two incompatible interfaces
- Check code example, Between WeatherUI and WeatherFinder --> WeatherAdapter act as a bridge. WeatherAdapter convert zip code to a city and call WeatherFinder to find temperature based on city.





