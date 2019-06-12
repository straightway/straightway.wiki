Straightway consists of a number of libraries. Many of them are general purpose kotlin libraries, while [peerspace](https://github.com/straightway/peerspace) is currently the only library specific to the straightway peer-to-peer network. In the next blog entries, we will go into more detail about these libraries, but for now we given a rough overview.

Each library has its own repository and can be used independently of straightway. You can include the most recent binaries using maven or gradle. Have a look at the README.md files in the repositories for more details.

The general purpose libraries are:
* [utils](https://github.com/straightway/utils): General purpose utilities, e.g. for binary conversions, event handling, tracing, and much more.
* [error](https://github.com/straightway/error): Error handling classes, especially the Panic class borrowed from golang.
* [testing](https://github.com/straightway/testing): Simplify testing with JUnit5
* [sim](https://github.com/straightway/sim): Event-driven simulation
* [expr](https://github.com/straightway/expr): Partially bound expressions
* [units](https://github.com/straightway/units): Attach a unit to a numerical value an do calculations with units
* [random](https://github.com/straightway/random): Random number generator and distributions
* [koinutils](https://github.com/straightway/koinutils): Enhancements for the [koin](https://insert-koin.io/) dependency injection framework