# BuiltByBitApi.GetV2AnalyticsTable200ResponseData

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rows** | **[{String: Object}]** | The page of rows, each keyed by column ID. | [optional] 
**generating** | **Boolean** | Whether the data is still being generated, in which case the rows may be incomplete. | [optional] 
**columns** | [**{String: AnalyticColumns1}**](AnalyticColumns1.md) | The columns of a table analytic, keyed by column ID. Empty for analytics which don&#39;t support tables. | [optional] 
**label** | **String** |  | [optional] 
**period** | [**AnalyticPeriod**](AnalyticPeriod.md) |  | [optional] 
**stats** | [**ListStats**](ListStats.md) |  | [optional] 


