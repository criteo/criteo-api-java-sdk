

# ImageWriteAttributes

The attributes specific to create or update an Image creative

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**base64Strings** | **List&lt;String&gt;** | Array of images as a base-64 encoded string |  |
|**generationMethods** | [**List&lt;GenerationMethod&gt;**](GenerationMethod.md) | Optional declarations parallel to base64Strings. When non-empty, the array must have the same length.  Every file is verified by its content credentials (C2PA): an AI claim found there replaces the declared  aiGenerated and aiModified and is stored with declaredBy c2pa. Without an AI claim the declaration is stored  with declaredBy selfDeclared, and an omitted entry is stored as not AI. |  [optional] |
|**landingPageUrl** | **URI** | Web redirection of the landing page url |  |



