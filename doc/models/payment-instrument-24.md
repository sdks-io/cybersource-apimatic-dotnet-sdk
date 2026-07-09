
# Payment Instrument 24

A GET link to the payment instrument supplied in the AFT

*This model accepts additional fields of type object.*

## Structure

`PaymentInstrument24`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Href` | `string` | Optional | This is the endpoint of the resource that was created by the successful request. |
| `Method` | `string` | Optional | `method` refers to the HTTP method that you can send to the `self` endpoint to retrieve details of the resource. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInstrument24 paymentInstrument24 = new PaymentInstrument24
{
    Href = "href2",
    Method = "method6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

