
# Risk Information 11

*This model accepts additional fields of type object.*

## Structure

`RiskInformation11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Providers` | [`Providers`](../../doc/models/providers.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RiskInformation11 riskInformation11 = new RiskInformation11
{
    Providers = new Providers
    {
        Fingerprint = new Fingerprint
        {
            TrueIpaddress = "true_ipaddress6",
            Hash = "hash2",
            SmartId = "smartId6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

