
# Custom Redirect Urls

Object containing custom redirect URLs for different payment outcomes. Each property allows specifying a URL to which the customer will be redirected after a payment event.

*This model accepts additional fields of type object.*

## Structure

`CustomRedirectUrls`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentAccepted` | `string` | Optional | URL to redirect the customer after a successful payment. If not provided, the default page and message will be shown.<br><br>**Constraints**: *Maximum Length*: `500` |
| `PaymentRejected` | `string` | Optional | URL to redirect the customer after a payment is rejected. If not provided, the default page and message will be shown.<br><br>**Constraints**: *Maximum Length*: `500` |
| `PaymentPending` | `string` | Optional | URL to redirect the customer after a payment is pending. If not provided, the default page and message will be shown.<br><br>**Constraints**: *Maximum Length*: `500` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CustomRedirectUrls customRedirectUrls = new CustomRedirectUrls
{
    PaymentAccepted = "paymentAccepted6",
    PaymentRejected = "paymentRejected6",
    PaymentPending = "paymentPending2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

