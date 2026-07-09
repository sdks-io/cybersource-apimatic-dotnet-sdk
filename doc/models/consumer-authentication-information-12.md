
# Consumer Authentication Information 12

*This model accepts additional fields of type object.*

## Structure

`ConsumerAuthenticationInformation12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Xid` | `string` | Optional | Transaction identifier.<br><br>**Constraints**: *Maximum Length*: `40` |
| `TransactionId` | `string` | Optional | Payer auth Transaction identifier. |
| `EciRaw` | `string` | Optional | Raw electronic commerce indicator (ECI).<br><br>**Constraints**: *Maximum Length*: `2` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ConsumerAuthenticationInformation12 consumerAuthenticationInformation12 = new ConsumerAuthenticationInformation12
{
    Xid = "xid4",
    TransactionId = "transactionId6",
    EciRaw = "eciRaw6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

