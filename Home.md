## SOLID

* Single responsibility principle: Una clase tiene una y solo una razon para cambiar.
* Open/Closed: Eventos de dominio como ejemplo. Crear abstracciones para poder ampliar y no tocar el codigo existente
* Liskov substitution: Any subclass can replace parent class
* Interface segregation: No obligar a implementar metodos que no va a usar. Interfaces pequeñas
* Dependency inversion principle: Depender de abstracciones y no de implementaciones concretas. 
Ley de Demeter, yo no tengo porque saber como se instancia una de mis dependencias. Inyeccion de dependencias, bajo acoplamiento


## Testing

### TDD

* Diseño guiado a traves de tests

* Baby steps

* Red-Green-Refactor

### Doubles

- Dummy: fill parameters
- Fake: manual implementation. InMemoryRepository
- Stub: respuestas automaticas sin importar los parametros
- Spies: stubs que verifican si algo se ha ejecutado
- Mocks: full double test

## Hexagonal

* Arquitectura que nos permite tener una bajo acoplamiento
* Favorece el testing

## DDD

Diseño dirigido por el dominio

Parte tactica

- Nos ayuda con patrones comunes a implementarlo
    * Repository
    * Factories -- Help to create Aggregate
    * Model
    * Value object
    * Services
    * Aggregate
    * Domain Event

Parte estrategica

* Bounded contexts
* Ubiquitous Language 

Outbox pattern
