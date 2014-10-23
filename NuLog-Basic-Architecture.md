![NuLog Basic Architecture Diagram](http://i.imgur.com/SW5cFNC.png)

***

## Modular Architecture
The framework is divided into four major parts:
* A Factory for building the components of the framework
* Loggers for sending log events to the dispatcher
* A Dispatcher for dispatching log events to the log targets based on configuration
* Targets to receive and handle dispatched log events

## Factory
* Reads/receives, builds, manages and distributes the configuration
* Builds the dispatcher and targets using the configuration
* Builds and provides loggers to the implementing application
* Shuts down dispatcher and targets when the application instructs the factory to shutdown
_The factory leverages the Singleton Pattern to help keep resource usage low_

## Logger
* Is responsible for building and sending log events to the dispatcher
* Provides "helper methods" for automatically assigning tags to log events
* Provides "helper methods" for automatically assigning meta data to log events
* Can easily be extended to provide other "helper methods" (using extension methods)

## Dispatcher
* "The man behind the curtain", invisible to the implementing application and developer, it is responsible for dispatching log events to targets based on the configuration received from the factory
* Allows for synchronous or asynchronous logging
* Directly owns and is responsible for the log target instances (instantiation, notification and destruction)

_The Observer Pattern is used to manage Targets and dispatch log events_

## Targets
* Responsible for receiving, interpreting and processing log events
* Receives log events from the dispatcher
* Handles the log event, converting and formatting it for delivery or storage
* Delivers or stores the log event to the final destination, such as to the screen or in a text file
* Also has some concurrency logic to improve performance and handling of log events

_The architecture of synchronous vs. asynchronous logging is carefully considered, minimizing the complexity of these implementations for developers making custom targets._