

# PatchOnsiteDisplayLineItemDetails

The onsite display settings to change. Omitted fields are left unchanged.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**onsiteDisplayBuyType** | [**OnsiteDisplayBuyTypeEnum**](#OnsiteDisplayBuyTypeEnum) | The buy type of the line item. Required, and must match the existing buy type: the buy type of a line item  cannot be changed. Only Auction is supported for now. |  |



## Enum: OnsiteDisplayBuyTypeEnum

| Name | Value |
|---- | -----|
| AUCTION | &quot;Auction&quot; |
| PREFERREDDEALS | &quot;PreferredDeals&quot; |
| SPONSORSHIP | &quot;Sponsorship&quot; |



