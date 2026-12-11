# InAppMessageDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**String**> | UUID of the in-app message. | [optional]
**app_id** | Option<**String**> | UUID of the app that owns the in-app message. | [optional]
**name** | Option<**String**> | Name shown in the dashboard. | [optional]
**status** | Option<**String**> | `scheduled` (enabled, before `start_time`), `active`, `complete` (past `end_time`), or `disabled` (paused or saved as a draft). | [optional]
**enabled** | Option<**bool**> | `false` while the in-app message is paused or saved as a draft. | [optional]
**is_active** | Option<**bool**> | `true` when the in-app message is enabled and inside its schedule. | [optional]
**start_time** | Option<**String**> | When the in-app message becomes eligible to display. | [optional]
**end_time** | Option<**String**> | When the in-app message stops displaying. `null` means no end. | [optional]
**created_at** | Option<**String**> | When the in-app message was created. | [optional]
**created_source** | Option<**String**> | `api` for in-app messages created through this API, otherwise `dashboard`. | [optional]
**label_ids** | Option<**Vec<String>**> | Dashboard labels on the in-app message. Can be `null`. Read-only. | [optional]
**display_duration** | Option<**i32**> | Seconds the in-app message stays on screen. `0` keeps it until dismissed. | [optional]
**redisplay_delay** | Option<**i32**> | Seconds between showings to the same user. `null` with a `null` `redisplay_limit` means the in-app message shows once. | [optional]
**redisplay_limit** | Option<**i32**> | Maximum re-showings per user. `2147483647` means unlimited. | [optional]
**included_segment_ids** | Option<**Vec<String>**> | UUIDs of the Segments the in-app message is shown to. | [optional]
**excluded_segment_ids** | Option<**Vec<String>**> | UUIDs of the Segments the in-app message is never shown to. | [optional]
**triggers** | Option<[**Vec<crate::models::InAppMessageTriggerSet>**](InAppMessageTriggerSet.md)> | Trigger sets. The in-app message shows when any set fires. An empty array means the in-app message shows on app open. | [optional]
**html** | Option<**String**> | The in-app message's HTML. For an in-app message with language variants, the HTML of its default language. For an in-app message built with the Block Editor, the rendered HTML of its default language. | [optional]

[[Back to API list]](https://github.com/OneSignal/onesignal-rust-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-rust-api)


