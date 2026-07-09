
# Refresh Payment Status Request

*This model accepts additional fields of type object.*

## Structure

`RefreshPaymentStatusRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentInformation` | [`PaymentInformation14`](../../doc/models/payment-information-14.md) | Optional | - |
| `ClientReferenceInformation` | [`ClientReferenceInformation26`](../../doc/models/client-reference-information-26.md) | Optional | - |
| `AgreementInformation` | [`AgreementInformation5`](../../doc/models/agreement-information-5.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation18`](../../doc/models/processing-information-18.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

RefreshPaymentStatusRequest refreshPaymentStatusRequest = new RefreshPaymentStatusRequest
{
    PaymentInformation = new PaymentInformation14
    {
        Customer = new Customer10
        {
            CustomerId = "customerId4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        PaymentType = new PaymentType11
        {
            Name = "name6",
            Method = new Method2
            {
                Name = "name6",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ClientReferenceInformation = new ClientReferenceInformation26
    {
        Code = "code4",
        ReconciliationId = "reconciliationId2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AgreementInformation = new AgreementInformation5
    {
        AgreementId = "agreementId4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation18
    {
        ActionList = new List<string>
        {
            "actionList3",
            "actionList4",
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

