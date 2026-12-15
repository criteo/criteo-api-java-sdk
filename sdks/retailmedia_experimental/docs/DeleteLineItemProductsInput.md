

# DeleteLineItemProductsInput

The products to soft delete from a line item's product pool.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**productIds** | **List&lt;String&gt;** | The product ids to soft delete from the line item. At least one product id is required, and a  request can contain at most 1,500 distinct product ids. A request over the limit is rejected as a  whole with {products-limit-exceeded}. |  |



