Test-driven development also called TDD, is a technic of developing the application side by side with some tests that should verify all functionalities as the development is being made. Using TDD should decrease considerably the amount of bugs that would appear with application changes over time, once a lots of tests will be executed and will test application functions for each change / commit.

Although TDD will reduce the bugs rate, a great amount of time will be needed to write test scripts, and to keep them up to date once changes are being made to the application over time. So, in order to TDD be effective, the tests coverage amount must be high as well as up-to-date.

There are two different approaches of TDD, the inside-out, and the outside-in.

On the inside-out approach, all the small functionalities have tests of their own, this way, it is used to guarantee that each piece of business are working on a tear-down way. On the other hand, on the outside-in approach, more complex tests are made in order to test the whole system interconnected, and the development is made looking forward to pass these more complex tests.

While you can pick one of the approaches, you can also use they both. The inside-out approach is in general for future-proof, once it will not be really dependent on more than one part of the system, however it may not be as accurate as the outside-in approach. In the other hand, a small change in the business of the application will unveil in a great amount of changes on those more complex tests.