

# LineItemProductInput

One product to add to a line item's product pool. The product identifier is the resource id.  Supply exactly one details object, the one matching {productType}. The request is rejected  when that object is missing or the other one is present.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**displayProductDetails** | **Object** | Onsite Display-specific product details supplied when adding a product. A display product is  identified entirely by its resource id, so this object carries no fields of its own today; it  exists so display can gain request-only fields without reshaping the request. |  [optional] |
|**productType** | [**ProductTypeEnum**](#ProductTypeEnum) | The type of the product. A {DisplayProduct} requires {displayProductDetails} (an empty object);  a {SponsoredProduct} requires {sponsoredProductDetails} with a status of Active or Inactive. |  |
|**sponsoredProductDetails** | [**SponsoredProductDetails**](SponsoredProductDetails.md) |  |  [optional] |



## Enum: ProductTypeEnum

| Name | Value |
|---- | -----|
| UNKNOWN | &quot;Unknown&quot; |
| DISPLAYPRODUCT | &quot;DisplayProduct&quot; |
| SPONSOREDPRODUCT | &quot;SponsoredProduct&quot; |



