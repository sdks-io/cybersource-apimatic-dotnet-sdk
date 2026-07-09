
# Payment Information 5

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Card` | [`Card4`](../../doc/models/card-4.md) | Optional | - |
| `Bank` | [`Bank2`](../../doc/models/bank-2.md) | Optional | - |
| `TokenizedCard` | [`TokenizedCard`](../../doc/models/tokenized-card.md) | Optional | - |
| `FluidData` | [`FluidData`](../../doc/models/fluid-data.md) | Optional | - |
| `Customer` | [`Customer`](../../doc/models/customer.md) | Optional | - |
| `PaymentInstrument` | [`PaymentInstrument`](../../doc/models/payment-instrument.md) | Optional | - |
| `InstrumentIdentifier` | [`InstrumentIdentifier`](../../doc/models/instrument-identifier.md) | Optional | - |
| `ShippingAddress` | [`ShippingAddress`](../../doc/models/shipping-address.md) | Optional | - |
| `LegacyToken` | [`LegacyToken`](../../doc/models/legacy-token.md) | Optional | - |
| `PaymentType` | [`PaymentType3`](../../doc/models/payment-type-3.md) | Optional | - |
| `EWallet` | [`EWallet2`](../../doc/models/e-wallet-2.md) | Optional | - |
| `PaymentAccountReference` | [`PaymentAccountReference`](../../doc/models/payment-account-reference.md) | Optional | - |
| `ThirdPartyToken` | [`ThirdPartyToken`](../../doc/models/third-party-token.md) | Optional | - |
| `InitiationChannel` | `string` | Optional | Mastercard-defined code that indicates how the account information was obtained for credit authorization transactions.<br><br>Possible values:<br><br>- `00`: Card (default)<br>- `01`: Mobile network operator (MNO) controlled removable secure element (SIM or UICC) personalized for use with a mobile phone or smartphone<br>- `02`: Key fob<br>- `03`: Watch<br>- `04`: Mobile tag<br>- `05`: Wristband<br>- `06`: Mobile phone case or sleeve<br>- `07`: Mobile phone or smartphone with fixed (nonremovable) secure element controlled by the MNO (for example, code division multiple access (CDMA))<br>- `08`: Removable secure element not controlled by the MNO (for example, memory card personalized for use with a mobile phone or smartphone)<br>- `09`: Mobile phone or smartphone with a fixed (nonremovable) secure element not controlled by the MNO<br>- `10`: MNO-controlled removable secure element (SIM or UICC) personalized for use with a tablet or e-book<br>- `11`: Tablet or e-book with a fixed (nonremovable) secure element controlled by the MNO<br>- `12`: Removable secure element not controlled by the MNO (for example, memory card personalized for use with a tablet or e-book)<br>- `13`: Tablet or e-book with fixed (nonremovable) secure element not controlled by the MNO<br>- `14` - `99`: Reserved for future use<br><br>This field flows in ISO Field 104 DSID 65 Tag 04.<br><br>This field is supported for Mastercard credit authorization transactions.<br><br>#### Used by<br><br>**Credit Authorization (Standalone)**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `2` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation5 paymentInformation5 = new PaymentInformation5
{
    Card = new Card4
    {
        Number = "number6",
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        Type = "type4",
        AccountEncoderId = "accountEncoderId8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Bank = new Bank2
    {
        Account = new Account3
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
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenizedCard = new TokenizedCard
    {
        Number = "number2",
        ExpirationMonth = "expirationMonth0",
        ExpirationYear = "expirationYear4",
        Type = "type0",
        Cryptogram = "cryptogram0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    FluidData = new FluidData
    {
        KeySerialNumber = "keySerialNumber4",
        Descriptor = "descriptor0",
        MValue = "value0",
        Encoding = "encoding0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Customer = new Customer
    {
        CustomerId = "customerId4",
        Id = "id0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

