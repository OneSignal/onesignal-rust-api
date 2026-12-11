# InAppMessageTriggerCondition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | Option<**String**> | UUID of the condition. Returned in responses. Optional in requests. | [optional]
**kind** | **String** | `custom` compares a trigger your app sets through the SDK. `session_time` is seconds since the current session started. `min_time_since` is seconds since the last in-app message was shown. | 
**property** | Option<**String**> | The trigger key your app sets through the SDK. Required for `custom`. Omit for the time kinds. | [optional]
**operator** | **String** | How the trigger value is compared with `value`. | 
**value** | Option<[**serde_json::Value**](.md)> | A string for `custom`. An integer from `1` to `2147483647` for `session_time` and `min_time_since`. Not required for `custom` with `exists` or `not_exists`. | [optional]

[[Back to API list]](https://github.com/OneSignal/onesignal-rust-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-rust-api)


