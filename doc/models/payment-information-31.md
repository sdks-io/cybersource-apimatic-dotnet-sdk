
# Payment Information 31

Contains the payment data for this transaction.

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation31`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Card` | [`Card120`](../../doc/models/card-120.md) | Optional | Use this for a non-tokenized payment card. |
| `TokenizedCard` | [`TokenizedCard14`](../../doc/models/tokenized-card-14.md) | Optional | Use this object to submit a payment network token instead of card-based values. |
| `Customer` | [`Customer`](../../doc/models/customer.md) | Optional | - |
| `Bank` | [`Bank`](../../doc/models/bank.md) | Optional | - |
| `Method` | `string` | Optional | Method of payment used for the order. This field can contain one of the following values:<br><br>- `consumer` (default): Customer credit card<br>- `corporate`: Corporate credit card<br>- `debit`: Debit card, such as a Maestro (UK Domestic) card<br>- `cod`: Collect on delivery<br>- `check`: Electronic check<br>- `p2p`: Person-to-person payment<br>- `private1`: Private label credit card<br>- `other`: Other payment method<br><br>**Constraints**: *Maximum Length*: `10` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation31 paymentInformation31 = new PaymentInformation31
{
    Card = new Card120
    {
        Number = "number6",
        Type = "type4",
        Bin = "bin6",
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenizedCard = new TokenizedCard14
    {
        TransactionType = "transactionType4",
        Type = "type0",
        Number = "number2",
        ExpirationMonth = "expirationMonth0",
        ExpirationYear = "expirationYear4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Customer = new Customer
    {
        CustomerId = "customerId4",
        Id = "id0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Bank = new Bank
    {
        Account = new Account
        {
            Type = "type0",
            Number = "number8",
            EncoderId = "encoderId4",
            CheckNumber = "checkNumber6",
            CheckImageReferenceNumber = "checkImageReferenceNumber2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        RoutingNumber = "routingNumber0",
        Iban = "iban2",
        SwiftCode = "swiftCode0",
        Code = "code6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Method = "method6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

