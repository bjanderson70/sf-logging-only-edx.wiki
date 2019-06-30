# Exception Handling
![ExceptionHandling](https://github.com/bjanderson70/sf-logging-only-edx/blob/master/imgs/exceptionhandling.png)

## Common Scenario
In production your code should be stable, well tested and functioning. However, sometimes that is not the case. For instance, you don’t run the debugger in production and you are not certain where things are failing.
This brings two aspects into play are (1) Exception Handling , and (2) Logging. These two aspects are common mechanisms, if handled correctly, which make debugging/triage, especially in production, efforts easier.
## Exception Handling 
Properly wrapping challenging code in a try/catch block is the first step. However, handling an exception with an exception handler is NOT always needed. The primary goal is to simplify exception handling and management of your application and/or layer boundaries. The information below provides a high-level view.
### High-Level Exception Scenario
In this bad scenario below an exception is caught but not handled.
```java
static void someFunction(String param1, Object param2)
{
    try {
        // do some work
        this.dowork(param1, param2);
             :
             :
    } catch (Exception excp) {
      // do nothing
    }
}
```
In the above scenario catching an exception without proper handling does not provide help when a problem arises. Sometimes methods/function that use a try/catch block will return a value that provides a clue; however, in non-return (void) methods, it leaves a gap. Instead, a simple change provides the better information.
```java
static void someFunction(String param1, Object param2)
{
    try {
        // do some work
        this.dowork(param1, param2);
    } catch (Exception excp) {
         accc_ApexRunEnvironmentSingleton.getInstance().exceptionHandler().process(excp);
    }
}
```
The above code illustrates the exception handler to process the exception. The processing of the exception could mean:
* Wrap the exception, log and throw wrapped exception,
* Replace the exception, log and throw new exception,
* Allow the exception to propagate back up by re-throwing,
* Just Log the exception and do not throw.

In the example given above, there are additional parameters to the exception handler; however, for simplicity (common scenario), the exception is logged and handled (but can be changed).

## Process or HandleException?
The Exception Handling block normally contains two methods (1) **process** and (2) *handleException**. Currently, **process** is the only method available. You use the **process** method to execute a method from your application, and have the block automatically perform management (such as, log and rethrowing of the exception). At this time, the more granular control over the process, _handleException_ method, has not yet been implemented (TBD).

## Using the Process Method
The Process method has several overloads that make it easy to support various functionalities. Typically, you will use the **process** method in one of the following ways:

* To execute a method that accepts the exception parameter (which executes a defined behaviour) :
```Java
try{
       :
     // some code
       :
   } catch (Exception excp){
      accc_ApexRunEnvironmentSingleton.getInstance().exceptionHandler().process(excp);
   }
```
* To execute a method that accepts the exception parameter and exception policy (enumeration) :
```Java
try{
       :
     // some code
       :
   } catch (Exception excp){
      accc_ApexRunEnvironmentSingleton.getInstance().exceptionHandler().process(excp,accc_ApexExceptionPolicyEnum.Data);
   }
```
The exception policy is used to help the handler determine if the exception should be translated into a business friendly exception or not. The default exception policy is **TOP**. The important point to take away is that a company can define what their behaviour should be and *ALWAYS* do the right thing. This takes the guess-work on what to do with an exception as well as provide the proper (consistent) error handling through-out.

## Exception Policy
Exception Policy is a demarcation of layers (Global/Top,Business, ServiceData, UI). Common techniques will use the demarcation to help the receiver determine how to handle the exception. For example, returning a raw exception in the UI/Presentation, is not a good practice. Instead, you would want to log and replace the exception with a non-obtrusive (secure conscious) message. Whereas, handling an exception in the data layer, you may log and re-throw the same exception to the higher layer (i.e. Service). The Service may take corrective actions (i.e. use a Circuit Breaker). There are many ways to handle this; the policy (enumeration) was use to provide better context. There are currently, **five** enumerations/policies defined.
1. **Top** -- Global layer (i.e. Common)
1. **UI** -- Presentation Layer
1. **Data** -- Data Layer
1. **Business** - Business Layer
1. **Service** -- Service Layer

## Additional Behavior
One of the defined steps in the default exception handler (though, not implemented) is to notify personnel,_notifyAppropriatePersonnel_. At the time of this writing this **protected virtual** method awaits a child implementation. The default concrete implementation, **accc_ApexExceptionHandler**, could be sub-classed by, i.e., **accc_ApexExceptionWithNotificationHandler**; then override the _notifyAppropriatePersonnel_ method to email/sms/?? the appropriate personnel. 

[Next / Logging](https://github.com/bjanderson70/sf-logging-only-edx/wiki/Logging)