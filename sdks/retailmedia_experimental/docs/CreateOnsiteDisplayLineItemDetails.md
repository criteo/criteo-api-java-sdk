

# CreateOnsiteDisplayLineItemDetails

Onsite display settings to create a line item with.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**isPaused** | **Boolean** | Whether to pause the display line item. Defaults to false. |  [optional] |
|**onsiteDisplayBuyType** | [**OnsiteDisplayBuyTypeEnum**](#OnsiteDisplayBuyTypeEnum) | The buy type of the line item. Required, and must match the buy type of the parent campaign. Only Auction is  supported for now. |  |



## Enum: OnsiteDisplayBuyTypeEnum

| Name | Value |
|---- | -----|
| AUCTION | &quot;Auction&quot; |
| PREFERREDDEALS | &quot;PreferredDeals&quot; |
| SPONSORSHIP | &quot;Sponsorship&quot; |



