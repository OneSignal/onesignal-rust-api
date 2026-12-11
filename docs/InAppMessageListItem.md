# InAppMessageListItem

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

[[Back to API list]](https://github.com/OneSignal/onesignal-rust-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-rust-api)


