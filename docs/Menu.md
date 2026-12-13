# Menu

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **String** |  | 
**uuid** | **String** |  | 
**amenityUuid** | **String** | The amenity serving the menu. | 
**amenitySlug** | **String** |  | 
**amenityName** | **String** |  | 
**kind** | [**MenuKind**](MenuKind.md) | &#x60;structured&#x60; (sections of items) or &#x60;pdf&#x60; (see &#x60;pdf&#x60;). | 
**language** | [**Language**](Language.md) | The language the menu is served in: the best match for the request&#39;s  &#x60;Accept-Language&#x60; among the menu&#39;s languages, else the resort&#39;s  default language, else the menu&#39;s primary language. A field not  translated into it is given in the primary language. | 
**languages** | [Language] | Every language the menu is written in, primary first. | 
**name** | **String** |  | 
**currency** | **String** | ISO 4217 code the prices are in. | 
**availability** | [MenuAvailability] | When the menu is served, in the resort&#39;s timezone; empty for whenever  the amenity is open. Days are 0-6 where 0 is Sunday; an &#x60;end&#x60; before  its &#x60;start&#x60; runs past midnight. | 
**validFrom** | **String** | First day of the menu&#39;s season (&#x60;YYYY-MM-DD&#x60;), if it has one. | [optional] 
**validUntil** | **String** | Last day of the menu&#39;s season (&#x60;YYYY-MM-DD&#x60;), if it has one. | [optional] 
**sections** | [MenuSection] | A structured menu&#39;s sections, in order. Empty for a PDF menu. | 
**pdf** | [**MenuPdf**](MenuPdf.md) | A PDF menu&#39;s file. &#x60;null&#x60; for a structured menu, or a PDF menu with no  file uploaded yet. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


