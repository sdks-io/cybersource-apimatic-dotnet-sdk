
# Merchant Information 3

*This model accepts additional fields of type object.*

## Structure

`MerchantInformation3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantDescriptor` | [`MerchantDescriptor`](../../doc/models/merchant-descriptor.md) | Optional | - |
| `CardAcceptorReferenceNumber` | `string` | Optional | Reference number that facilitates card acceptor/corporation communication and record keeping.<br><br>**Constraints**: *Maximum Length*: `25` |
| `CategoryCode` | `int?` | Optional | The value for this field is a four-digit number that the payment card industry uses to classify<br>merchants into market segments. A payment card company assigned one or more of these values to your business when you started<br>accepting the payment card company’s cards. When you do not include this field in your request, CyberSource uses the value in your<br>CyberSource account.<br><br>#### CyberSource through VisaNet<br><br>The value for this field corresponds to the following data in the TC 33 capture file5:<br><br>- Record: CP01 TCR4<br>- Position: 150-153<br>- Field: Merchant Category Code<br><br>**Constraints**: `<= 9999` |
| `VatRegistrationNumber` | `string` | Optional | Your government-assigned tax identification number.<br><br>#### Tax Calculation<br><br>Required field for value added tax only. Not applicable to U.S. and Canadian taxes.<br><br>#### CyberSource through VisaNet<br><br>For CtV processors, the maximum length is 20.<br><br>**Constraints**: *Maximum Length*: `21` |
| `ServiceFeeDescriptor` | [`ServiceFeeDescriptor`](../../doc/models/service-fee-descriptor.md) | Optional | - |
| `TaxId` | `string` | Optional | Your Cadastro Nacional da Pessoa Jurídica (CNPJ) number.<br><br>This field is supported only for BNDES transactions on CyberSource through VisaNet.<br><br>The value for this field corresponds to the following data in the TC 33 capture file5:<br><br>- Record: CP07 TCR6<br>- Position: 40-59<br>- Field: BNDES Reference Field 1<br><br>**Constraints**: *Maximum Length*: `15` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantInformation3 merchantInformation3 = new MerchantInformation3
{
    MerchantDescriptor = new MerchantDescriptor
    {
        Name = "name2",
        AlternateName = "alternateName0",
        Contact = "contact0",
        Address1 = "address10",
        Locality = "locality2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    CardAcceptorReferenceNumber = "cardAcceptorReferenceNumber8",
    CategoryCode = 8999,
    VatRegistrationNumber = "vatRegistrationNumber8",
    ServiceFeeDescriptor = new ServiceFeeDescriptor
    {
        Name = "name6",
        Contact = "contact6",
        State = "state2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

