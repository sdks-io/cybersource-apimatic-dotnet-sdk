
# Billing Period

Billing Frequency

*This model accepts additional fields of type object.*

## Structure

`BillingPeriod`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Length` | `string` | Optional | Example:<br><br>- If length=1 & unit=month then charge every month<br>- If length=7 & unit=day then charge every 7th day |
| `Unit` | `string` | Optional | Calendar unit values.<br>possible values:<br><br>- `D` - day<br>- `M` - month<br>- `W` - week<br>- `Y` - year |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

BillingPeriod billingPeriod = new BillingPeriod
{
    Length = "length6",
    Unit = "unit2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

