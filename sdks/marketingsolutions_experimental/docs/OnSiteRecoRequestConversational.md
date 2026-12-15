

# OnSiteRecoRequestConversational

Conversational recommendation request parameters

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**adId** | **Integer** | Id of the Ad. This field is optional, it allows to setup Reco controls at Ad level. |  [optional] |
|**adSetId** | **Integer** | Id of the AdSet. This field is optional and is resolved automatically for adsets previously configured. |  |
|**conversation** | [**List&lt;OnSiteRecoChatMessage&gt;**](OnSiteRecoChatMessage.md) | Conversation between the user and the agent. |  |
|**gumCallerId** | **Integer** | Gum callerId in case the userId is a GumId |  [optional] |
|**identityType** | [**IdentityTypeEnum**](#IdentityTypeEnum) | Type of UserId. Defaults to CtoBundle. Mico IDs require IdentityType&#x3D;AgenticUserId. |  [optional] |
|**nbRequestedProducts** | **Integer** | Amount of products to recommend. |  |
|**partnerId** | **Integer** | Id of the partner. |  |
|**product** | [**ProductContext**](ProductContext.md) |  |  [optional] |
|**userAttributes** | **String** | Free-text profile of the requesting user |  [optional] |
|**userId** | **String** | One user identifier: a Criteo bundle, GAID, IDFA, internal user id, GumId, or an agentic partner user id. |  |
|**userIdOrigin** | **String** | Issuer of UserId when IdentityType is AgenticUserId. Defaults to Mico. |  [optional] |



## Enum: IdentityTypeEnum

| Name | Value |
|---- | -----|
| CTOBUNDLE | &quot;CtoBundle&quot; |
| IDFA | &quot;Idfa&quot; |
| GAID | &quot;Gaid&quot; |
| INTERNALUSERID | &quot;InternalUserId&quot; |
| AGENTICUSERID | &quot;AgenticUserId&quot; |
| GUMID | &quot;GumId&quot; |



