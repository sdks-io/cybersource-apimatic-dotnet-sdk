
# Tms V2 Customers Response

*This model accepts additional fields of type object.*

## Structure

`TmsV2CustomersResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Links` | [`Links19`](../../doc/models/links-19.md) | Optional, Read-only | - |
| `Id` | `string` | Optional | The Id of the Customer Token.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `ObjectInformation` | [`ObjectInformation`](../../doc/models/object-information.md) | Optional | - |
| `BuyerInformation` | [`BuyerInformation12`](../../doc/models/buyer-information-12.md) | Optional | - |
| `ClientReferenceInformation` | [`ClientReferenceInformation42`](../../doc/models/client-reference-information-42.md) | Optional | - |
| `MerchantDefinedInformation` | [`List<MerchantDefinedInformation7>`](../../doc/models/merchant-defined-information-7.md) | Optional | Object containing the custom data that the merchant defines. |
| `DefaultPaymentInstrument` | [`DefaultPaymentInstrument`](../../doc/models/default-payment-instrument.md) | Optional | - |
| `DefaultShippingAddress` | [`DefaultShippingAddress`](../../doc/models/default-shipping-address.md) | Optional | - |
| `Metadata` | [`Metadata`](../../doc/models/metadata.md) | Optional, Read-only | - |
| `Embedded` | [`Embedded`](../../doc/models/embedded.md) | Optional, Read-only | Additional resources for the Customer. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

TmsV2CustomersResponse tmsV2CustomersResponse = new TmsV2CustomersResponse
{
    Links = new Links19
    {
        Self = new Self18
        {
            Href = "href0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        PaymentInstruments = new PaymentInstruments
        {
            Href = "href0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ShippingAddress = new ShippingAddress11
        {
            Href = "href0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Id = "id2",
    ObjectInformation = new ObjectInformation
    {
        Title = "title0",
        Comment = "comment8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BuyerInformation = new BuyerInformation12
    {
        MerchantCustomerId = "merchantCustomerID6",
        Email = "email6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ClientReferenceInformation = new ClientReferenceInformation42
    {
        Code = "code4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

