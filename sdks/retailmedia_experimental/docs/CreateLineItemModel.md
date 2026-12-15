

# CreateLineItemModel

The settings to create a line item with. `lineItemType` selects the kind of line item, which must match the type  of the parent campaign, and the settings that apply to it. Send one of the subtypes:  `CreateOnsiteDisplayLineItemModel` for OnsiteDisplay, or `CreateSponsoredProductLineItemModel` for SponsoredProduct.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**campaignId** | **String** | The campaign id of the associated campaign. |  |
|**defaultBid** | **Double** | The adaptive default bid, which must be &gt; 0 and &lt; 10,000,000,000. Omit or set to null to leave the bid unset. |  [optional] |
|**lineItemName** | **String** | The name of the line item. |  |
|**lineItemType** | [**LineItemTypeEnum**](#LineItemTypeEnum) | The type of the line item. It must match the type of the parent campaign. |  |
|**retailerId** | **String** | The retailer id of the associated retailer. |  |
|**serveToOptOutUser** | **Boolean** | Whether to serve ads to users who have opted out of personalization. |  [optional] |



## Enum: LineItemTypeEnum

| Name | Value |
|---- | -----|
| SPONSOREDPRODUCT | &quot;SponsoredProduct&quot; |
| ONSITEDISPLAY | &quot;OnsiteDisplay&quot; |



