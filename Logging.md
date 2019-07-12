# Logging
![Logging](https://github.com/bjanderson70/sf-logging-only-edx/blob/master/imgs/logging.png)

First, all loggers inherent from the logging interface, **ILogger**. There are currently _five_ Logging behaviours

1. Logging to System.Debug (_**accc_ApexLogging**->accc_ILogger_)
1. Logging to a custom object, Application_Log (_**accc_ApexObjectLogging** -> accc_ApexLogging_)
1. Logging via Platform Events (_**accc_ApexPublishEventLogger**->accc_ApexLogging_)
1. Turning off Logging (_**accc_ApexNoOpLogger**->accc_ApexLogging_)
1. Logging to a Big object, (_**accc_ApexBigObjectLogging** -> accc_ApexObjectLogging_)

Which logger used depends upon the configuration; defined in the custom metadata,
[accc_Apex_Code_Configuration__mdt](https://github.com/bjanderson70/sf-logging-only-edx/wiki/Custom-Metadata-Type). 

In addition, you can change the run-time behavior of Logging. At this time, _CCC_ supports three run-time environments:

* **Debug** (i.e. Are you in a sandbox?)
* **Test** (i.e., Are you running in a Test (**Test.isRunning**)?)
* **Production** (neither item 1 nor 2)
## Tracing
The loggers have the ability invoke tracing. Tracing is a feature that can be enabled or disabled and comes in handy when writing sentinels. For example,

```
//
// The trace in the CCC code is can be turned off via ShowCC flag (see custom metadata).
//
private string getCachePartition(String category, String label) {
	String partition = accc_ApexConstants.DefaultCachePartitionName_s;
	accc_DataCachingDataModel.CacheInformation info = this.cacheInformation(category, label);
	accc_ApexEnvironment.getRuntimeEnvironment().logger().trace('Entered');
	if ( info != null ) {
		partition = info.cachePartition;
	}
	accc_ApexEnvironment.getRuntimeEnvironment().logger().trace('Exited, partition=' + partition);
	return partition;
} // end of getPartition
```

If you writing the system debug log you will see the stack trace as well. For example, selecting a LogLevel of _Finest_ (custom metadata[AcccCrossCuttingUtilityData__mdt](https://github.com/bjanderson70/sf-logging-only-edx/wiki/Custom-Metadata-Type)), you will see the following information in the log.
![trace-finest](https://github.com/bjanderson70/sf-logging-only-edx/blob/master/imgs/cache_finest_level_detail.png)
The above granularity applies to the following LogLevel: _INTERNAL_, _ERROR_ and _FINEST_ 

The granularity of information per LogLevel is a follows:

1. **INTERNAL**, **ERROR** and **FINEST** : contains LogLevel, Class Name, Method Name, Line Number, User-Messsage, Start Time, Start Time (Long), Stack trace
1. **FINER** : contains LogLevel, Class Name, Method Name, Line Number, User-Messsage,Stack trace
1. **FINE** : contains LogLevel, Class Name, Method Name, Line Number, User-Messsage
1. **DEBUG** : contains LogLevel, Class Name, Method Name, User-Messsage
1. None of the above : contains LogLevel, User-Messsage

## Behavior change
As mentioned above there are five behaviors defined. User can defined new behaviors via inheritance. If there is a need to add new behavior, follow the other implementations such as **accc_ApexPublishEventLogger** or **accc_ApexObjectLogging**.

## Run-time change
The run-time behavior is changed via configuration as defined on this page [Use of Custom Metadata Type](https://github.com/bjanderson70/sf-logging-only-edx/wiki/Custom-Metadata-Type). 

[Next / Caching](https://github.com/bjanderson70/sf-logging-only-edx/wiki/Caching)