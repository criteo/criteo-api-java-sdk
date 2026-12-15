

# AddLineItemProductsListRequest

The products to add to a line item's product pool, one resource per product.  At least one product is required. A request can contain at most 1,500 distinct product ids, and the  pool can hold at most 1,500 Active or Inactive products in total, counting those already in it.  A request that breaks either limit is rejected as a whole with {products-limit-exceeded}.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**data** | [**List&lt;LineItemProductInputResource&gt;**](LineItemProductInputResource.md) |  |  [optional] |



