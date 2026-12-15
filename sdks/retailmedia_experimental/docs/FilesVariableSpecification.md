

# FilesVariableSpecification

The constraints of a files variable.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**extensions** | [**List&lt;ExtensionsEnum&gt;**](#List&lt;ExtensionsEnum&gt;) | The file types accepted. |  |
|**height** | **Integer** | The height each file must have, in pixels, or null when the template does not require one. |  [optional] |
|**maxBytes** | **Integer** | The maximum size of each file, in bytes, or null for no maximum. |  [optional] |
|**maxFiles** | **Integer** | The maximum number of files, or null for no maximum. |  [optional] |
|**minFiles** | **Integer** | The minimum number of files, or null for no minimum. |  [optional] |
|**safeZone** | [**SafeZone**](SafeZone.md) |  |  [optional] |
|**width** | **Integer** | The width each file must have, in pixels, or null when the template does not require one. |  [optional] |



## Enum: List&lt;ExtensionsEnum&gt;

| Name | Value |
|---- | -----|
| JPEG | &quot;jpeg&quot; |
| PNG | &quot;png&quot; |
| GIF | &quot;gif&quot; |
| PDF | &quot;pdf&quot; |
| MP4 | &quot;mp4&quot; |



