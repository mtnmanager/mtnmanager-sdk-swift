# Amenity

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **String** | Description of the amenity. | 
**uuid** | **String** | Unique identifier for the amenity. | 
**name** | **String** | Display name of the amenity. | 
**slug** | **String** | URL-friendly name of the amenity. | 
**category** | [**AmenityCategory**](AmenityCategory.md) | Category classification (e.g. restaurant, lodge, ski_school). | 
**website** | **String** | Website URL for the amenity, if available. | 
**bookingUrl** | **String** | Booking URL for the amenity, empty if it has none. Either a plain link  to open as it is, or, for booking a stay, a template in Google Hotel  Ads&#39; variables to fill with the guest&#39;s choices: the check-in date as  &#x60;(CHECKINYEAR)&#x60;, &#x60;(CHECKINMONTH)&#x60; and &#x60;(CHECKINDAY)&#x60; (zero-padded),  with &#x60;(LENGTH)&#x60; (nights) or the check-out date as &#x60;(CHECKOUTYEAR)&#x60;,  &#x60;(CHECKOUTMONTH)&#x60; and &#x60;(CHECKOUTDAY)&#x60;. It may also take the guests,  &#x60;(NUM-ADULTS)&#x60; and &#x60;(NUM-CHILDREN)&#x60; or &#x60;(NUM-GUESTS)&#x60;, and the  two-letter language, &#x60;(USER-LANGUAGE)&#x60;. Ask only for what it uses. | 
**status** | [**AmenityStatus**](AmenityStatus.md) | Current operational status (open, closed, on_hold, or unknown). Always  &#x60;unknown&#x60; when the resort doesn&#39;t track amenity status, or this amenity  doesn&#39;t report one. | 
**hasOperatingHours** | **Bool** | Whether this amenity reports operating hours. When false, clients should  not expect &#x60;opens_at&#x60;, &#x60;closes_at&#x60;, or &#x60;schedules&#x60; to ever be populated. | 
**opensAt** | **String** | Today&#39;s scheduled opening time in 24-hour format (HH:MM), in resort&#39;s local timezone. | [optional] 
**closesAt** | **String** | Today&#39;s scheduled closing time in 24-hour format (HH:MM), in resort&#39;s local timezone. | [optional] 
**schedules** | [Schedule] | Recurring operating schedules for this amenity (e.g. \&quot;Saturday &amp; Sunday,  9:00 a.m. to 4:00 p.m.\&quot;), with both human-readable and structured fields. | 
**logoUrl** | **String** | Full public URL to the amenity&#39;s logo image (a PNG, separate from its  images). &#x60;null&#x60; if no logo is set. | [optional] 
**images** | [EntityImage] | Images attached to this amenity, ordered for display. Each includes a  ThumbHash for rendering a blurred placeholder while the image loads. | [optional] 
**menus** | [AmenityMenuSummary] | The amenity&#39;s published menus that are in season, in order. Empty when  it has none. The full menus are at &#x60;GET /api/v1/report/amenities/menus&#x60;. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


