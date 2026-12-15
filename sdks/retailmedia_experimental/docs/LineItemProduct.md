

# LineItemProduct

One product in a line item's product pool. The product identifier is the resource id.  Exactly one details object is returned, the one matching {productType}; the other is omitted.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**displayProductDetails** | [**DisplayProductDetails**](DisplayProductDetails.md) |  |  [optional] |
|**productType** | [**ProductTypeEnum**](#ProductTypeEnum) | The type of the product. A {DisplayProduct} carries {displayProductDetails};  a {SponsoredProduct} carries {sponsoredProductDetails}. |  |
|**sponsoredProductDetails** | [**SponsoredProductDetails**](SponsoredProductDetails.md) |  |  [optional] |



## Enum: ProductTypeEnum

| Name | Value |
|---- | -----|
| UNKNOWN | &quot;Unknown&quot; |
| DISPLAYPRODUCT | &quot;DisplayProduct&quot; |
| SPONSOREDPRODUCT | &quot;SponsoredProduct&quot; |



