# Mudbase.SDK.Model.ProjectSmsByoPatchRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Enabled** | **bool** |  | [optional] 
**Provider** | **string** |  | [optional] 
**DefaultFrom** | **string** | Default sender. Use E.164 format for phone-number senders; alphanumeric or approved sender IDs depend on the provider&#39;s rules. | [optional] 
**Config** | **Dictionary&lt;string, Object&gt;** | Provider credentials and options (encrypted at rest). Required keys when enabling BYO: **twilio**: &#x60;accountSid&#x60;, &#x60;authToken&#x60;. Optional &#x60;from&#x60;. **termii**: &#x60;apiKey&#x60;. Optional &#x60;from&#x60;. **africastalking**: &#x60;username&#x60;, &#x60;apiKey&#x60;. Optional &#x60;from&#x60;.  | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

