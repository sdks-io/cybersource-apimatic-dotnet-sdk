
# Processing Information 68

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation68`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `BinSource` | `string` | Optional | Bin Source File Identifier.<br><br>Possible values:<br><br>- itmx<br>- rupay |
| `PayoutOptions` | [`PayoutOptions`](../../doc/models/payout-options.md) | Optional | Payout fields request parameters |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation68 processingInformation68 = new ProcessingInformation68
{
    BinSource = "binSource0",
    PayoutOptions = new PayoutOptions
    {
        PayoutInquiry = false,
        NetworkId = "networkId2",
        AcquirerBin = "acquirerBin8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

