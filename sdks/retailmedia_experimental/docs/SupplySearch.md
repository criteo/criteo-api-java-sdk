

# SupplySearch

Request attributes for a Supply Account Line Item search

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**campaignIds** | **List&lt;String&gt;** | Campaign ids to filter line items by. |  [optional] |
|**lineItemIds** | **List&lt;String&gt;** | Line item ids to filter line items by. |  [optional] |
|**relationship** | [**RelationshipEnum**](#RelationshipEnum) | Relationship to filter line items by. When omitted, all relationships are returned. |  [optional] |
|**retailerIds** | **List&lt;String&gt;** | Retailer ids to search from. |  |
|**supplyAccountId** | **String** | Supply account id to search from. |  [optional] |



## Enum: RelationshipEnum

| Name | Value |
|---- | -----|
| DIRECT | &quot;Direct&quot; |
| PRIVATEMARKET | &quot;PrivateMarket&quot; |
| NETWORK | &quot;Network&quot; |
| ANYINDIRECT | &quot;AnyIndirect&quot; |



