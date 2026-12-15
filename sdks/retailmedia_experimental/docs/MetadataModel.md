

# MetadataModel

Pagination metadata for campaign requests; omitted or null for single-line-item requests.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**count** | **Integer** | Total number of non-proposal line items established at the start of pagination. Navigation retains this total while page contents remain live, so the total can become stale. |  [optional] |
|**cursor** | **String** | Continuation token for the next page, or null when traversal is complete. |  |
|**limit** | **Integer** |  |  [optional] |



