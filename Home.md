![logo](https://github.com/bjanderson70/sf-logging-only-edx/blob/master/imgs/LoggingOnly.png)

Welcome to the SF Logging Only wiki!

### Version 0.9.6.1

## What is it?
The cross-cutting concerns/aspects consist of security, exception handling, logging, etc. These aspects transcend into other concerns (i.e., layers). In a simple layered architecture you have three common layers: Presentation, Business and Data. The cross-cutting concerns are applicable throughout the architecture layers and it affects the entire application. For example, logging, exception handling are the concerns which are needed in almost every module of an application, hence they are cross-cutting concerns.

## What is the value?
Without some framework, or extensible tools, cross-cutting concerns are piecemeal, forgotten, or a hodgepodge of incongruous parts.Development often forgets these aspects because it is boring or just an after-thought. When you do need these aspects you patch only a portion or where there is a problem; but not consistently through-out. The foundations become tenuous and left neglected.

The value lies in being consistent, reliable, reusable and flexible; understanding one size does not fit all.

## Why do it?
In many object oriented languages you will find solid (non-SF) frameworks which support these aspects. For example, Java’s _Spring_, _Hibernate_, C#’s _Spring.Net, Ninject, just to name a few.  However, I did not find a singular Apex framework for just cross-cutting concerns. I found some aspects but not dedicated to JUST cross-cutting concerns. Second, I consider these aspects as core/foundational; where others may consider them … boring or lesser value.

**A**pex **C**ross-**C**utting **C**oncerns (_ACCC_) attempts to provide functionality that is more arduous in Apex than in other **STOOLs** (Static Object Oriented Languages). The goal was to apply [SOLID](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design)) principles for flexibility with the flavor of Dependency Injection [DI] and Inversion of Control (IoC). Hopefully, you will find this to be true.

## How does it works?
First, if you look to the right side you will see a number of pages that will walk you thru usage ( logging, exception handling, etc.). These pages are there to help guide you through the different elements. At the bottom of each page is a link to the next section. But, navigate as needed but be aware you can easily jump around via the side-bar to your right.

Defining a set of common interfaces and custom metadata within the _CCC_ framework allows one to change/augment aspects at different levels/granularity.The best way to understand the value is with a concrete example.

For example, if we look at a common concern, such as **Logging**, one can see the two values eluded to earlier. First, there is the logging interface, **ILogger**. This interface allows a myriad of logging behavior (sub-types). For example, Logging supports five different functionalities (sub-types):

1. Logging to System.Debug (_**accc_ApexLogging**->accc_ILogger_)
1. Logging to a custom object, Application_Log (_**accc_ApexObjectLogging** -> accc_ApexLogging_)
1. Logging via Platform Events (_**accc_ApexPublishEventLogger**->accc_ApexLogging_)
1. Turning off Logging (_**accc_ApexNoOpLogger**->accc_ApexLogging_)
1. Logging to a Big object, (_**accc_ApexBigObjectLogging** -> accc_ApexObjectLogging_)

![logging](https://github.com/bjanderson70/sf-logging-only-edx/blob/master/imgs/logging.png)

Second, there is the use of custom metadata (run-time configuration). CCC framework uses two important aspects, **(1)** an Object Factory (_accc_ApexObjectFactory_) and **(2)** a Runtime environment (_accc_ApexBaseRuntimeEnvironment_). These two classes (which also have a defined interface) allow one to seed (via a custom metadata object) the object factory with the supported interface. 
You can change the run-time behavior of Logging in different run-time environments. At this time, _CCC_ supports three run-time environments:

* **Debug** (i.e. Are you in a sandbox?)
* **Test** (i.e., Are you running in a Test (**Test.isRunning**)?)
* **Production** (neither item 1 nor 2)

Thus, in a **production** environment you may want to log to the application-log object, but in **debug** environment you want to log to the System Debug Log using the **SAME** code. Changing the custom metadata this can be done easily.

Some may consider this over-indulgence; however, I have found the behavior needed to change when debugging, testing or in production (without code changes).

[Next / Scenario](https://github.com/bjanderson70/sf-logging-only-edx/wiki/Scenario-Walkthru-(Logging))