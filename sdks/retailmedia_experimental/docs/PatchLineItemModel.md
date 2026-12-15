

# PatchLineItemModel

The line item settings to change. Omitted fields are left unchanged. `lineItemType` must be the existing type of  the line item, which cannot be changed, and selects the settings that apply to it. Send one of the subtypes:  `PatchOnsiteDisplayLineItemModel` for OnsiteDisplay, or `PatchSponsoredProductLineItemModel` for SponsoredProduct.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**defaultBid** | **Double** | The adaptive default bid, which must be &gt; 0 and &lt; 10,000,000,000. Omit or set to null to leave the bid unchanged. |  [optional] |
|**isPaused** | **Boolean** | Whether the line item is paused. |  [optional] |
|**lineItemName** | **String** | The name of the line item. |  [optional] |
|**lineItemType** | [**LineItemTypeEnum**](#LineItemTypeEnum) | The type of the line item. It must match the existing type: the type of a line item cannot be changed. |  |
|**serveToOptOutUser** | **Boolean** | Whether to serve ads to users who have opted out of personalization. |  [optional] |



## Enum: LineItemTypeEnum

| Name | Value |
|---- | -----|
| SPONSOREDPRODUCT | &quot;SponsoredProduct&quot; |
| ONSITEDISPLAY | &quot;OnsiteDisplay&quot; |



