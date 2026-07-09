
# Bank Transfer Options 4

*This model accepts additional fields of type object.*

## Structure

`BankTransferOptions4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SecCode` | `string` | Optional | Specifies the authorization method for the transaction.<br><br>#### TeleCheck<br><br>Possible Values:<br><br>- `ARC`: account receivable conversion<br>- `CCD`: corporate cash disbursement<br>- `POP`: point of purchase conversion<br>- `PPD`: prearranged payment and deposit entry<br>- `TEL`: telephone-initiated entry<br>- `WEB`: internet-initiated entry<br><br># For details, see `ecp_sec_code` field description in the [Electronic Check Services Using the SCMP API Guide.](https://apps.cybersource.com/library/documentation/dev_guides/EChecks_SCMP_API/html/)<br><br>**Constraints**: *Maximum Length*: `3` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BankTransferOptions4 bankTransferOptions4 = new BankTransferOptions4
{
    SecCode = "SECCode8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

