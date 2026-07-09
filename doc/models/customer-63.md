
# Customer 63

*This model accepts additional fields of type object.*

## Structure

`Customer63`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CustomerId` | `string` | Optional | Unique identifier for the customer's card and billing information.<br><br>When you use Payment Tokenization or Recurring Billing and you include this value in<br>your request, many of the fields that are normally required for an authorization or credit<br>become optional.<br><br>**NOTE** When you use Payment Tokenization or Recurring Billing, the value for the Customer ID is actually the Cybersource payment token for a customer. This token stores information such as the consumer’s card number so it can be applied towards bill payments, recurring payments, or one-time payments. By using this token in a payment API request, the merchant doesn't need to pass in data such as the card number or expiration date in the request itself. |
| `Id` | `string` | Optional | Unique identifier for the Customer token that was created as part of a bundled TOKEN_CREATE action.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Customer63 customer63 = new Customer63
{
    CustomerId = "customerId2",
    Id = "id8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

