# Common
![Common](https://github.com/bjanderson70/sf-logging-only-edx/blob/master/imgs/common.png)

Common class utilities/helpers as well as yet to be determine future items. The table below outlines their purpose and may provide sample usage.

| Name | Description | Usage |
| - | - | - |
| **accc_NameValuePair** | Map of name/value pair, ie. Map<String, Object> |
| **accc_StopWatch** | simple stop watch |
| **accc_MessageTransformation** | transforms one type to another |accc_Log__e loge = new accc_Log__e(Message__c = 'hi'); <br> AcccApplicationLog__c apl = accc_MessageTransformation.translate(loge);|
| **accc_ApexPreviousTransactionResult**| handler for previous transaction | Database.SaveResult[] srList =Database.insert(accts, false);<br>accc_IPreviousTransactionResult trans = new accc_ApexPreviousTransactionResult(srList);<br>Boolean result = trans.processErrors(true);|
| **accc_ApexTestJSONDataFallback**| test values for JSON fallback resources|accc_IFallbackResources  fallback = new accc_ApexTestJSONDataFallback ();<br>Map<String, Object> nvPair = fallback.toMap();|
| **accc_ApexPlatformEventDispatcher** | wrapper for invoking platform event handler |accc_IApexPlatformEventHandler iplatEvt = new accc_LogPlatformEventHandler();<br>accc_ApexPlatformEventDispatcher.run(iplatEvt);|
| **accc_ApexUtilities**| commonly used Apex utilities |accc_ApexUtilities.isSandbox();|
| **accc_IPreviousTransactionResult**| interface for accc_ApexPreviousTransactionResult |
| **accc_IFallbackResources**| interface for fallback resources |
| **accc_IConfigurationProvider**| interface for configuration resources|
| **accc_ApexApplicationException**| the framework exception |
| **accc_VirtualCustomSettings**| a provider to custom settings | accc_VirtualCustomSettings settings = new accc_VirtualCustomSettings();<br><br>if ( settings.useCachingStrategy() ) { Object res=settings.caching('cache-key');<br> // do something...}|

[Next / Examples](https://github.com/bjanderson70/sf-logging-only-edx/wiki/Examples)