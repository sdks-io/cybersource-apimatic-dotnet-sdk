
# Order Information 1

*This model accepts additional fields of type object.*

## Structure

`OrderInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AmountDetails` | [`AmountDetails2`](../../doc/models/amount-details-2.md) | Optional | - |
| `InvoiceDetails` | [`InvoiceDetails2`](../../doc/models/invoice-details-2.md) | Optional | - |
| `RewardPointsDetails` | [`RewardPointsDetails`](../../doc/models/reward-points-details.md) | Optional | - |
| `BillTo` | [`BillTo1`](../../doc/models/bill-to-1.md) | Optional | - |
| `ShipTo` | [`ShipTo1`](../../doc/models/ship-to-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

OrderInformation1 orderInformation1 = new OrderInformation1
{
    AmountDetails = new AmountDetails2
    {
        TotalAmount = "totalAmount4",
        AuthorizedAmount = "authorizedAmount0",
        CashbackAmount = "cashbackAmount6",
        Currency = "currency0",
        SettlementAmount = "settlementAmount0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    InvoiceDetails = new InvoiceDetails2
    {
        Level3TransmissionStatus = "level3TransmissionStatus4",
        SalesSlipNumber = 98999,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    RewardPointsDetails = new RewardPointsDetails
    {
        PointsBeforeRedemption = "pointsBeforeRedemption8",
        PointsValueBeforeRedemption = "pointsValueBeforeRedemption0",
        PointsRedeemed = "pointsRedeemed8",
        PointsValueRedeemed = "pointsValueRedeemed8",
        PointsAfterRedemption = "pointsAfterRedemption2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    BillTo = new BillTo1
    {
        FirstName = "firstName4",
        LastName = "lastName2",
        Address1 = "address16",
        Address2 = "address20",
        Locality = "locality8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ShipTo = new ShipTo1
    {
        Firstname = "firstname2",
        Lastname = "lastname8",
        Address1 = "address12",
        Address2 = "address26",
        Locality = "locality4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

