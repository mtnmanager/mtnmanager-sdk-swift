# MenuItem

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **String** |  | 
**uuid** | **String** |  | 
**name** | **String** |  | 
**price** | **Int64** | Price in the currency&#39;s smallest unit (cents for USD). &#x60;null&#x60; for an  item without one (\&quot;market price\&quot;, or priced only by its variants). | [optional] 
**variants** | [MenuPriceVariant] | Prices by size or measure. | 
**dietary** | [DietaryTag] | What the item is (vegetarian, gluten-free, …). | 
**dietaryOptions** | [DietaryTag] | What the item can be made on request (\&quot;vegetarian option\&quot;). Never  repeats a tag in &#x60;dietary&#x60;. | 
**allergens** | [Allergen] | Allergens the item contains: the 14 the EU requires to be declared. | 
**labels** | **[String]** | Free-form badges (\&quot;Local\&quot;, \&quot;New\&quot;), in the served language. | 
**imageUrl** | **String** | Full public URL of the item&#39;s photo, if it has one. | [optional] 
**featured** | **Bool** | Highlighted on the menu (a house special). | 
**soldOut** | **Bool** | Not available right now. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


