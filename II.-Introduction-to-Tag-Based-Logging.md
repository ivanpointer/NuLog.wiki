## Tag-Based Logging
There can be multiple log targets in an application, and therefore, we need a way to define which log events go to which log targets.  NuLog uses a tag-based approach:
* Tags are assigned to log events
* Rules Determine which log targets specific log events are dispatched to using the assigned tags.  Not all log events are dispatched to all log targets
* Targets are responsible for handling the log events dispatched to them

## Tags
Tags can represent practically anything pertaining to a log event:
* A particular target, such as "database" or "file"
* A particular status or event, such as "exception" or "authenticated"
* A particular source of log events, such as "SomeMVCApp.SomeController"
  * _NuLog automatically includes the full class name of the logging class as a tag on the log event_
* Any other helpful grouping!

## Targets
A single target represents a single destination for log events.  A target can represent:
* A text file
* A database table
* A web service for logging
* A console window
* A trace log
* Any other custom log event destination

## Rules
Rules define which targets a log event is dispatched to using the tags associated to said log event.  Rules can be defined with:
* Which tags are included in the rule (include)
* Which tags are excluded from the rule, (specifically from those selected by "include") (exclude)
* Whether or not all tags defined in "include" must be present in the log event for the log event to match the rule (strict-include)
* Which targets matching log events are to be dispatched to (write-to)
* Whether or not to process any further rules for the log event if the current rule matches (final)