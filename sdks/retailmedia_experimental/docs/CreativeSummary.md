

# CreativeSummary

The latest version of a creative as a search returns it: its main properties, without the variable  values, and the product collection constraints of its template in Criteo.RetailMedia.Creatives.Api.PublicApi.Models.CreativeSummary.AdditionalTemplateProperties. Every field it shares with  Criteo.RetailMedia.Creatives.Api.PublicApi.Models.Creative has the same name.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**additionalTemplateProperties** | [**AdditionalTemplateProperties**](AdditionalTemplateProperties.md) |  |  |
|**createdAt** | **OffsetDateTime** | When the creative was first created. |  |
|**creativeType** | [**CreativeTypeEnum**](#CreativeTypeEnum) | The type of the creative. {unknown} when it is not known, including a type added after this version of the API. |  |
|**name** | **String** | The name of the creative, unique within the account. |  |
|**pageTypes** | [**List&lt;PageTypesEnum&gt;**](#List&lt;PageTypesEnum&gt;) | The page types of the creative&#39;s environments. |  |
|**retailerId** | **String** | The retailer whose site the creative is built for. |  |
|**status** | [**StatusEnum**](#StatusEnum) | The status of the creative. Archived creatives are not returned by a search. |  |
|**templateId** | **String** | The retailer template the creative is built on. |  |
|**thumbnailUrl** | **String** | The URL of the creative&#39;s first image, or null when it has none. |  |
|**updatedAt** | **OffsetDateTime** | When the latest version was saved. |  |



## Enum: CreativeTypeEnum

| Name | Value |
|---- | -----|
| UNKNOWN | &quot;unknown&quot; |
| COMMERCEDISPLAY | &quot;commerceDisplay&quot; |
| COMMERCEVIDEO | &quot;commerceVideo&quot; |
| STANDARDVIDEO | &quot;standardVideo&quot; |
| STANDARDDISPLAY | &quot;standardDisplay&quot; |



## Enum: List&lt;PageTypesEnum&gt;

| Name | Value |
|---- | -----|
| SEARCH | &quot;search&quot; |
| HOME | &quot;home&quot; |
| BROWSE | &quot;browse&quot; |
| CHECKOUT | &quot;checkout&quot; |
| CATEGORY | &quot;category&quot; |
| PRODUCTDETAIL | &quot;productDetail&quot; |
| CONFIRMATION | &quot;confirmation&quot; |
| MERCHANDISING | &quot;merchandising&quot; |
| DEALS | &quot;deals&quot; |
| FAVORITES | &quot;favorites&quot; |
| SEARCHBAR | &quot;searchBar&quot; |
| CATEGORYMENU | &quot;categoryMenu&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| READY | &quot;ready&quot; |
| INUSE | &quot;inUse&quot; |
| ARCHIVED | &quot;archived&quot; |



