# Factory and Runtime
![Factory and Runtime](https://github.com/bjanderson70/sf-logging-only-edx/blob/master/imgs/factory.png)
The Factory and Run-time classes are the glue of the framework. The most salient classes are :
* _accc_ApexObjectFactory_ - responsible for loading the configuration and supplying functions to create and insert
* _accc_ApexRunEnvironmentSingleton_ - responsible for supporting the common interface contract

## accc_ApexObjectFactory 
This concrete class inherits from _accc_IApexFactory_. The basic methods are _create_ and _add_. The concrete classes that support the interfaces are loaded via _initializeBase_.

```
  private void initializeBase() {

        // this is static data, grab it ONCE (accc_ApexObjectFactory.theObjectCollection already created)
        if (  accc_ApexObjectFactory.theObjectCollection.size() == 0 ) {
            // what environment we are working in ('debug','production',etc)
            String environment = accc_ApexEnvironment.getEnvironment();
            // don't use singleton, 'accc_ApexRunEnvironmentSingleton' chicken-egg issue
            // Our DAO manager of configuration data
            accc_CrossCuttingConfigMgr configMgr =  new accc_CrossCuttingConfigMgr(environment);
            // if we have the cc configuration manager, let us get all the creators
            List<accc_ApexClassInstanceMgr> items = configMgr.getInstanceCreators() ;
            // add these creators to our static lookup (this should probably clone the collection!)
            for (accc_ApexClassInstanceMgr classInstance : items) {
                this.addToCollection(classInstance);
            }
        }

    } // end of initializeBase
```
 The concrete class uses __accc_CrossCuttingConfigMgr_ is responsible for pulling in the custom metadata, and creating the instance creators. Instance creators (i.e. auto-pointer) encapsulate the functionality to instantiate a class. A _accc_ApexClassInstanceMgr _ holds the interface name, class name, reference name. The lookup uses either the reference name or the class name. __accc_CrossCuttingConfigMgr_  uses fallback resources to ensure the interface applies to the proper concrete class. This is important because *accc_ApexRunEnvironmentSingleton* which uses accc_ApexObjectFactory (Has-A) only returns interfaces.

## accc_ApexRunEnvironmentSingleton
As the name denotes, this class follows a singleton pattern and supports the cross-cutting apex run-time. One would use the static method, **getInstance** to get the _accc_IApexRunEnvironment_. For example, various cross-cutting concerns can be called via:
```
// the logger
accc_ILogger logger = accc_ApexEnvironment.getRuntimeEnvironment().logger();
// provides the ability to add new lookups or create from exisiting ones
accc_IApexFactory ofactory = accc_ApexRunEnvironmentSingleton.getInstance().objectFactory();
// provides exception handling , i.e. process 
accc_IApexExceptionHandler handler = accc_ApexRunEnvironmentSingleton.getInstance().exceptionHandler();
// holds key/value pairs, associated w/ Custom Settings
accc_IConfigurationProvider provider = accc_ApexRunEnvironmentSingleton.getInstance().provider();
```
The above provides the ability to get the cross-cutting interface; though, the one you would use the most is the logging, provider and exception handling. The caching is wrapped in **accc_ApexCacheMgr**.

## Available Cross-Cutting Behavior
Below are the available interfaces supported by the Cross-Cutting Concerns:

| Interface| Description|
| - | - |
| accc_IApexFactory | responsible for create and add of concrete classes |
| accc_IConfigurationProvider | responsible for configuration/resources (name/value pairs) , i.e., Custom Setting |
| accc_ILogger | responsible for logging |
| accc_IFallbackResources | responsible for fallback resources. These are predefined values that allow one to fallback gracely to |
| accc_IApexExceptionHandler | responsible for handling exception |
| accc_IPreviousTransactionResult | responsible for handling previous transaction results ( error, logging, etc.) |

## accc_CrossCuttingConfigMgr
Manages the cross cutting concerns via custom MDT. The Configuration is broken down as follows (name/value pairs), and subject to augmentation:
 ```
        Label (Category) --> name/value pairs:
 
                   Exception Handling Class, Value
                   Fallback Resources Class, Value
                   Logging Class, Value
 
        Where Label is the category such as 'debug', 'production', etc.
 
        The ASSUMPTION is that the following is true:
 
 
           Exception Handling Class inherits from _accc_IExceptionHandler_,
           Fallback Resources Class inherits from _accc_IFallbackResources_,
           Logging Class inherits from _accc_ILogger_
 
       For example, using a reference-name/concrete-class pair
 
       'debug' --> map <string,string> :
     
                                       'loggerClass': 'accc_ApexLogger'
                                           :
                                           :
       'production' --> map <string,string> :
   
                                       'loggerClass': 'accc_ApexNoOpLogger'
                                           :
                                           :
 
               :
```

[Next / Data Model Classes](https://github.com/bjanderson70/sf-logging-only-edx/wiki/Data-Model-Classes)