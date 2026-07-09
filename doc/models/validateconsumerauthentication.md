
# Validateconsumerauthentication

*This model accepts additional fields of type object.*

## Structure

`Validateconsumerauthentication`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Optional | The status for payerAuthentication 201 enroll and validate calls. Possible values are:<br><br>- `AUTHENTICATION_SUCCESSFUL`<br>- `PENDING_AUTHENTICATION`<br>- `AUTHENTICATION_FAILED` |
| `Reason` | `string` | Optional | The reason of the status. Possible values are:<br><br>- `INVALID_MERCHANT_CONFIGURATION`<br>- `CONSUMER_AUTHENTICATION_REQUIRED`<br>- `CONSUMER_AUTHENTICATION_FAILED`<br>- `AUTHENTICATION_FAILED` |
| `Message` | `string` | Optional | The message describing the reason of the status. Value is:<br><br>- Encountered a Payer Authentication problem. Payer could not be authenticated. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Validateconsumerauthentication validateconsumerauthentication = new Validateconsumerauthentication
{
    Status = "status2",
    Reason = "reason8",
    Message = "message4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

