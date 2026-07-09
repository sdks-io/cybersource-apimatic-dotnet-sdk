
# Merchant Information 21

*This model accepts additional fields of type object.*

## Structure

`MerchantInformation21`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CategoryCode` | `int?` | Optional | The value for this field is a four-digit number that the payment card industry uses to classify<br>merchants into market segments. A payment card company assigned one or more of these values to your business when you started<br>accepting the payment card company’s cards. When you do not include this field in your request, CyberSource uses the value in your<br>CyberSource account.<br><br>#### CyberSource through VisaNet<br><br>The value for this field corresponds to the following data in the TC 33 capture file5:<br><br>- Record: CP01 TCR4<br>- Position: 150-153<br>- Field: Merchant Category Code<br><br>**Constraints**: `<= 9999` |
| `SubmitLocalDateTime` | `string` | Optional | Time that the transaction was submitted in local time. The time is in hhmmss format. |
| `VatRegistrationNumber` | `string` | Optional | Your government-assigned tax identification number.<br><br>#### Tax Calculation<br><br>Required field for value added tax only. Not applicable to U.S. and Canadian taxes.<br><br>#### CyberSource through VisaNet<br><br>For CtV processors, the maximum length is 20.<br><br>**Constraints**: *Maximum Length*: `21` |
| `MerchantDescriptor` | [`MerchantDescriptor36`](../../doc/models/merchant-descriptor-36.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantInformation21 merchantInformation21 = new MerchantInformation21
{
    CategoryCode = 8999,
    SubmitLocalDateTime = "submitLocalDateTime4",
    VatRegistrationNumber = "vatRegistrationNumber2",
    MerchantDescriptor = new MerchantDescriptor36
    {
        Name = "name2",
        Locality = "locality2",
        Country = "country6",
        AdministrativeArea = "administrativeArea8",
        PostalCode = "postalCode4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

