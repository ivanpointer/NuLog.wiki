## IMPORTANT NOTE
NuLog is in the middle of a rewrite, a "[Take2](https://github.com/ivanpointer/NuLog/tree/master/Take2)" of sorts.  This documentation will be sorely out of date once complete.

## Introduction to NuLog
This section is for persons who are new to the concept of logging in software development (Students and Junior Developers etc.)  If this is not you, and you are already familiar with the concepts of logging in software, move onto the next sections.  A link to the introduction is provided here:

1. [Introduction to Logging](https://github.com/ivanpointer/NuLog/wiki/1.-Introduction-to-Logging)  
2. [Introduction to Tag-Based Logging](https://github.com/ivanpointer/NuLog/wiki/2.-Introduction-to-Tag-Based-Logging)  
3. [NuLog Basic Architecture](https://github.com/ivanpointer/NuLog/wiki/3.-NuLog-Basic-Architecture)

## Developer Implementation (Quick-Start) Guide
### There is no better documentation than the source itself.
The re-imagining of NuLog is being written using TDD, and I have a convention that all tests method names should start with `Should_` and should document one expected behavior of the system under test.  I believe that unit tests' first objective is to document the expected behavior of a system, with a secondary benefit of verifying that the system conforms.  As such - [reading through the test methods](https://github.com/ivanpointer/NuLog/tree/master/Take2/NuLog.Tests) will be the most up-to-date and accurate documentation of the expected behavior.

### Quick-Start Guide
This guide exists to instruct developers who wish to implement NuLog in their application in doing so.  Samples for these sections are included in the source code, in the "NuLog.Samples" project.  Let's dig in:

1. **The Basics**  
  1.1 [Hello World](https://github.com/ivanpointer/NuLog/wiki/1.1-Hello-World)  
  1.2 [Tags and Rules](https://github.com/ivanpointer/NuLog/wiki/1.2-Tags-and-Rules)   
  1.3 [Tag Groups](https://github.com/ivanpointer/NuLog/wiki/1.3-Tag-Groups)  
  1.4 [Meta Data](https://github.com/ivanpointer/NuLog/wiki/1.4-Meta-Data)  
  1.5 [Synchronous Logging](https://github.com/ivanpointer/NuLog/wiki/1.5-Synchronous-Logging)  
  1.6 [The Logger Factory](https://github.com/ivanpointer/NuLog/wiki/1.6-The-Logger-Factory)  
  1.7 [JSON Configuration Overview](https://github.com/ivanpointer/NuLog/wiki/1.7-JSON-Configuration-Overview)  
  1.8 [Runtime Configuration Overview](https://github.com/ivanpointer/NuLog/wiki/1.8-Runtime-Configuration-Overview)  
2. **Formatting Log Events: The Standard Layout**  
  2.1 [Introduction to Layouts](https://github.com/ivanpointer/NuLog/wiki/2.1-Introduction-to-Layouts)  
  2.2 [Anatomy of a Layout Parameter](https://github.com/ivanpointer/NuLog/wiki/2.2-Anatomy-of-a-Layout-Parameter)  
  2.3 [Conditional Parameters](https://github.com/ivanpointer/NuLog/wiki/2.3-Conditional-Parameters)  
  2.4 [Formatted Parameters](https://github.com/ivanpointer/NuLog/wiki/2.4-Formatted-Parameters)  
3. **Standard Targets**  
  3.1 [Trace Target](https://github.com/ivanpointer/NuLog/wiki/3.1-Trace-Target)  
  3.2 [Simple Console Target](https://github.com/ivanpointer/NuLog/wiki/3.2-Simple-Console-Target)  
  3.3 [Console Target](https://github.com/ivanpointer/NuLog/wiki/3.3-Console-Target)  
  3.4 [Text File Target](https://github.com/ivanpointer/NuLog/wiki/3.4-Text-File-Target)  
  3.5 [Email Target](https://github.com/ivanpointer/NuLog/wiki/3.5-Email-Target)  
4. **Appendix A: Legacy Logging Extension**  
  4.1 [Using the Legacy Logging Extension](https://github.com/ivanpointer/NuLog/wiki/4.1-Using-the-Legacy-Logging-Extension)  

## Extending NuLog
**Read First:** [Introduction to Extending NuLog](https://github.com/ivanpointer/NuLog/wiki/Introduction-to-Extending-NuLog)

It is very common for organizations to have unique and specific needs for logging.  NuLog was built from the ground-up with this in mind.  Step-by-step, I walk you through the different ways to extend, wrap and enhance NuLog without having to fork the core:

1. **Building a Simple Target**  
  1.1 [Basic Anatomy of a Target](https://github.com/ivanpointer/NuLog/wiki/1.1-Basic-Anatomy-of-a-Target)  
  1.2 [A Simple Target](https://github.com/ivanpointer/NuLog/wiki/1.2-A-Simple-Target)  
  1.3 [Making a Layout Target](https://github.com/ivanpointer/NuLog/wiki/1.3-Making-a-Layout-Target)  
2. **Building an "Advanced" Target: Adding a Splash of Color**  
  2.1 [Adding Color](https://github.com/ivanpointer/NuLog/wiki/2.1-Adding-Color)  
  2.2 [Adding Configuration](https://github.com/ivanpointer/NuLog/wiki/2.2-Adding-Configuration)  
  2.3 [Adding Meta Data](https://github.com/ivanpointer/NuLog/wiki/2.3-Adding-Meta-Data)  
  2.4 [Shutting Down the Target](https://github.com/ivanpointer/NuLog/wiki/2.4-Shutting-Down-the-Target)  
  2.5 [Asynchronous Logging in the Target](https://github.com/ivanpointer/NuLog/wiki/2.5-Asynchronous-Logging-in-the-Target)  
3. **Extending the Logger**  
  3.1 [Extending the Logger](https://github.com/ivanpointer/NuLog/wiki/3.1-Extending-the-Logger)  
4. **Meta Data Providers**  
  4.1 [Introduction to Meta Data Providers](https://github.com/ivanpointer/NuLog/wiki/4.1-Introduction-to-Meta-Data-Providers)  
  4.2 [Runtime Meta Data Providers](https://github.com/ivanpointer/NuLog/wiki/4.2-Runtime-Meta-Data-Providers)  
  4.3 [Static Meta Data Providers](https://github.com/ivanpointer/NuLog/wiki/4.3-Static-Meta-Data-Providers)  
5. **Configuration Extenders**  
  5.1 [Implementing a Configuration Extender](https://github.com/ivanpointer/NuLog/wiki/5.1-Implementing-a-Configuration-Extender)  
6. **Creating a Custom Layout**  
  6.1 [Creating a Custom Layout](https://github.com/ivanpointer/NuLog/wiki/6.1-Creating-a-Custom-Layout)  
7. **Creating a Custom Configuration Builder**  
  7.1 [Creating a Custom Configuration Builder](https://github.com/ivanpointer/NuLog/wiki/7.1-Creating-a-Custom-Configuration-Builder)  
8. **Creating Custom Extenders**  
  8.1 [Creating the Trace Listener Extender](https://github.com/ivanpointer/NuLog/wiki/8.1-Creating-the-Trace-Listener-Extender)  

## Other Documentation
1. [Architectural Decisions](https://github.com/ivanpointer/NuLog/wiki/Architectural-Decisions)