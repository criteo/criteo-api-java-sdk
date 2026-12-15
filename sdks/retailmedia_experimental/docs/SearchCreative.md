

# SearchCreative

The filters of a creative search. Every filter is optional; filters combine with AND, and the  values within one filter combine with OR. No filter returns every creative of the account.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**creativeIds** | **Set&lt;String&gt;** | Only the creatives with these stable ids. |  [optional] |
|**creativeName** | **String** | Only the creatives whose name contains this text. |  [optional] |
|**creativeTypes** | [**Set&lt;CreativeTypesEnum&gt;**](#Set&lt;CreativeTypesEnum&gt;) | Only the creatives of these types. |  [optional] |
|**pageTypes** | [**Set&lt;PageTypesEnum&gt;**](#Set&lt;PageTypesEnum&gt;) | Only the creatives that can serve on at least one of these page types. |  [optional] |
|**retailerIds** | **Set&lt;String&gt;** | Only the creatives built for these retailers. |  [optional] |
|**templateIds** | **Set&lt;String&gt;** | Only the creatives built on these templates. |  [optional] |



## Enum: Set&lt;CreativeTypesEnum&gt;

| Name | Value |
|---- | -----|
| COMMERCEDISPLAY | &quot;commerceDisplay&quot; |
| COMMERCEVIDEO | &quot;commerceVideo&quot; |
| STANDARDVIDEO | &quot;standardVideo&quot; |
| STANDARDDISPLAY | &quot;standardDisplay&quot; |



## Enum: Set&lt;PageTypesEnum&gt;

| Name | Value |
|---- | -----|
| SEARCH | &quot;search&quot; |
| HOME | &quot;home&quot; |
| BROWSE | &quot;browse&quot; |
| CHECKOUT | &quot;checkout&quot; |
| CATEGORY | &quot;category&quot; |
| PRODUCTDETAIL | &quot;productDetail&quot; |
| CONFIRMATION | &quot;confirmation&quot; |
| MERCHANDISING | &quot;merchandising&quot; |
| DEALS | &quot;deals&quot; |
| FAVORITES | &quot;favorites&quot; |
| SEARCHBAR | &quot;searchBar&quot; |
| CATEGORYMENU | &quot;categoryMenu&quot; |



