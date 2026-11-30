# BuiltByBitApi.Analytic

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **String** |  | [optional] 
**desc** | **String** |  | [optional] 
**graph** | **Boolean** | Whether or not this analytic can be requested via the /v2/analytics/graph endpoint. | [optional] 
**single** | **Boolean** | Whether or not this analytic can be requested via the /v2/analytics/single endpoint. | [optional] 
**table** | **Boolean** | Whether or not this analytic can be requested via the /v2/analytics/table endpoint. | [optional] 
**pie** | **Boolean** | Whether or not this analytic can be requested via the /v2/analytics/pie endpoint. | [optional] 
**funnel** | **Boolean** | Whether or not this analytic can be requested via the /v2/analytics/funnel endpoint. | [optional] 
**columns** | [**{String: AnalyticColumns1}**](AnalyticColumns1.md) | The columns of a table analytic, keyed by column ID. Empty for analytics which don&#39;t support tables. | [optional] 
**filters** | [**{String: AnalyticFiltersValue}**](AnalyticFiltersValue.md) |  | [optional] 


