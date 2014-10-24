**_Under Construction!_** Thank you for your patience!

## Standard Implementation
This guide exists to instruct developers who wish to implement NuLog in their application in doing so.  Samples for these sections are included in the source code, in the "NuLog.Samples" project.  Let's dig in:

1. **The Basics**  
  1.1 [Hello World](https://github.com/ivanpointer/NuLog/wiki/1.1-Hello-World)  
  1.2 [Tags](https://github.com/ivanpointer/NuLog/wiki/1.2-Tags)  
  1.3 [Rules]  
  1.4 [Synchronous Logging]  
  1.5 [Meta Data]  
2. **The Standard Layout**  
  2.1 [What are Layouts?]  
  2.2 [The Anatomy of a Layout Parameter]  
  2.3 [Conditional Parameters]  
  2.4 [Formatted Parameters]  
3. **Standard Targets**  
  3.1 [Trace]  
  3.2 [Simple Console]  
  3.3 [Console]  
  3.4 [Text File]  
  3.5 [Email]  
4. **Tag Groups**  
  4.1 [Tag Groups]  
5. **Meta Data Providers**  
  5.1 [Runtime Meta Data Providers]  
  5.2 [Static Meta Data Providers]  
6. **Creating Advanced Rules**  
  6.1 [The Final Flag]  
7. **Appendix A: Legacy Logging Extension**  
  7.1 [Using the Legacy Logging Extension]

## Creating Custom Targets
It is very common for organizations to need to create a custom target.  NuLog was built from the ground-up with this in mind.  Step-by-step, I walk you through building and implementing a custom target for NuLog:

8. Build the Target  
  8.1 