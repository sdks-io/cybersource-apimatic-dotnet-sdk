
# Acquirer Information

*This model accepts additional fields of type object.*

## Structure

`AcquirerInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AcquirerBin` | `string` | Optional | Acquirer bank ID number that  corresponds to a certificate that Cybersource already has.This ID has this format. 4XXXXX for Visa and 5XXXXX for Mastercard.<br><br>**Constraints**: *Maximum Length*: `11` |
| `Country` | `string` | Optional | Issuers need to be aware of the Acquirer's Country Code when the Acquirer country differs from the Merchant country and the Acquirer is in the EEA (European Economic Area).<br><br>**Constraints**: *Maximum Length*: `2` |
| `Password` | `string` | Optional | Registered password for the Visa directory server.<br><br>**Constraints**: *Maximum Length*: `8` |
| `MerchantId` | `string` | Optional | Username for the visa directory server that is created when your acquirer sets up your account. This ID might be the same as your merchant ID. the username can be 15 or 23 characters.<br><br>**Constraints**: *Maximum Length*: `15` |
| `AcquirerMerchantId` | `string` | Optional | Acquirer assigned merchant id. Check if your processor supports this field.<br><br>**Constraints**: *Maximum Length*: `15` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AcquirerInformation acquirerInformation = new AcquirerInformation
{
    AcquirerBin = "acquirerBin4",
    Country = "country2",
    Password = "password2",
    MerchantId = "merchantId4",
    AcquirerMerchantId = "acquirerMerchantId0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

