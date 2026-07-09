
# Payment Information

*This model accepts additional fields of type object.*

## Structure

`PaymentInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Card` | [`Card`](../../doc/models/card.md) | Optional | - |
| `TokenizedCard` | [`TokenizedCard`](../../doc/models/tokenized-card.md) | Optional | - |
| `TokenizedPaymentMethod` | [`TokenizedPaymentMethod`](../../doc/models/tokenized-payment-method.md) | Optional | - |
| `DirectDebit` | [`DirectDebit`](../../doc/models/direct-debit.md) | Optional | - |
| `FluidData` | [`FluidData`](../../doc/models/fluid-data.md) | Optional | - |
| `Customer` | [`Customer`](../../doc/models/customer.md) | Optional | - |
| `PaymentInstrument` | [`PaymentInstrument`](../../doc/models/payment-instrument.md) | Optional | - |
| `InstrumentIdentifier` | [`InstrumentIdentifier`](../../doc/models/instrument-identifier.md) | Optional | - |
| `ShippingAddress` | [`ShippingAddress`](../../doc/models/shipping-address.md) | Optional | - |
| `LegacyToken` | [`LegacyToken`](../../doc/models/legacy-token.md) | Optional | - |
| `Bank` | [`Bank`](../../doc/models/bank.md) | Optional | - |
| `Options` | [`Options`](../../doc/models/options.md) | Optional | - |
| `PaymentType` | [`PaymentType`](../../doc/models/payment-type.md) | Optional | - |
| `InitiationChannel` | `string` | Optional | Mastercard-defined code that indicates how the account information was obtained.<br><br>- `00`: Card<br>- `01`: Mobile Network Operator (MNO) controlled removable secure element (SIM or UICC) personalized for use with a mobile phone or smartphone<br>- `02`: Key fob<br>- `03`: Watch using a contactless chip or a fixed (non-removable) secure element not controlled by the MNO<br>- `04`: Mobile tag<br>- `05`: Wristband<br>- `06`: Mobile phone case or sleeve<br>- `07`: Mobile phone or smartphone with a fixed (non-removable) secure element controlled by the MNO,for example, code division multiple access (CDMA)<br>- `08`: Removable secure element not controlled by the MNO, for example, memory card personalized forused with a mobile phone or smartphone<br>- `09`: Mobile Phone or smartphone with a fixed (non-removable) secure element not controlled by the MNO<br>- `10`: MNO controlled removable secure element (SIM or UICC) personalized for use with a tablet or e-book<br>- `11`: Tablet or e-book with a fixed (non-removable) secure element controlled by the MNO<br>- `12`: Removable secure element not controlled by the MNO, for example, memory card personalized foruse with a tablet or e-book<br>- `13`: Tablet or e-book with fixed (non-removable) secure element not controlled by the MNO<br>- `14`: Mobile phone or smartphone with a payment application running in a host processor<br>- `15`: Tablet or e-book with a payment application running in a host processor<br>- `16`: Mobile phone or smartphone with a payment application running in the Trusted ExecutionEnvironment (TEE) of a host processor<br>- `17`: Tablet or e-book with a payment application running in the TEE of a host processor<br>- `18`: Watch with a payment application running in the TEE of a host processor<br>- `19`: Watch with a payment application running in a host processor<br><br>Values from 20–99 exclusively indicate the form factor only without also indicating the storage technology<br><br>- `20`: Card<br>- `21`: Phone e.g. Mobile Phone<br>- `22`: Tablet/e-reader<br>- `23`: Watch/Wristband e.g. Watch or wristband, including a fitness band, smart strap, disposable band, watch add-on, and security/ID band<br>- `24`: Sticker<br>- `25`: PC<br>- `26`: Device Peripheral e.g. mobile phone case or sleeve<br>- `27`: Tag e.g. key fob or mobile tag<br>- `28`: Jewelry e.g. ring, bracelet, necklace and cuff links<br>- `29`: Fashion Accessory e.g. handbag, bag charm and glasses<br>- `30`: Garment e.g. dress<br>- `31`: Domestic Appliance e.g refrigerator, washing machine<br>- `32`: Vehicle e.g. vehicle, including vehicle attached devices<br>- `33`: Media/Gaming Device e.g. media or gaming device, including a set top box, media player and television<br><br>34–99 are reserved for future form factors. Any value in this range may occur within form factor and transaction data without prior notice.<br><br>This field is supported only for Mastercard on CyberSource through VisaNet.<br>When initiation channel is not provided via this API field, the value is extracted from EMV tag 9F6E for Mastercard transactions. To enable this feature please call support.<br><br>#### Used by<br><br>**Authorization**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `2` |
| `Sepa` | [`Sepa`](../../doc/models/sepa.md) | Optional | - |
| `EWallet` | [`EWallet`](../../doc/models/e-wallet.md) | Optional | - |
| `PaymentAccountReference` | [`PaymentAccountReference`](../../doc/models/payment-account-reference.md) | Optional | - |
| `ThirdPartyToken` | [`ThirdPartyToken`](../../doc/models/third-party-token.md) | Optional | - |
| `MerchantLimitedAcceptanceIndicator` | `string` | Optional | Mastercard One Credential merchant limited acceptance indicator. Mastercard One Credential connects multiple Mastercard payment methods and allows cardhollers to access various options and set payment preferences.<br><br>This field indicates which Mastercard One Credential funding PAN acceptance brands should NOT be assigned for this transaction.<br><br>This field flows in ISO field 34, DSID 02 tag DB, mapped to Mastercard Data Element (DE) 48, Sub element 02, Subfield 01.<br><br>Possible values:<br><br>- `C`: Do not assign a Mastercard One Credential funding PAN containing the Mastercard Credit Acceptance Brand for this transaction<br>- `D`: Do not assign a Mastercard One Credential funding PAN containing the Debit Mastercard Acceptance Brand for this transaction<br>- `M`: Do not assign a Mastercard One Credential funding PAN containing the Maestro Acceptance Brand for this transaction<br><br>This field is supported for all flavors of Authorization request only. Will not be received in response.<br><br>#### Used by<br><br>**Authorization Request**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PaymentInformation paymentInformation = new PaymentInformation
{
    Card = new Card
    {
        Number = "number6",
        ExpirationMonth = "expirationMonth4",
        ExpirationYear = "expirationYear0",
        Type = "type4",
        UseAs = "useAs8",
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
    TokenizedPaymentMethod = new TokenizedPaymentMethod
    {
        Id = "id0",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    DirectDebit = new DirectDebit
    {
        Mandate = new Mandate
        {
            ClearingDate = "clearingDate6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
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
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

