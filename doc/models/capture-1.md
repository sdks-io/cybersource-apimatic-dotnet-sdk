
# Capture 1

*This model accepts additional fields of type object.*

## Structure

`Capture1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `string` | Optional | The status of the submitted transaction.<br><br>Possible values:<br><br>- PENDING<br>- TRANSMITTED (Only for Online Capture enabled merchants) |
| `Reason` | `string` | Optional | The reason of the status.<br><br>Possible values:<br><br>- MISSING_FIELD<br>- INVALID_DATA<br>- DUPLICATE_REQUEST<br>- INVALID_MERCHANT_CONFIGURATION<br>- EXCEEDS_AUTH_AMOUNT<br>- AUTH_ALREADY_REVERSED<br>- TRANSACTION_ALREADY_SETTLED<br>- INVALID_AMOUNT<br>- MISSING_AUTH<br>- TRANSACTION_ALREADY_REVERSED_OR_SETTLED<br>- NOT_SUPPORTED |
| `Message` | `string` | Optional | The detail message related to the status and reason listed above. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Capture1 capture1 = new Capture1
{
    Status = "status0",
    Reason = "reason6",
    Message = "message2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

