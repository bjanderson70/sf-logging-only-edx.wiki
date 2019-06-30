# Data Model Classes
![Data Model Classes](https://github.com/bjanderson70/sf-logging-only-edx/blob/master/imgs/datamodeling.png)
The Data model encapsulates the custom metadata types. This will allow easier maintenance and change to the underlying implementation (think View-Model, DAO).

The salient classes are:
* _accc_CrossCuttingConfigMgr_ : provides a wrapper around the configuration information
* _accc_CrossCuttingUtilityDataModel_ : defines the cross-cutting classes
* _accc_CrossCuttingConfigDataModel_ : cross-cutting configuration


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
          Fallback Resources Class inherits from _accc_IFallbackResources_
          Logging Class inherits from _accc_ILogger_
 
      For example,
 
      'debug' --> map <string,string> :
                                      'loggerClass': 'accc_ApexLogger'
                                          :
                                          :
      'production' --> map <string,string> :
                                      'loggerClass': 'accc_ApexObjectLogger'
                                          :
                                          :
 
```
## accc_CrossCuttingUtilityDataModel
External representation of the data utility metadata. Providing a
 * wrapper around the internal data mapper allows one to vary the metadata w/o having to change ALL dependencies. [Added layer of indirection to adjust for change]
The DAO looks like:
```
public class CrossCuttingUtilityInformation extends accc_BaseMdtDataModel.BaseDataModelInformation {

        public boolean assertTypeIsSoft;
        public String environmentClass;
        public integer maxNumberOfItemsInChunks;
        public boolean triggersAreEnable;
        public LoggingLevel loglevel;
        public boolean showCrossCuttingConcernsInfo;
        public boolean traceFlagOn;

    }// end of CrossCuttingUtilityInformation
```
## accc_CrossCuttingConfigDataModel
This model holds the classes (concrete). The data model defines the following DAO:
```
//
// NOTE: In the future this may change to just be a Map<String,String> as this may be too brittle
//
CrossCuttingConfigInformation extends accc_BaseMdtDataModel.BaseDataModelInformation {
 
        public String exceptionHandlerClass;
        public String fallbackResourcesClass;
        public String loggingClass;
        public String logFormatterClass;
        public String configurationClass;
        public String exceptionFormatterClass;
        public String exceptionPolicyHandlerClass;
        public String previousTransactionResultResourceClass;
        public String runtimeEnvironmentClass;
        public String factoryClass;

    } // end of CrossCuttingConfigInformation
```

[Next / Common](https://github.com/bjanderson70/sf-logging-only-edx/wiki/Common)