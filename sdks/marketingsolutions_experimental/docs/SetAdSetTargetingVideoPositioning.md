

# SetAdSetTargetingVideoPositioning

Video positioning targeting to set on an ad set.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**includeNotRewarded** | **Boolean** | Whether inventory marked as not rewarded is targeted. |  [optional] |
|**includeRewarded** | **Boolean** | Whether inventory marked as rewarded is targeted. |  [optional] |
|**includeUnknownRewarded** | **Boolean** | Whether inventory with an unknown rewarded status is targeted. |  [optional] |
|**playbackMethod** | [**List&lt;PlaybackMethodEnum&gt;**](#List&lt;PlaybackMethodEnum&gt;) | Playback methods of the inventory to target. |  [optional] |
|**skippable** | [**SkippableEnum**](#SkippableEnum) | Whether skippable videos are required or blocked. |  [optional] |
|**videoAspectRatio** | [**List&lt;VideoAspectRatioEnum&gt;**](#List&lt;VideoAspectRatioEnum&gt;) | Aspect ratios of the inventory to target. |  [optional] |
|**videoInStreamPosition** | [**List&lt;VideoInStreamPositionEnum&gt;**](#List&lt;VideoInStreamPositionEnum&gt;) | In-stream positions of the inventory to target. |  [optional] |
|**videoPlayerSize** | [**List&lt;VideoPlayerSizeEnum&gt;**](#List&lt;VideoPlayerSizeEnum&gt;) | Player sizes of the inventory to target. |  [optional] |
|**videoPlcmt** | [**List&lt;VideoPlcmtEnum&gt;**](#List&lt;VideoPlcmtEnum&gt;) | Placements (plcmt) of the inventory to target. |  [optional] |



## Enum: List&lt;PlaybackMethodEnum&gt;

| Name | Value |
|---- | -----|
| AUTOSOUNDON | &quot;AutoSoundOn&quot; |
| AUTOSOUNDOFF | &quot;AutoSoundOff&quot; |
| CLICKSOUNDON | &quot;ClickSoundOn&quot; |
| MOUSEOVERSOUNDON | &quot;MouseOverSoundOn&quot; |
| ENTERINGVIEWPORTSOUNDON | &quot;EnteringViewportSoundOn&quot; |
| ENTERINGVIEWPORTSOUNDOFF | &quot;EnteringViewportSoundOff&quot; |



## Enum: SkippableEnum

| Name | Value |
|---- | -----|
| REQUIRED | &quot;Required&quot; |
| BLOCKED | &quot;Blocked&quot; |



## Enum: List&lt;VideoAspectRatioEnum&gt;

| Name | Value |
|---- | -----|
| HORIZONTAL | &quot;Horizontal&quot; |
| SQUARE | &quot;Square&quot; |
| VERTICAL | &quot;Vertical&quot; |



## Enum: List&lt;VideoInStreamPositionEnum&gt;

| Name | Value |
|---- | -----|
| PREROLL | &quot;PreRoll&quot; |
| MIDROLL | &quot;MidRoll&quot; |
| POSTROLL | &quot;PostRoll&quot; |



## Enum: List&lt;VideoPlayerSizeEnum&gt;

| Name | Value |
|---- | -----|
| SMALL | &quot;Small&quot; |
| MEDIUM | &quot;Medium&quot; |
| LARGE | &quot;Large&quot; |
| EXTRALARGE | &quot;ExtraLarge&quot; |



## Enum: List&lt;VideoPlcmtEnum&gt;

| Name | Value |
|---- | -----|
| INSTREAM | &quot;InStream&quot; |
| ACCOMPANYINGCONTENT | &quot;AccompanyingContent&quot; |
| INTERSTITIAL | &quot;Interstitial&quot; |
| NOCONTENTSTANDALONE | &quot;NoContentStandalone&quot; |



