

# ProductSet

Encapsulate a group of product

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**clientType** | [**ClientTypeEnum**](#ClientTypeEnum) | The client type of the product set |  |
|**creationDate** | **String** | The creation date of the product set (UTC time in ISO8601 format). Example: \&quot;02/25/2022 14:51:26\&quot;. |  |
|**datasetId** | **String** | The dataset to which the product set belong |  |
|**id** | **String** |  |  [optional] |
|**isFallbackAllowed** | **Boolean** |  |  [optional] |
|**keepVariantProducts** | **Boolean** | Deprecated. Always false. Kept for backward compatibility with clients that require this property. |  |
|**minimumNumberOfProducts** | **Integer** | Minimum amount of products that should match the product set to consider it valid.  Greater or equal than one. |  |
|**name** | **String** | The name of the product set |  |
|**numberOfProducts** | **Integer** | The number of products matching the product set.  Always included, null when unavailable including for newly created product sets. |  |
|**rules** | [**List&lt;ProductSetRule&gt;**](ProductSetRule.md) | The rules identifying the product belonging to the set |  |
|**status** | [**StatusEnum**](#StatusEnum) | The status of the product set |  |



## Enum: ClientTypeEnum

| Name | Value |
|---- | -----|
| UNKNOWN | &quot;Unknown&quot; |
| CGROWTH | &quot;CGrowth&quot; |
| CMAX | &quot;CMax&quot; |
| GOENTERPRISE | &quot;GoEnterprise&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| UNKNOWN | &quot;Unknown&quot; |
| DRAFT | &quot;Draft&quot; |
| PENDING | &quot;Pending&quot; |
| VALID | &quot;Valid&quot; |
| INVALID | &quot;Invalid&quot; |
| DELETED | &quot;Deleted&quot; |



