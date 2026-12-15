

# Creative

A creative, in its latest version.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**createdAt** | **OffsetDateTime** | When the creative was first created. |  |
|**createdBy** | **String** | The full name of the user who created the creative, or null when an API app created it. |  |
|**creativeFormatType** | [**CreativeFormatTypeEnum**](#CreativeFormatTypeEnum) | The kind of creative, given by its template. {unknown} when it is not known, including a format added after this version of the API. |  |
|**creativeType** | [**CreativeTypeEnum**](#CreativeTypeEnum) | The type of the creative. {unknown} when it is not known, including a type added after this version of the API. |  |
|**environments** | [**List&lt;PageTypeEnvironment&gt;**](PageTypeEnvironment.md) | The pages, and the environments on each page, where the creative can serve. |  |
|**lineItemIds** | **List&lt;String&gt;** | The line items serving this creative. A line item appears once the creative&#39;s latest version is approved to serve on it. |  |
|**name** | **String** | The name of the creative, unique within the account. |  |
|**retailerId** | **String** | The retailer whose site the creative is built for. |  |
|**status** | [**StatusEnum**](#StatusEnum) | The status of the creative. |  |
|**templateId** | **String** | The retailer template the creative is built on. |  |
|**templateName** | **String** | The name of the template. |  |
|**templateVariableValues** | [**List&lt;TemplateVariableValue&gt;**](TemplateVariableValue.md) | The value of each template variable the creative fills. |  |
|**updatedAt** | **OffsetDateTime** | When the latest version was saved. |  |
|**updatedBy** | **String** | The full name of the user who saved the latest version, or null when an API app saved it. |  |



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



## Enum: CreativeTypeEnum

| Name | Value |
|---- | -----|
| UNKNOWN | &quot;unknown&quot; |
| COMMERCEDISPLAY | &quot;commerceDisplay&quot; |
| COMMERCEVIDEO | &quot;commerceVideo&quot; |
| STANDARDVIDEO | &quot;standardVideo&quot; |
| STANDARDDISPLAY | &quot;standardDisplay&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| READY | &quot;ready&quot; |
| INUSE | &quot;inUse&quot; |
| ARCHIVED | &quot;archived&quot; |



