

# Template

A template a retailer publishes to build creatives. It declares the variables a creative fills  and the constraints each value is validated against.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**allCollectionsMandatory** | **Boolean** | Whether every product collection must be filled. |  |
|**createdAt** | **OffsetDateTime** | When the template was created. |  |
|**creativeFormatType** | [**CreativeFormatTypeEnum**](#CreativeFormatTypeEnum) | The kind of creative the template builds. {unknown} when it is not known, including a format added after this version of the API. |  |
|**displayableProductsMax** | **Integer** | The maximum number of products displayed, or null for no maximum. |  [optional] |
|**name** | **String** | The name of the template. |  |
|**productCollectionsMax** | **Integer** | The maximum number of product collections, or null for no maximum. |  [optional] |
|**productCollectionsMin** | **Integer** | The minimum number of product collections in a creative. |  |
|**productsPerCollectionMax** | **Integer** | The maximum number of products in each collection, or null for no maximum. |  [optional] |
|**productsPerCollectionMin** | **Integer** | The minimum number of products in each collection. |  |
|**sections** | [**List&lt;TemplateSection&gt;**](TemplateSection.md) | The groups of variables of the template, in display order. |  |
|**updatedAt** | **OffsetDateTime** | When the template was last modified. A change to the retailer&#39;s adjustments does not move it. |  |



## Enum: CreativeFormatTypeEnum

| Name | Value |
|---- | -----|
| UNKNOWN | &quot;unknown&quot; |
| FLAGSHIP | &quot;flagShip&quot; |
| SHOWCASE | &quot;showcase&quot; |
| SPONSOREDPRODUCTS | &quot;sponsoredProducts&quot; |
| BUTTERFLY | &quot;butterfly&quot; |
| BUNDLEBOOST | &quot;bundleBoost&quot; |
| IAB | &quot;iab&quot; |
| CUSTOM | &quot;custom&quot; |
| DISPLAYPANEL | &quot;displayPanel&quot; |
| DIGITALSHELFTALKER | &quot;digitalShelfTalker&quot; |
| COMMERCEVIDEOSPOTLIGHT | &quot;commerceVideoSpotlight&quot; |
| BRANDINGVIDEOSTANDOUT | &quot;brandingVideoStandout&quot; |
| COMMERCEDISPLAYSPOTLIGHT | &quot;commerceDisplaySpotlight&quot; |
| BRANDINGDISPLAYSPOTLIGHTSOLO | &quot;brandingDisplaySpotlightSolo&quot; |
| COMMERCEDISPLAYGRIDSHELF | &quot;commerceDisplayGridShelf&quot; |
| COMMERCEDISPLAYGRIDDUET | &quot;commerceDisplayGridDuet&quot; |
| BRANDINGDISPLAYGRIDSOLO | &quot;brandingDisplayGridSolo&quot; |
| COMMERCEVIDEOGRIDDUET | &quot;commerceVideoGridDuet&quot; |



