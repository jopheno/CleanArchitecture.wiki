In order to verify that the implementation is indeed behaving as expected, test cases are written down in order to evaluate its correctness. The name test double comes from 'stunt doubles' the movie actors responsible for recording the action scenes that requires high-skilled actors in order for doing - jumping out of a building or passing through a glass window. When testing the application, these doubles may be really useful once there are some parts of the system that may not be able to be used for testing purposes, such as a database repository or a service for sending e-mails.

With test doubles, it's possible for creating a fake object to be used for test purposes only and that will ensure the interaction between different objects.

## Dummies

These are the simplest test double there is, usually used for passing around between other objects, they usually does not require any implementation at all.
Usage example: Product catalog items, they must exist to fill virtual warehouses, however once they are only used for passing around from the warehouse to an order and later for a delivery service.

## Fake Objects

They are a complete implementation of a desired behavior, however they are used for test purposes only.
Usage example: Normally used to simulate interactions with other systems like a database repository service. It does not make any sense for the application to execute tests using the production database, so a fake object is implemented in order to simulate this database in-memory.

## Stubs

These objects are developed having in mind a limited behavior it must attend for passing the tests, different from Fake Objects that actually works, Stubs are hard-coded answers based on the questions provided.
Usage example: Objects which must be tested based on their state.