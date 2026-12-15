

# AggregateGenerationMethod

Union of the AI generation declarations of all assets of the creative. Not returned for HTML tag,  VAST tag and Dynamic creatives, nor for a creative without assets. Several flags can be true at once

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**aiGenerated** | **Boolean** | True when at least one asset of the creative is AI generated |  |
|**aiModified** | **Boolean** | True when at least one asset of the creative is AI modified |  |
|**c2pa** | **Boolean** | True when at least one asset was determined from content credentials |  |
|**hasSyntheticPerformer** | **Boolean** | True when at least one asset of the creative has a synthetic performer |  |
|**internalGeneration** | **Boolean** | True when at least one asset was produced by a Criteo generation tool |  |
|**nonAi** | **Boolean** | True when at least one asset is declared as not AI |  |
|**selfDeclared** | **Boolean** | True when at least one asset was self declared |  |



