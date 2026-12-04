# JourneyEarlyExitRulesOnSegment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**included_segment_ids** | Option<**Vec<String>**> | The user exits the Journey when they belong to any included segment and no excluded segments. | [optional]
**excluded_segment_ids** | Option<**Vec<String>**> | If the user belongs to any excluded segment, this rule does not trigger an exit. The response omits this field when the list is empty. | [optional]

[[Back to API list]](https://github.com/OneSignal/onesignal-rust-api#full-api-reference) [[Back to README]](https://github.com/OneSignal/onesignal-rust-api)


