
# Add Negative List Request

*This model accepts additional fields of type object.*

## Structure

`AddNegativeListRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OrderInformation` | [`OrderInformation40`](../../doc/models/order-information-40.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation36`](../../doc/models/payment-information-36.md) | Optional | Contains the payment data for updating in List Management. |
| `ClientReferenceInformation` | [`ClientReferenceInformation49`](../../doc/models/client-reference-information-49.md) | Optional | - |
| `DeviceInformation` | [`DeviceInformation16`](../../doc/models/device-information-16.md) | Optional | - |
| `RiskInformation` | [`RiskInformation8`](../../doc/models/risk-information-8.md) | Optional | - |
| `BuyerInformation` | [`BuyerInformation39`](../../doc/models/buyer-information-39.md) | Optional | Contains information about the buyer. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

AddNegativeListRequest addNegativeListRequest = new AddNegativeListRequest
{
    OrderInformation = new OrderInformation40
    {
        Address = new Address
        {
            Address1 = "address14",
            Address2 = "address28",
            Locality = "locality6",
            Country = "country0",
            AdministrativeArea = "administrativeArea2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        BillTo = new BillTo66
        {
            Address1 = "address16",
            Address2 = "address20",
            AdministrativeArea = "administrativeArea4",
            Country = "country2",
            Locality = "locality8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ShipTo = new ShipTo29
        {
            Address1 = "address12",
            Address2 = "address26",
            AdministrativeArea = "administrativeArea0",
            Country = "country8",
            Locality = "locality4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        LineItems = new List<LineItem13>
        {
            new LineItem13
            {
                UnitPrice = "unitPrice8",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation36
    {
        Card = new Card124
        {
            Number = "number6",
            Type = "type4",
            Bin = "bin6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Bank = new Bank14
        {
            AccountNumber = "accountNumber6",
            Code = "code6",
            Country = "country2",
            Iban = "iban2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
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
    DeviceInformation = new DeviceInformation16
    {
        IpAddress = "ipAddress6",
        NetworkIpAddress = "networkIpAddress2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    RiskInformation = new RiskInformation8
    {
        MarkingDetails = new MarkingDetails
        {
            Notes = "notes4",
            Reason = "reason0",
            RecordName = "recordName8",
            Action = "action8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

