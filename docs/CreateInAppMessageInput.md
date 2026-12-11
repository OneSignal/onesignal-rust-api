# CreateInAppMessageInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | Name shown in the dashboard. | 
**display_duration** | **i32** | Seconds the in-app message stays on screen. `0` keeps it until dismissed. | 
**html** | **String** | The full HTML document to display. Limited to 20 distinct `data-onesignal-unique-label` values. | 
**start_time** | Option<**String**> | When the in-app message becomes eligible to display, in ISO 8601 format. Defaults to now. | [optional]
**end_time** | Option<**String**> | When the in-app message stops displaying, in ISO 8601 format. Must not be before `start_time`. Defaults to no end. | [optional]
**triggers** | Option<[**Vec<crate::models::InAppMessageTriggerSet>**](InAppMessageTriggerSet.md)> | Trigger sets that decide when the in-app message shows. Maximum 30. Omit or send `[]` to show on app open. | [optional]
**redisplay_delay** | Option<**i32**> | Seconds between showings to the same user. Send together with `redisplay_limit`. | [optional]
**redisplay_limit** | Option<**i32**> | Maximum re-showings per user. Send together with `redisplay_delay`. `2147483647` means unlimited. | [optional]
**included_segment_ids** | Option<**Vec<String>**> | UUIDs of the Segments the in-app message is shown to. Every ID must be a Segment of this app. | [optional]
**excluded_segment_ids** | Option<**Vec<String>**> | UUIDs of the Segments the in-app message is never shown to. | [optional]

[[Back to API list]](https://github.com/OneSignal/onesignal-rust-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-rust-api)


