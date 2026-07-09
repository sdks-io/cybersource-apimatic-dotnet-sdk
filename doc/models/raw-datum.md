
# Raw Datum

*This model accepts additional fields of type object.*

## Structure

`RawDatum`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | `string` | Optional | Field that contains the device fingerprint data from the specified provider. The value should be Base64 encoded. |
| `Provider` | `string` | Optional | Possible values:<br><br>- cardinal<br>- inauth<br>- threatmetrix<br><br>**Constraints**: *Maximum Length*: `32` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

RawDatum rawDatum = new RawDatum
{
    Data = "data4",
    Provider = "provider6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

