
# Validate Export Compliance Request

*This model accepts additional fields of type object.*

## Structure

`ValidateExportComplianceRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation49`](../../doc/models/client-reference-information-49.md) | Optional | - |
| `OrderInformation` | [`OrderInformation42`](../../doc/models/order-information-42.md) | Optional | - |
| `BuyerInformation` | [`BuyerInformation40`](../../doc/models/buyer-information-40.md) | Optional | - |
| `DeviceInformation` | [`DeviceInformation17`](../../doc/models/device-information-17.md) | Optional | - |
| `ExportComplianceInformation` | [`ExportComplianceInformation`](../../doc/models/export-compliance-information.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

ValidateExportComplianceRequest validateExportComplianceRequest = new ValidateExportComplianceRequest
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
    OrderInformation = new OrderInformation42
    {
        BillTo = new BillTo68
        {
            Address1 = "address16",
            Country = "country2",
            Locality = "locality8",
            PostalCode = "postalCode0",
            Email = "email8",
            Address2 = "address20",
            Address3 = "address38",
            Address4 = "address42",
            AdministrativeArea = "administrativeArea4",
            Company = new Company5
            {
                Name = "name0",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ShipTo = new ShipTo31
        {
            Country = "country8",
            FirstName = "firstName0",
            LastName = "lastName8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        LineItems = new List<LineItem15>
        {
            new LineItem15
            {
                UnitPrice = "unitPrice8",
                AllowedExportCountries = new List<string>
                {
                    "allowedExportCountries4",
                    "allowedExportCountries5",
                },
                RestrictedExportCountries = new List<string>
                {
                    "restrictedExportCountries6",
                    "restrictedExportCountries7",
                },
                Quantity = 132,
                ProductSku = "productSKU0",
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
    DeviceInformation = new DeviceInformation17
    {
        IpAddress = "ipAddress6",
        HostName = "hostName8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ExportComplianceInformation = new ExportComplianceInformation
    {
        AddressOperator = "addressOperator8",
        Weights = new Weights
        {
            Address = "address2",
            Company = "company4",
            Name = "name6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        SanctionLists = new List<string>
        {
            "sanctionLists9",
            "sanctionLists0",
            "sanctionLists1",
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

