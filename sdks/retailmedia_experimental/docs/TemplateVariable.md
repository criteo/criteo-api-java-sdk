

# TemplateVariable

A variable of a template, and the constraints its value is validated against.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**choiceVariableSpecification** | [**ChoiceVariableSpecification**](ChoiceVariableSpecification.md) |  |  [optional] |
|**filesVariableSpecification** | [**FilesVariableSpecification**](FilesVariableSpecification.md) |  |  [optional] |
|**id** | **String** | The id of the variable, referenced by a creative&#39;s {templateVariableValues}. |  |
|**required** | **Boolean** | Whether every creative must provide a value for this variable. |  |
|**textVariableSpecification** | [**TextVariableSpecification**](TextVariableSpecification.md) |  |  [optional] |
|**type** | [**TypeEnum**](#TypeEnum) | The type of the variable. |  |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| TEXT | &quot;text&quot; |
| CHOICE | &quot;choice&quot; |
| COLOR | &quot;color&quot; |
| FILES | &quot;files&quot; |
| HYPERLINK | &quot;hyperlink&quot; |
| VIDEO | &quot;video&quot; |



