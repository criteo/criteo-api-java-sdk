

# ImageSetBase64

Entity consists of multiple images in different ratios as a base-64 encoded and a headline text.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**generationMethods** | [**List&lt;GenerationMethod&gt;**](GenerationMethod.md) | Optional declarations parallel to imageBase64Strings. When non-empty, the array must have the same length.  Every file is verified by its content credentials (C2PA): an AI claim found there replaces the declared  aiGenerated and aiModified and is stored with declaredBy c2pa. Without an AI claim the declaration is stored  with declaredBy selfDeclared, and an omitted entry is stored as not AI. |  [optional] |
|**headlineText** | **String** | The headline of the image set |  [optional] |
|**imageBase64Strings** | **List&lt;String&gt;** | Multiple images potentially in different shapes, each image is a base-64 encoded string. |  |



