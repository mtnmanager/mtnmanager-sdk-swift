# OperatingHours

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**schedules** | [Schedule] | Recurring operating schedules currently in effect or upcoming.  Excludes single-day overrides and past schedules. | 
**calendarDays** | [CalendarDay] | List of all days the resort is open (or a closure override).  Ordered chronologically, spanning from the earliest scheduled date  to the latest scheduled date in the currently defined operating hours. | 
**amenitySchedules** | [AmenitySchedule] | Per-amenity operating schedules. Only included when amenity hours are configured. | [optional] 
**liftSchedules** | [LiftSchedule] | Per-lift operating schedules, in lift number order. Only included when  lift hours are configured. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


