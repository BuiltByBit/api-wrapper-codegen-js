# BuiltByBitApi.ResourcesCreatorAddonsApi

All URIs are relative to *https://api.builtbybit.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**getV2ResourcesCreatorAddons**](ResourcesCreatorAddonsApi.md#getV2ResourcesCreatorAddons) | **GET** /v2/resources/creator/addons | Fetch a list of your resources&#39; addons
[**getV2ResourcesCreatorAddonsLicenses**](ResourcesCreatorAddonsApi.md#getV2ResourcesCreatorAddonsLicenses) | **GET** /v2/resources/creator/addons/licenses | Fetch a list of your addons&#39; licenses
[**postV2ResourcesCreatorAddonsUpdate**](ResourcesCreatorAddonsApi.md#postV2ResourcesCreatorAddonsUpdate) | **POST** /v2/resources/creator/addons/update | Post an addon update



## getV2ResourcesCreatorAddons

> GetV2ResourcesCreatorAddons200Response getV2ResourcesCreatorAddons(opts)

Fetch a list of your resources&#39; addons

### Example

```javascript
import BuiltByBitApi from 'built_by_bit_api';
let defaultClient = BuiltByBitApi.ApiClient.instance;
// Configure API key authorization: token
let token = defaultClient.authentications['token'];
token.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//token.apiKeyPrefix = 'Token';

let apiInstance = new BuiltByBitApi.ResourcesCreatorAddonsApi();
let opts = {
  'resourceIds': null, // Array | A comma-separated list of resource IDs to filter on. No filter is applied if empty.
  'page': 56, // Number | The page number/offset to return items for.
  'perPage': 25, // Number | The number of items per page to return.
  '_with': "_with_example" // String | A comma-separated list of supported 'with hints'. See model & endpoint-level docs for more info.
};
apiInstance.getV2ResourcesCreatorAddons(opts, (error, data, response) => {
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
 **resourceIds** | [**Array**](.md)| A comma-separated list of resource IDs to filter on. No filter is applied if empty. | [optional] 
 **page** | **Number**| The page number/offset to return items for. | [optional] 
 **perPage** | **Number**| The number of items per page to return. | [optional] [default to 25]
 **_with** | **String**| A comma-separated list of supported &#39;with hints&#39;. See model &amp; endpoint-level docs for more info. | [optional] 

### Return type

[**GetV2ResourcesCreatorAddons200Response**](GetV2ResourcesCreatorAddons200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## getV2ResourcesCreatorAddonsLicenses

> GetV2ResourcesCreatorAddonsLicenses200Response getV2ResourcesCreatorAddonsLicenses(opts)

Fetch a list of your addons&#39; licenses

Only addons of a type which issues licenses are covered. If any addon in &#x60;addon_ids&#x60; is of a type which doesn&#39;t support licenses, the request fails with a 400 &#x60;AddonNotLicensable&#x60; error. When &#x60;addon_ids&#x60; is empty, addons of other types are skipped instead.    Addon IDs you don&#39;t own are ignored.    Supported &#39;with&#39; hints:  - See &#39;AddonLicense&#39; model.

### Example

```javascript
import BuiltByBitApi from 'built_by_bit_api';
let defaultClient = BuiltByBitApi.ApiClient.instance;
// Configure API key authorization: token
let token = defaultClient.authentications['token'];
token.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//token.apiKeyPrefix = 'Token';

let apiInstance = new BuiltByBitApi.ResourcesCreatorAddonsApi();
let opts = {
  'addonIds': null, // Array | A comma-separated list of addon IDs to filter on. All of your licensable addons are included if empty.
  'buyerIds': null, // Array | A comma-separated list of buyer IDs to filter on. No filter is applied if empty.
  'page': 56, // Number | The page number/offset to return items for.
  'perPage': 25, // Number | The number of items per page to return.
  '_with': "_with_example" // String | A comma-separated list of supported 'with hints'. See model & endpoint-level docs for more info.
};
apiInstance.getV2ResourcesCreatorAddonsLicenses(opts, (error, data, response) => {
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
 **addonIds** | [**Array**](.md)| A comma-separated list of addon IDs to filter on. All of your licensable addons are included if empty. | [optional] 
 **buyerIds** | [**Array**](.md)| A comma-separated list of buyer IDs to filter on. No filter is applied if empty. | [optional] 
 **page** | **Number**| The page number/offset to return items for. | [optional] 
 **perPage** | **Number**| The number of items per page to return. | [optional] [default to 25]
 **_with** | **String**| A comma-separated list of supported &#39;with hints&#39;. See model &amp; endpoint-level docs for more info. | [optional] 

### Return type

[**GetV2ResourcesCreatorAddonsLicenses200Response**](GetV2ResourcesCreatorAddonsLicenses200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## postV2ResourcesCreatorAddonsUpdate

> PostV2ResourcesCreatorAddonsUpdate200Response postV2ResourcesCreatorAddonsUpdate(opts)

Post an addon update

### Example

```javascript
import BuiltByBitApi from 'built_by_bit_api';
let defaultClient = BuiltByBitApi.ApiClient.instance;
// Configure API key authorization: token
let token = defaultClient.authentications['token'];
token.apiKey = 'YOUR API KEY';
// Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
//token.apiKeyPrefix = 'Token';

let apiInstance = new BuiltByBitApi.ResourcesCreatorAddonsApi();
let opts = {
  'postV2ResourcesCreatorAddonsUpdateRequest': new BuiltByBitApi.PostV2ResourcesCreatorAddonsUpdateRequest() // PostV2ResourcesCreatorAddonsUpdateRequest | Creates a new version for the addon. The uploaded file must be encoded using base64 as part of the JSON request body shown below.  The request body (including the base64 encoded file data) cannot exceed 100MB. This roughly equates to a 67MB upload limit for the raw file when taking into account base64 encoding losses.
};
apiInstance.postV2ResourcesCreatorAddonsUpdate(opts, (error, data, response) => {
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
 **postV2ResourcesCreatorAddonsUpdateRequest** | [**PostV2ResourcesCreatorAddonsUpdateRequest**](PostV2ResourcesCreatorAddonsUpdateRequest.md)| Creates a new version for the addon. The uploaded file must be encoded using base64 as part of the JSON request body shown below.  The request body (including the base64 encoded file data) cannot exceed 100MB. This roughly equates to a 67MB upload limit for the raw file when taking into account base64 encoding losses. | [optional] 

### Return type

[**PostV2ResourcesCreatorAddonsUpdate200Response**](PostV2ResourcesCreatorAddonsUpdate200Response.md)

### Authorization

[token](../README.md#token)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

