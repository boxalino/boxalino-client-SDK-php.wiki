**Welcome to Boxalino SDK library.**

With the use of the library you can:
1. create data indexes for a given account
2. integrate Boxalino recommendation features

### Data Integration
With the use of Boxalino, there are the following data indexes available:
1. production
2. development

This is decided based on the **isDev** flag set for the exporter:
 - [integration sample](https://github.com/boxalino/boxalino-client-QA-php/blob/master/examples/backend_data_basic.php#L20)
 - [SDK - for data integration](https://github.com/boxalino/boxalino-client-SDK-php/blob/master/lib/BxData.php#L29)
 - [SDK - for request client](https://github.com/boxalino/boxalino-client-SDK-php/blob/master/lib/BxClient.php#L77)

**A few restrictions apply:**

* there should be no configuration differences between data indexes (ex: same fields definitions)
* the production data index has priority over the development data index. This means that the exporter must be configured at different times if both indexes are active on the account.


### Integration Samples
Review the QA library
https://github.com/boxalino/boxalino-client-QA-php

### Boxalino Accounts 
As a practice, upoin request, a Boxalino client can have up to 2 accounts - one for **production** and one for **development**. 

Each account can be used on 2 different environments, as follows:
* live & staging (mirror of the live) - the production account
* development & local (for developers) - the development account.

The difference between each is the data index (in your configurations - dev:false or dev:true)
the Boxalino account has optimization & integration configurations (WPOs, facets, etc). which are configurable by the client in Intelligence Admin. this is why staging & live use one account - to test same optimization logic&configurations.