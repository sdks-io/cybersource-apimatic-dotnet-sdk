
# Invoicing V2 Invoices All Get 200 Response

*This model accepts additional fields of type object.*

## Structure

`InvoicingV2InvoicesAllGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Links` | [`Links251`](../../doc/models/links-251.md) | Optional | - |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Cybersource for all services. |
| `TotalInvoices` | `int?` | Optional | - |
| `Invoices` | [`List<Invoice1>`](../../doc/models/invoice-1.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

InvoicingV2InvoicesAllGet200Response invoicingV2InvoicesAllGet200Response = new InvoicingV2InvoicesAllGet200Response
{
    Links = new Links251
    {
        Self = new Self
        {
            Href = "/v2/invoices/?offset=1&limit=2&status=draft",
            Method = "GET",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Update = new Update
        {
            Href = "href8",
            Method = "method0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Deliver = new Deliver
        {
            Href = "href4",
            Method = "method4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Cancel = new Cancel
        {
            Href = "href4",
            Method = "method4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["next"] = ApiHelper.JsonDeserialize<object>("{\"href\":\"/v2/invoices/?offset=3&limit=2&status=draft\",\"method\":\"GET\"}"),
        ["previous"] = ApiHelper.JsonDeserialize<object>("{\"href\":\"/v2/invoices/?offset=0&limit=2&status=draft\",\"method\":\"GET\"}"),
    },
    SubmitTimeUtc = "2019-07-03T19:22:26Z",
    TotalInvoices = 123,
    Invoices = new List<Invoice1>
    {
        new Invoice1
        {
            Links = new Links251
            {
                Self = new Self
                {
                    Href = "/v2/invoices/98772",
                    Method = "GET",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                Update = new Update
                {
                    Href = "href8",
                    Method = "method0",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                Deliver = new Deliver
                {
                    Href = "href4",
                    Method = "method4",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                Cancel = new Cancel
                {
                    Href = "href4",
                    Method = "method4",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            Id = "98772",
            Status = "DRAFT",
            CreatedDate = "createdDate0",
            CustomerInformation = new CustomerInformation2
            {
                Name = "Tanya Lee",
                MerchantCustomerId = "1234",
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            InvoiceInformation = new InvoiceInformation2
            {
                DueDate = DateTime.Parse("2019-07-11"),
                ExpirationDate = DateTime.Parse("2028-08-11"),
            },
            OrderInformation = new OrderInformation62
            {
                AmountDetails = new AmountDetails62
                {
                    TotalAmount = "14249.56",
                    Currency = "USD",
                },
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        new Invoice1
        {
            Links = new Links251
            {
                Self = new Self
                {
                    Href = "/v2/invoices/98771",
                    Method = "GET",
                    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
                },
                Update = new Update
                {
                    Href = "/v2/invoices/A123",
                    Method = "PUT",
                },
                Deliver = new Deliver
                {
                    Href = "/v2/invoices/A123/delivery",
                    Method = "POST",
                },
                Cancel = new Cancel
                {
                    Href = "/v2/invoices/A123/cancelation",
                    Method = "POST",
                },
                ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
            },
            Id = "98771",
            Status = "DRAFT",
            CreatedDate = "2018-08-11T22:47:57Z",
            CustomerInformation = new CustomerInformation2
            {
                Name = "Tanya Lee",
                MerchantCustomerId = "1234",
                ["firstName"] = ApiHelper.JsonDeserialize<object>("\"Tanya\""),
                ["lastName"] = ApiHelper.JsonDeserialize<object>("\"Lee\""),
                ["company"] = ApiHelper.JsonDeserialize<object>("{\"name\":\"ABC\"}"),
            },
            InvoiceInformation = new InvoiceInformation2
            {
                DueDate = DateTime.Parse("2019-07-11"),
                ExpirationDate = DateTime.Parse("2028-08-11"),
            },
            OrderInformation = new OrderInformation62
            {
                AmountDetails = new AmountDetails62
                {
                    TotalAmount = "14249.56",
                    Currency = "USD",
                },
            },
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

