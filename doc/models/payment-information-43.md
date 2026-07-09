
# Payment Information 43

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation43`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentType` | [`PaymentType22`](../../doc/models/payment-type-22.md) | Optional | - |
| `EWallet` | [`EWallet5`](../../doc/models/e-wallet-5.md) | Optional | - |
| `Customer` | [`Customer63`](../../doc/models/customer-63.md) | Optional | - |
| `Card` | [`Card131`](../../doc/models/card-131.md) | Optional | - |
| `Brands` | [`List<Brand28>`](../../doc/models/brand-28.md) | Optional | This array contains the supported brands. |
| `Features` | [`Features28`](../../doc/models/features-28.md) | Optional | - |
| `Invoice` | [`Invoice`](../../doc/models/invoice.md) | Optional | - |
| `Network` | [`Network45`](../../doc/models/network-45.md) | Optional | - |
| `IssuerInformation` | [`IssuerInformation35`](../../doc/models/issuer-information-35.md) | Optional | - |
| `Bank` | [`Bank15`](../../doc/models/bank-15.md) | Optional | - |
| `AccountFeatures` | [`AccountFeatures3`](../../doc/models/account-features-3.md) | Optional | - |
| `PaymentInstrument` | [`PaymentInstrument4`](../../doc/models/payment-instrument-4.md) | Optional | - |
| `InstrumentIdentifier` | [`InstrumentIdentifier37`](../../doc/models/instrument-identifier-37.md) | Optional | - |
| `ShippingAddress` | [`ShippingAddress4`](../../doc/models/shipping-address-4.md) | Optional | - |
| `FluidData` | [`FluidData7`](../../doc/models/fluid-data-7.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

PaymentInformation43 paymentInformation43 = new PaymentInformation43
{
    PaymentType = new PaymentType22
    {
        Name = "name6",
        Type = "type6",
        Method = "method0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    EWallet = new EWallet5
    {
        Name = "name4",
        FundingSource = "fundingSource2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Customer = new Customer63
    {
        CustomerId = "customerId4",
        Id = "id0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Card = new Card131
    {
        Suffix = "suffix4",
        Prefix = "prefix4",
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        StartMonth = "startMonth6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Brands = new List<Brand28>
    {
        new Brand28
        {
            Type = "type6",
            BrandName = "brandName0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Brand28
        {
            Type = "type6",
            BrandName = "brandName0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Brand28
        {
            Type = "type6",
            BrandName = "brandName0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

