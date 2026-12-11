# OverviewRuns

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**`open`** | **Int64** | Number of runs currently open.  Not included if the runs status feature is disabled. | [optional] 
**groomed** | **Int64** | Number of runs groomed since the resort last closed (see &#x60;groomed_today&#x60;).  Closed runs are not counted.  Not included if the runs grooming feature is disabled. | [optional] 
**total** | **Int64** | Total number of runs at the resort. | 
**openAcres** | **Int64** | Total acres of open runs.  Not included if acres are not tracked or the runs status feature is disabled. | [optional] 
**totalAcres** | **Int64** | Total acres of all runs.  Not included if acres are not tracked. | [optional] 
**updatedAt** | **Date** | When the most recent update to run status or grooming was made: the  latest of the runs&#39; own updates and their &#x60;last_groomed&#x60;. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


