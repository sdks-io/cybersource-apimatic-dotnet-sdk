
# Payment Information 38

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation38`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Card` | [`Card127`](../../doc/models/card-127.md) | Optional | - |
| `TokenizedCard` | [`TokenizedCard19`](../../doc/models/tokenized-card-19.md) | Optional | - |
| `Customer` | [`Customer56`](../../doc/models/customer-56.md) | Optional | - |
| `PaymentInstrument` | [`PaymentInstrument23`](../../doc/models/payment-instrument-23.md) | Optional | - |
| `InstrumentIdentifier` | [`InstrumentIdentifier34`](../../doc/models/instrument-identifier-34.md) | Optional | - |
| `AccountType` | `string` | Optional | If supported, the `accountType` can specify what type of account is used by the issuer. Must be a valid value:<br><br>- `00`-Not applicable<br>- `10`-Saving account<br>- `20`-Checking account<br>- `30`-Credit card account<br>- `40`-Universal account<br><br>**Constraints**: *Pattern*: `^(\s{0,2}\|.{2})$` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation38 paymentInformation38 = new PaymentInformation38
{
    Card = new Card127
    {
        Type = "type4",
        SecurityCode = "securityCode2",
        Number = "number6",
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenizedCard = new TokenizedCard19
    {
        Cryptogram = "cryptogram0",
        ExpirationMonth = "expirationMonth0",
        ExpirationYear = "expirationYear4",
        Number = "number2",
        SecurityCode = "securityCode6",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Customer = new Customer56
    {
        Id = "id0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInstrument = new PaymentInstrument23
    {
        Id = "id0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    InstrumentIdentifier = new InstrumentIdentifier34
    {
        Id = "id4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

