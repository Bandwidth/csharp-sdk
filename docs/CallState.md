# Bandwidth.Standard.Model.CallState

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApplicationId** | **string** | The application id associated with the call. | [optional] 
**AccountId** | **string** | The account id associated with the call. | [optional] 
**CallId** | **string** | The programmable voice API call ID. | [optional] 
**ParentCallId** | **string** | The A-leg call id, set only if this call is the B-leg of a [&#x60;&lt;Transfer&gt;&#x60;](/docs/voice/bxml/transfer). | [optional] 
**To** | **string** | The phone number that received the call, in E.164 format (e.g. +15555555555), or if the call was to a SIP URI, the SIP URI. | [optional] 
**From** | **string** | The phone number that made the call, in E.164 format (e.g. +15555555555). | [optional] 
**Direction** | **CallDirectionEnum** |  | [optional] 
**State** | **string** | The current state of the call. Current possible values are &#x60;queued&#x60;, &#x60;initiated&#x60;, &#x60;answered&#x60; and &#x60;disconnected&#x60;. Additional states may be added in the future, so your application must be tolerant of unknown values. | [optional] 
**StirShaken** | **Dictionary&lt;string, string&gt;** | For inbound calls, the Bandwidth STIR/SHAKEN implementation will verify the information provided in the inbound invite request &#x60;Identity&#x60; header. The verification status is stored in the call state &#x60;stirShaken&#x60; property as follows.  | Property          | Description | |:- -- -- -- -- -- -- -- -- -|:- -- -- -- -- -- -| | verstat | (optional) The verification status indicating whether the verification was successful or not. Possible values are &#x60;TN-Validation-Passed&#x60; or &#x60;TN-Validation-Failed&#x60;. | | attestationIndicator | (optional) The attestation level verified by Bandwidth. Possible values are &#x60;A&#x60; (full), &#x60;B&#x60; (partial) or &#x60;C&#x60; (gateway). | | originatingId | (optional) A unique origination identifier. |  Note that these are common properties but that the &#x60;stirShaken&#x60; object is free form and can contain other key-value pairs.  More information: [Understanding STIR/SHAKEN](https://www.bandwidth.com/regulations/stir-shaken). | [optional] 
**RequestedAttestationLevel** | **AttestationLevelEnum** | The &#x60;requestedAttestationLevel&#x60; provided in the Create Call request or the [&#x60;&lt;Transfer&gt;&#x60;](/docs/voice/bxml/transfer) verb that created this call, if any. This is the level you requested, which can differ from the level the call is ultimately signed with. | [optional] 
**Identity** | **string** | The &#x60;Identity&#x60; header value associated with the call. For inbound calls, this is the value of the &#x60;Identity&#x60; header from the inbound invite request, present only if the account is configured to forward this header. For outbound calls, this is the &#x60;identity&#x60; value provided in the Create Call request or the [&#x60;&lt;Transfer&gt;&#x60;](/docs/voice/bxml/transfer) verb that created this call, if any. | [optional] 
**EnqueuedTime** | **DateTime?** | The time this call was placed in queue. | [optional] 
**StartTime** | **DateTime?** | The time the call was initiated, in ISO 8601 format. &#x60;null&#x60; if the call is still in your queue. | [optional] 
**AnswerTime** | **DateTime?** | Populated once the call has been answered, with the time in ISO 8601 format. | [optional] 
**EndTime** | **DateTime?** | Populated once the call has ended, with the time in ISO 8601 format. | [optional] 
**DisconnectCause** | **string** | | Cause | Description | |:- -- -- -|:- -- -- -- -- -- -| | &#x60;hangup&#x60;| One party hung up the call, a [&#x60;&lt;Hangup&gt;&#x60;](../../bxml/verbs/hangup.md) verb was executed, or there was no more BXML to execute; it indicates that the call ended normally. | | &#x60;busy&#x60; | Callee was busy. | | &#x60;timeout&#x60; | Call wasn&#39;t answered before the &#x60;callTimeout&#x60; was reached. | | &#x60;cancel&#x60; | Call was cancelled by its originator while it was ringing. | | &#x60;rejected&#x60; | Call was rejected by the callee. | | &#x60;callback-error&#x60; | BXML callback couldn&#39;t be delivered to your callback server. | | &#x60;invalid-bxml&#x60; | Invalid BXML was returned in response to a callback. | | &#x60;application-error&#x60; | An unsupported action was tried on the call, e.g. trying to play a .ogg audio. | | &#x60;account-limit&#x60; | Account rate limits were reached. | | &#x60;node-capacity-exceeded&#x60; | System maximum capacity was reached. | | &#x60;error&#x60; | Some error not described in any of the other causes happened on the call. | | &#x60;unknown&#x60; | Unknown error happened on the call. |  Note: This list is not exhaustive and other values can appear in the future. | [optional] 
**ErrorMessage** | **string** | Populated only if the call ended with an error, with text explaining the reason. | [optional] 
**ErrorId** | **string** | Populated only if the call ended with an error, with a Bandwidth internal id that references the error event. | [optional] 
**LastUpdate** | **DateTime** | The last time the call had a state update, in ISO 8601 format. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

