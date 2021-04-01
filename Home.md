**Welcome to Boxalino SDK library.**

With the use of the library you can:
1. create data indexes for a given account
2. integrate Boxalino recommendation features

## Data Integration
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


## Boxalino Accounts 
Upon request, a Boxalino client can have up to 2 accounts - one for **production** and one for **development**. 

Each account can be used on 2 different environments, as follows:
* live & staging (mirror of the live) - the production account
* development & local (for developers) - the development account.

A Boxalino account has optimization & integration configurations (WPOs, facets, narratives, etc). These are configurable by the client in [Intelligence Admin](https://intelligence.bx-cloud.com/). 

### Integration Recommandations
The stage&production are using the production account. The difference between each is the data index (in your configurations - isDev:false or isDev:true):
- stage: isDev = true
- production: isDev = false

This requires that both stage server and production have same data structure (product attributes).

The development account (when provided) are used for testing purposes. Once a feature has been tested, it can be deployed (copied) to the production account. Please check with your Boxalino contact when this needs to be achieved.

## Integration Samples
Review the QA library
https://github.com/boxalino/boxalino-client-QA-php