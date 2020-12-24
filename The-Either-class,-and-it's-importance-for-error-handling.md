The _Either_ class is widely used in _TypeScript_ because the language does not have compile time exceptions, only runtime, and handling those exceptions can be in some cases an overkill method and may also pollute the exceptions environment having it to handle every possible turn of events that cause something to go wrong.

## Advantages

Here are some advantages of using Either objects to handle simple errors:

* Easy to setup
* Easy to understand it's functionality
* Generate much more readable code
* Reduces a lot of runtime exceptions to be handle

There are also some minor disadvantages:

* Every time it's used, it needs to be imported
* The implementation of the Either design pattern may vary
* Different implementations may not be compatible due to varying implementation

## How it works?

The basic ideia is to have an _Either_ class that accepts any object as a property, but also a list of errors. As the name says, the implementation will stick to the concept that it can contain a health object **or** a list of errors, since it does not make sense to make a health object with any errors. In order to make it generic, typescript allows the usage of type parameters.

To distinguish between a health object and a list of errors, _Either_ objects can be distinguish in a two-sided way. So it may be a RightEither (when it carries the result of a health object), or it can be a LeftEither (when it carries the result of at least one error). Both classes differs its implementation by having its own objects and implements _Either_ interface.

To select between creating a _RightEither_ object or a _LeftEither_, there are functions that can be called, on this implementation they are right and left and resides in the same file as the _Either_ class.

The full implementation of the class can be found on this project.

## How to use it?

As an example of _Either_ usage, let's take a static method that is responsible for creating a user. Once this user may or may not be a valid user to be created, there are some errors that can happen in some situations, on this example, the user's name may have less or more than the permitted amount of characters, and the email may or may not be valid.

The code below has the implementation of a Name value object:

    export class Name {
      public readonly value: string

      private constructor (name: string) {
        this.value = name
      }

      public static create (name: string) : Either<InvalidNameError, Name> {
        if (!Name.validate(name)) {
          return left(new InvalidNameError())
        }

        return right(new Name(name))
      }

      public static validate (name: string) {
        if (!name) {
          return false
        }

        if (name.trim().length < 2 || name.trim().length > 256) {
          return false
        }

        return true
      }
    }

Just like the example above there is also the Email value object:

    export class Email {
      public readonly value: string

      private constructor (email: string) {
        this.value = email
      }

      static create (email: string) {
        if (Email.validate(email)) {
          return right(new Email(email))
        }

        return left(new InvalidEmailError())
      }

      static validate (email: string): boolean {
        if (!email) {
          return false
        }

        // Validates stuff

        return true
      }
    }

Have a better look at the usage of InvalidNameError and InvalidEmailError objects, their implementation can be really simple, just like shown below:

    export class InvalidNameError extends Error {}
    export class InvalidEmailError extends Error {}

Be aware of the usage of left and right functions to specify if the result object will be an error or a health object (in this case the possible errors are InvalidNameError or InvalidEmailError). Once the objects that represents the errors are not a check-list type of class, each object represents an error so the resulting type of user may be either one or another.

On the `create` method shown below, it's possible to see the usage of the pipe ('|') operator, which is responsible for evaluating a multiple object type, and in this case, it can be either _InvalidNameError_ or _InvalidEmailError_.

    export class User {
      public readonly name: Name
      public readonly email: Email

      private constructor (name: Name, email: Email) {
        this.name = name
        this.email = email
      }

      static create (userData: UserData): Either<InvalidNameError | InvalidEmailError, User> {
        const nameOrError = Name.create(userData.name)
        if (nameOrError.isLeft()) {
          return left(new InvalidNameError())
        }

        const emailOrError = Email.create(userData.email)
        if (emailOrError.isLeft()) {
          return left(new InvalidEmailError())
        }

        const name: Name = nameOrError.value as Name
        const email: Email = emailOrError.value as Email

        return right(new User(name, email))
      }
    }

For a list of errors, or a check-list kind of error, this can be done:

    export class UnableToCreateUserError extends Error {
      public readonly errors: Error[] = []

      constructor (listOfErrors: Error[]) {
        super()
        this.errors = listOfErrors
      }
    }

And the user class will become something like:

    export class User {
      public readonly name: Name
      public readonly email: Email

      private constructor (name: Name, email: Email) {
        this.name = name
        this.email = email
      }

      static create (userData: UserData): Either<UnableToCreateUserError, User> {
        let errors: Error[] = []
      
        const nameOrError = Name.create(userData.name)
        if (nameOrError.isLeft()) {
          errors.push(new InvalidNameError())
        }

        const emailOrError = Email.create(userData.email)
        if (emailOrError.isLeft()) {
          errors.push(new InvalidEmail())
        }

        if (errors.length > 0) {
          return left(new UnableToCreateUserError(errors))
        }

        const name: Name = nameOrError.value as Name
        const email: Email = emailOrError.value as Email

        return right(new User(name, email))
      }
    }

## Conclusion

The _Either_ class makes it easier to handle some common occurrence exceptions, and it is not complicated at all to start using, so what are you waiting for?