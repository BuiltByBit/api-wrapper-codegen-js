# BuiltByBitApi.AnalyticsApi

All URIs are relative to *https://api.builtbybit.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getV2Analytics**](AnalyticsApi.md#getV2Analytics) | **GET** /v2/analytics | Fetch a list of analytics definitions
[**getV2AnalyticsFunnel**](AnalyticsApi.md#getV2AnalyticsFunnel) | **GET** /v2/analytics/funnel | Fetch an analytics funnel
[**getV2AnalyticsGraph**](AnalyticsApi.md#getV2AnalyticsGraph) | **GET** /v2/analytics/graph | Fetch analytics graph data
[**getV2AnalyticsPie**](AnalyticsApi.md#getV2AnalyticsPie) | **GET** /v2/analytics/pie | Fetch an analytics pie chart
[**getV2AnalyticsSingle**](AnalyticsApi.md#getV2AnalyticsSingle) | **GET** /v2/analytics/single | Fetch a single analytics value
[**getV2AnalyticsTable**](AnalyticsApi.md#getV2AnalyticsTable) | **GET** /v2/analytics/table | Fetch an analytics table



## getV2Analytics

> GetV2Analytics200Response getV2Analytics()

Fetch a list of analytics definitions

### Example

```javascript
import BuiltByBitApi from 'built_by_bit_api';
let defaultClient = BuiltByBitApi.ApiClient.instance;
// Configure API key authorization: token
let token = defaultClient.authentications['token'];
token.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//token.apiKeyPrefix = 'Token';

let apiInstance = new BuiltByBitApi.AnalyticsApi();
apiInstance.getV2Analytics((error, data, response) => {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
});
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**GetV2Analytics200Response**](GetV2Analytics200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## getV2AnalyticsFunnel

> GetV2AnalyticsFunnel200Response getV2AnalyticsFunnel(analytic, opts)

Fetch an analytics funnel

Only analytics with &#x60;funnel&#x60; &#x3D; true are supported.

### Example

```javascript
import BuiltByBitApi from 'built_by_bit_api';
let defaultClient = BuiltByBitApi.ApiClient.instance;
// Configure API key authorization: token
let token = defaultClient.authentications['token'];
token.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//token.apiKeyPrefix = 'Token';

let apiInstance = new BuiltByBitApi.AnalyticsApi();
let analytic = "analytic_example"; // String | The ID of the analytic to fetch.
let opts = {
  'period': "period_example", // String | The time period to fetch data over.
  'filters': null, // Array | A set of filters which may be used for the analytic.
  'startDate': "startDate_example", // String | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
  'endDate': "endDate_example" // String | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
};
apiInstance.getV2AnalyticsFunnel(analytic, opts, (error, data, response) => {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
});
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **analytic** | **String**| The ID of the analytic to fetch. | 
 **period** | **String**| The time period to fetch data over. | [optional] 
 **filters** | [**Array**](.md)| A set of filters which may be used for the analytic. | [optional] 
 **startDate** | **String**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] 
 **endDate** | **String**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] 

### Return type

[**GetV2AnalyticsFunnel200Response**](GetV2AnalyticsFunnel200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## getV2AnalyticsGraph

> GetV2AnalyticsGraph200Response getV2AnalyticsGraph(opts)

Fetch analytics graph data

### Example

```javascript
import BuiltByBitApi from 'built_by_bit_api';
let defaultClient = BuiltByBitApi.ApiClient.instance;
// Configure API key authorization: token
let token = defaultClient.authentications['token'];
token.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//token.apiKeyPrefix = 'Token';

let apiInstance = new BuiltByBitApi.AnalyticsApi();
let opts = {
  'analytics': null, // Array | A list of analytic IDs to fetch data for.
  'period': "period_example", // String | The time period to fetch data over.
  'grouping': "'daily'", // String | How data points are grouped over the period.
  'filters': null, // Array | A set of filters which may be used for the analytics.
  'startDate': "startDate_example", // String | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
  'endDate': "endDate_example" // String | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
};
apiInstance.getV2AnalyticsGraph(opts, (error, data, response) => {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
});
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **analytics** | [**Array**](.md)| A list of analytic IDs to fetch data for. | [optional] 
 **period** | **String**| The time period to fetch data over. | [optional] 
 **grouping** | **String**| How data points are grouped over the period. | [optional] [default to &#39;daily&#39;]
 **filters** | [**Array**](.md)| A set of filters which may be used for the analytics. | [optional] 
 **startDate** | **String**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] 
 **endDate** | **String**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] 

### Return type

[**GetV2AnalyticsGraph200Response**](GetV2AnalyticsGraph200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## getV2AnalyticsPie

> GetV2AnalyticsPie200Response getV2AnalyticsPie(analytic, opts)

Fetch an analytics pie chart

Only analytics with &#x60;pie&#x60; &#x3D; true are supported.

### Example

```javascript
import BuiltByBitApi from 'built_by_bit_api';
let defaultClient = BuiltByBitApi.ApiClient.instance;
// Configure API key authorization: token
let token = defaultClient.authentications['token'];
token.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//token.apiKeyPrefix = 'Token';

let apiInstance = new BuiltByBitApi.AnalyticsApi();
let analytic = "analytic_example"; // String | The ID of the analytic to fetch.
let opts = {
  'period': "period_example", // String | The time period to fetch data over.
  'filters': null, // Array | A set of filters which may be used for the analytic.
  'startDate': "startDate_example", // String | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
  'endDate': "endDate_example" // String | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
};
apiInstance.getV2AnalyticsPie(analytic, opts, (error, data, response) => {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
});
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **analytic** | **String**| The ID of the analytic to fetch. | 
 **period** | **String**| The time period to fetch data over. | [optional] 
 **filters** | [**Array**](.md)| A set of filters which may be used for the analytic. | [optional] 
 **startDate** | **String**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] 
 **endDate** | **String**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] 

### Return type

[**GetV2AnalyticsPie200Response**](GetV2AnalyticsPie200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## getV2AnalyticsSingle

> GetV2AnalyticsSingle200Response getV2AnalyticsSingle(opts)

Fetch a single analytics value

### Example

```javascript
import BuiltByBitApi from 'built_by_bit_api';
let defaultClient = BuiltByBitApi.ApiClient.instance;
// Configure API key authorization: token
let token = defaultClient.authentications['token'];
token.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//token.apiKeyPrefix = 'Token';

let apiInstance = new BuiltByBitApi.AnalyticsApi();
let opts = {
  'analytics': null, // Array | A list of analytic IDs to fetch data for.
  'period': "period_example", // String | The time period to fetch data over.
  'filters': null, // Array | A set of filters which may be used for the analytics.
  'startDate': "startDate_example", // String | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
  'endDate': "endDate_example" // String | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
};
apiInstance.getV2AnalyticsSingle(opts, (error, data, response) => {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
});
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **analytics** | [**Array**](.md)| A list of analytic IDs to fetch data for. | [optional] 
 **period** | **String**| The time period to fetch data over. | [optional] 
 **filters** | [**Array**](.md)| A set of filters which may be used for the analytics. | [optional] 
 **startDate** | **String**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] 
 **endDate** | **String**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] 

### Return type

[**GetV2AnalyticsSingle200Response**](GetV2AnalyticsSingle200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## getV2AnalyticsTable

> GetV2AnalyticsTable200Response getV2AnalyticsTable(analytic, opts)

Fetch an analytics table

Only analytics with &#x60;table&#x60; &#x3D; true are supported.

### Example

```javascript
import BuiltByBitApi from 'built_by_bit_api';
let defaultClient = BuiltByBitApi.ApiClient.instance;
// Configure API key authorization: token
let token = defaultClient.authentications['token'];
token.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//token.apiKeyPrefix = 'Token';

let apiInstance = new BuiltByBitApi.AnalyticsApi();
let analytic = "analytic_example"; // String | The ID of the analytic to fetch.
let opts = {
  'period': "period_example", // String | The time period to fetch data over.
  'filters': null, // Array | A set of filters which may be used for the analytic.
  'startDate': "startDate_example", // String | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
  'endDate': "endDate_example", // String | Only respected when 'period' = 'custom_range', in the format 'YYYY-MM-DD'.
  'page': 56, // Number | The page number/offset to return items for.
  'perPage': 25 // Number | The number of items per page to return.
};
apiInstance.getV2AnalyticsTable(analytic, opts, (error, data, response) => {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
});
```

### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **analytic** | **String**| The ID of the analytic to fetch. | 
 **period** | **String**| The time period to fetch data over. | [optional] 
 **filters** | [**Array**](.md)| A set of filters which may be used for the analytic. | [optional] 
 **startDate** | **String**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] 
 **endDate** | **String**| Only respected when &#39;period&#39; &#x3D; &#39;custom_range&#39;, in the format &#39;YYYY-MM-DD&#39;. | [optional] 
 **page** | **Number**| The page number/offset to return items for. | [optional] 
 **perPage** | **Number**| The number of items per page to return. | [optional] [default to 25]

### Return type

[**GetV2AnalyticsTable200Response**](GetV2AnalyticsTable200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

