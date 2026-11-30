# BuiltByBitApi.Resource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**resourceId** | **Number** |  | [optional] 
**title** | **String** |  | [optional] 
**summary** | **String** |  | [optional] 
**url** | **String** |  | [optional] 
**referrerUrl** | **String** |  | [optional] 
**referrerRate** | **Number** |  | [optional] 
**creatorId** | **Number** |  | [optional] 
**categoryId** | **Number** |  | [optional] 
**publishedAt** | **Number** |  | [optional] 
**lastUpdatedAt** | **Number** |  | [optional] 
**purchaseCount** | **Number** |  | [optional] 
**downloadCount** | **Number** |  | [optional] 
**coverImageUrl** | **String** |  | [optional] 
**carouselImageUrls** | **[String]** |  | [optional] 
**reviewCount** | **Number** |  | [optional] 
**reviewAverage** | **Number** |  | [optional] 
**listPrice** | [**Price**](Price.md) |  | [optional] 
**finalPrice** | [**Price**](Price.md) |  | [optional] 
**saleEntry** | [**SaleEventEntry**](SaleEventEntry.md) |  | [optional] 
**creator** | [**Member**](Member.md) |  | [optional] 
**latestVersion** | [**Version**](Version.md) |  | [optional] 
**reviews** | [**[Review]**](Review.md) |  | [optional] 
**description** | [**RichText**](RichText.md) |  | [optional] 
**category** | [**Category**](Category.md) |  | [optional] 
**addons** | **{String: [Addon]}** |  | [optional] 
**dependencies** | [**RichText**](RichText.md) |  | [optional] 
**filterValues** | [**{String: ResourceFilterValuesValue}**](ResourceFilterValuesValue.md) | Keyed by filter field ID. Single-choice and text fields hold a string; multi-choice fields hold a list of the selected choice keys. | [optional] 


