
# Providers

*This model accepts additional fields of type object.*

## Structure

`Providers`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Fingerprint` | [`Fingerprint`](../../doc/models/fingerprint.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Providers providers = new Providers
{
    Fingerprint = new Fingerprint
    {
        TrueIpaddress = "true_ipaddress6",
        Hash = "hash2",
        SmartId = "smartId6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

