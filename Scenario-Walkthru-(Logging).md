## High-Level Flow of the Runtime Environment (Logging)

The framework relies on interfaces and custom metadata type to control behavior. In this scenario, the developer is asked to log/write information in their function/method as follows:

* In the test environment write to the Debug Log. 
* In debug environment, write to the Application Log (custom object).
* In production, do not write information (no-op).

Most developers would be writing specific code with entangled logic; making it tightly coupled, difficult to maintain, with no reuse, no consistency and error-prone. However, with the use of the CCC framework, you write it ONCE (the same way).
![Sample Log](https://github.com/bjanderson70/sf-logging-only-edx/blob/master/imgs/sample_log.jpg)

***
### SIDE-NOTE
It should be noted, I added some _syntactic sugar_, as you could have also just used **accc_ApexUtilities.log(...)** as this wraps the the underlying methods which get the current environment and logger. Thus, **accc_ApexEnvironment.getRuntimeEnvironment().logger().write(...)** === **accc_ApexUtilities.log(...)**. In addition, it is overloaded, to support _String_ and _Exception_ ,i.e., **accc_ApexUtilities.log(String)** and **accc_ApexUtilities.log(Exception)**; where the latter, will also process the exception (which can be overridden).
***
The above code, can work the same but different results; due to inheritance and custom metadata types. Here is how:
1. _ApexRunEnvironmentSingleton_ uses a runtime environment, _accc_ApexBaseRuntimeEnvironment_ which inherits from _accc_IApexRunEnvironment_. 
1. The runtime environment uses a factory, _accc_ApexObjectFactory_, to define/load the cross-cutting behavior.
1. The cross-cutting behavior, is extracted from the custom metadata type (**Apex Code Configurations**) via the _accc_CrossCuttingConfigMgr_. 

The _accc_CrossCuttingConfigMgr_ class determines which environment (production, test, debug) and reads the data that defines which concrete class to support logging.
In the custom metadata type below (Apex Code Configurations), three environments (based on the ‘Label’) are defined with three different loggers (see the red outlined below). The three loggers have different behavior, 
1.	[**DEBUG**] _accc_ApexObjectLogger_, writes to the Application Log object, 
2.	[**PROD**] _accc_ApexNoOpLogger_, does not write anything (no-op), 
3.	[**TEST**] _accc_ApexLogger_, writes to the system.debug log.

![Apex Code Configuration](https://github.com/bjanderson70/sf-logging-only-edx/blob/master/imgs/apex_config_mdt.jpg)
![Run-time UML Diagram](https://github.com/bjanderson70/sf-logging-only-edx/blob/master/imgs/runtime_interaction.jpg)

If the behavior needs to be different you can change the associated concrete class in the custom metadata type. For example, in the above scenario, there could be a use case to publish and log events. This can easily be accomplished by using the logger, _accc_ApexPublishEventLogger_, which publishes log events (accc_Log_e). Note, there is currently a subscriber that will catch the log event and write to the application-log object.



![Platform Event Log UML Diagram](https://github.com/bjanderson70/sf-logging-only-edx/blob/master/imgs/platform_evt_log.jpg)

If you notice, the new logger inherited from _accc_ApexLogger_. You should do this for **ALL** loggers. There are two reasons. First, if the child fails to write, default to the parent (i.e. _super_). Second, reuse the parent as it has already been tested and all you have to override is the _write_ methods. Which will make testing a lot simpler!

[Next / How-to-use](https://github.com/bjanderson70/sf-logging-only-edx/wiki/Quick---How-to-Use---Examples)