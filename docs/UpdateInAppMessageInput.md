# UpdateInAppMessageInput

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | Name shown in the dashboard. | 
**display_duration** | **i32** | Seconds the in-app message stays on screen. `0` keeps it until dismissed. | 
**html** | **String** | The full HTML document to display. Stored as a new version on every update, so it is required even when unchanged. Limited to 20 distinct `data-onesignal-unique-label` values. | 
**start_time** | **String** | When the in-app message becomes eligible to display, in ISO 8601 format. Send the stored value back to keep it. | 
**end_time** | Option<**String**> | When the in-app message stops displaying, in ISO 8601 format. Must not be before `start_time`. The key is required. Send the stored value to keep it, or `null` for no end. | 
**triggers** | [**Vec<crate::models::InAppMessageTriggerSet>**](InAppMessageTriggerSet.md) | Trigger sets that decide when the in-app message shows. Maximum 30. The key is required. Send the stored sets to keep them, or `[]` to show on app open. | 
**redisplay_delay** | Option<**i32**> | Seconds between showings to the same user. Send together with `redisplay_limit`. Omit both to keep the stored pair. Send both as `null` to show the in-app message once. | [optional]
**redisplay_limit** | Option<**i32**> | Maximum re-showings per user. Send together with `redisplay_delay`. `2147483647` means unlimited. | [optional]
**included_segment_ids** | Option<**Vec<String>**> | UUIDs of the Segments the in-app message is shown to. Every ID must be a Segment of this app. Omit to keep the stored list. Send `[]` to clear it. | [optional]
**excluded_segment_ids** | Option<**Vec<String>**> | UUIDs of the Segments the in-app message is never shown to. Omit to keep the stored list. Send `[]` to clear it. | [optional]

[[Back to API list]](https://github.com/OneSignal/onesignal-rust-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-rust-api)


