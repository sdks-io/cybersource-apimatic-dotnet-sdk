
# Bank Transfer Options 23

*This model accepts additional fields of type object.*

## Structure

`BankTransferOptions23`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SecCode` | `string` | Optional | Specifies the authorization method for the transaction.<br><br>Possible values:<br><br>- `ARC`: account receivable conversion<br>- `CCD`: corporate cash disbursement<br>- `POP`: point of purchase conversion<br>- `PPD`: prearranged payment and deposit entry<br>- `TEL`: telephone-initiated entry<br>- `WEB`: internet-initiated entry |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BankTransferOptions23 bankTransferOptions23 = new BankTransferOptions23
{
    SecCode = "secCode0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

