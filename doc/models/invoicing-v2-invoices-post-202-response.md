
# Invoicing V2 Invoices Post 202 Response

*This model accepts additional fields of type object.*

## Structure

`InvoicingV2InvoicesPost202Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SubmitTimeUtc` | `string` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Cybersource for all services. |
| `Status` | `string` | Optional | The status of the invoice.<br><br>Possible values:<br><br>- DRAFT<br>- CREATED<br>- SENT<br>- PARTIAL<br>- PAID<br>- CANCELED<br>- PENDING |
| `Reason` | `string` | Optional | The reason of the status.<br><br>Possible values:<br><br>- ACCEPTED |
| `Message` | `string` | Optional | The detail message related to the status and reason listed above. |
| `Details` | [`List<Detail>`](../../doc/models/detail.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

InvoicingV2InvoicesPost202Response invoicingV2InvoicesPost202Response = new InvoicingV2InvoicesPost202Response
{
    SubmitTimeUtc = "2019-06-28T20:21:48Z",
    Status = "ACCEPTED",
    Reason = "ACCEPTED",
    Message = "Invoice ID 98753 created but failed to send an email. Send the invoice separately.",
    Details = new List<Detail>
    {
        new Detail
        {
            Field = "field4",
            Reason = "reason6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

