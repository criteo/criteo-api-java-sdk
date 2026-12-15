

# SupplyAccountLineItem

Line Item attributes returned by a supply account search.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**accountId** | **String** | The account id of the associated account. |  |
|**budgetStatus** | [**BudgetStatusEnum**](#BudgetStatusEnum) | Indicates whether the line item has budget headroom to serve ads. |  |
|**buyType** | [**BuyTypeEnum**](#BuyTypeEnum) | The buy type of the line item. |  |
|**campaignId** | **String** | The campaign id of the associated campaign. |  |
|**flightDates** | [**SupplyAccountLineItemFlightDates**](SupplyAccountLineItemFlightDates.md) |  |  |
|**isPaused** | **Boolean** | Indicates whether the line item is paused. |  |
|**lineItemId** | **String** | The id of the line item. |  |
|**lineItemName** | **String** | The name of the line item. |  |
|**lineItemType** | [**LineItemTypeEnum**](#LineItemTypeEnum) | The type of the line item. |  |
|**onsiteDisplay** | [**SupplyAccountLineItemOnsiteDisplayAttributes**](SupplyAccountLineItemOnsiteDisplayAttributes.md) |  |  [optional] |
|**retailerId** | **String** | The retailer id of the associated retailer. |  |
|**serveToOptOutUser** | **Boolean** | Whether to serve ads to users who have opted out of personalization. |  |



## Enum: BudgetStatusEnum

| Name | Value |
|---- | -----|
| UNKNOWN | &quot;Unknown&quot; |
| BUDGETAVAILABLE | &quot;BudgetAvailable&quot; |
| DAILYBUDGETREACHED | &quot;DailyBudgetReached&quot; |
| MONTHLYBUDGETREACHED | &quot;MonthlyBudgetReached&quot; |
| TOTALBUDGETREACHED | &quot;TotalBudgetReached&quot; |



## Enum: BuyTypeEnum

| Name | Value |
|---- | -----|
| AUCTION | &quot;Auction&quot; |
| PREFERREDDEALS | &quot;PreferredDeals&quot; |
| SPONSORSHIP | &quot;Sponsorship&quot; |



## Enum: LineItemTypeEnum

| Name | Value |
|---- | -----|
| SPONSOREDPRODUCT | &quot;SponsoredProduct&quot; |
| ONSITEDISPLAY | &quot;OnsiteDisplay&quot; |



