
# Payment Instrument List

*This model accepts additional fields of type object.*

## Structure

`PaymentInstrumentList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Links` | [`Links85`](../../doc/models/links-85.md) | Optional, Read-only | - |
| `Offset` | `int?` | Optional, Read-only | The offset parameter supplied in the request.<br><br>**Default**: `0` |
| `Limit` | `int?` | Optional, Read-only | The limit parameter supplied in the request.<br><br>**Default**: `20` |
| `Count` | `int?` | Optional, Read-only | The number of Payment Instruments returned in the array. |
| `Total` | `int?` | Optional, Read-only | The total number of Payment Instruments associated with the Customer or Instrument Identifier. |
| `Embedded` | [`Embedded12`](../../doc/models/embedded-12.md) | Optional, Read-only | Payment Instrument Resources. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInstrumentList paymentInstrumentList = new PaymentInstrumentList
{
    Links = new Links85
    {
        Self = new Self83
        {
            Href = "href0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        First = new First
        {
            Href = "href2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Prev = new Prev
        {
            Href = "href8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Next = new Next
        {
            Href = "href4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Last = new Last
        {
            Href = "href2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Offset = 0,
    Limit = 20,
    Count = 1,
    Total = 1,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

