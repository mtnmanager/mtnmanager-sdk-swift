# AppEvent

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **String** |  | 
**id** | **String** | The site&#39;s id for the event: stable, unique among its events. | 
**url** | **String** | The event&#39;s page on the website. | 
**updatedAt** | **String** |  | [optional] 
**category** | **String** | &#x60;competition&#x60;, &#x60;music&#x60;, &#x60;family&#x60;, &#x60;clinic&#x60;, &#x60;food&#x60;, &#x60;community&#x60;,  &#x60;promotion&#x60; or &#x60;other&#x60;; a newer site may send others. | [optional] 
**allDay** | **Bool** | Whether it lasts the whole day (or days): show dates, not times. | 
**repeats** | **Bool** | Whether it repeats (weekly or monthly); &#x60;dates&#x60; lists the next ones. | 
**startsAt** | **String** | Its next date: &#x60;dates[0]&#x60;. | 
**endsAt** | **String** |  | [optional] 
**dates** | [AppEventDate] | Its upcoming dates, soonest first; one for an event that doesn&#39;t repeat. | 
**location** | **String** |  | [optional] 
**summary** | **String** |  | [optional] 
**image** | [**AppContentImage**](AppContentImage.md) |  | [optional] 
**link** | [**AppContentLink**](AppContentLink.md) | The event&#39;s call to action (sign up, tickets…), when it has one. | [optional] 
**bodyMarkdown** | **String** | The event&#39;s text, as &#x60;AppNewsArticle.body_markdown&#x60;. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


