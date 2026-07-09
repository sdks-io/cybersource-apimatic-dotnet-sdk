
# Verify Customer Address Request

*This model accepts additional fields of type object.*

## Structure

`VerifyCustomerAddressRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation49`](../../doc/models/client-reference-information-49.md) | Optional | - |
| `OrderInformation` | [`OrderInformation41`](../../doc/models/order-information-41.md) | Optional | - |
| `BuyerInformation` | [`BuyerInformation40`](../../doc/models/buyer-information-40.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

VerifyCustomerAddressRequest verifyCustomerAddressRequest = new VerifyCustomerAddressRequest
{
    ClientReferenceInformation = new ClientReferenceInformation49
    {
        Code = "code4",
        Comments = "comments2",
        Partner = new Partner16
        {
            DeveloperId = "developerId0",
            SolutionId = "solutionId2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    OrderInformation = new OrderInformation41
    {
        BillTo = new BillTo67
        {
            Address1 = "address16",
            Country = "country2",
            Locality = "locality8",
            PostalCode = "postalCode0",
            Address2 = "address20",
            Address3 = "address38",
            Address4 = "address42",
            AdministrativeArea = "administrativeArea4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ShipTo = new ShipTo30
        {
            Address1 = "address12",
            Country = "country8",
            Address2 = "address26",
            Address3 = "address34",
            Address4 = "address48",
            AdministrativeArea = "administrativeArea0",
            Locality = "locality4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        LineItems = new List<LineItem14>
        {
            new LineItem14
            {
                UnitPrice = "unitPrice8",
                Quantity = 132,
                ProductSku = "productSKU0",
                ProductRisk = "productRisk4",
                ProductName = "productName8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BuyerInformation = new BuyerInformation40
    {
        MerchantCustomerId = "merchantCustomerId4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

