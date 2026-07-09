
# Point of Sale Information 1

*This model accepts additional fields of type object.*

## Structure

`PointOfSaleInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Emv` | [`Emv1`](../../doc/models/emv-1.md) | Optional | - |
| `AmexCapnData` | `string` | Optional | Point-of-sale details for the transaction. This value is returned only for **American Express Direct**.<br>CyberSource generates this value, which consists of a series of codes that identify terminal capability,<br>security data, and specific conditions present at the time the transaction occurred. To comply with the CAPN<br>requirements, this value must be included in all subsequent follow-on requests, such as captures and follow-on<br>credits.<br><br>When you perform authorizations, captures, and credits through CyberSource, CyberSource passes this value from<br>the authorization service to the subsequent services for you. However, when you perform authorizations through<br>CyberSource and perform subsequent services through other financial institutions, you must ensure that your<br>requests for captures and credits include this value.<br><br>**Constraints**: *Maximum Length*: `15` |
| `TerminalId` | `string` | Optional | Identifier for the terminal at your retail location. You can define this value yourself, but consult the processor for requirements.<br><br>#### CyberSource through VisaNet<br><br>A list of all possible values is stored in your CyberSource account. If terminal ID validation is enabled for<br>your CyberSource account, the value you send for this field is validated against the list each time you include<br>the field in a request. To enable or disable terminal ID validation, contact CyberSource Customer Support.<br><br>When you do not include this field in a request, CyberSource uses the default value that is defined in your CyberSource account.<br><br>#### FDC Nashville Global<br><br>To have your account configured to support this field, contact CyberSource Customer Support. This value must be a value that FDC Nashville Global issued to you.<br><br>#### For Payouts<br><br>This field is applicable for CyberSource through VisaNet.<br><br>#### GPX<br><br>Identifier for the terminal at your retail location. A list of all possible values is stored in your account.<br>If terminal ID validation is enabled for your account, the value you send for this field is validated against<br>the list each time you include the field in a request. To enable or disable terminal ID validation, contact<br>customer support.<br><br>When you do not include this field in a request, the default value that is defined in your account is used.<br><br>Optional for authorizations.<br><br>#### Used by<br><br>**Authorization**<br>Optional for the following processors. When you do not include this field in a request, the default value that is<br>defined in your account is used.<br><br>- American Express Direct<br>- Credit Mutuel-CIC<br>- FDC Nashville Global<br>- SIX<br>- Chase Paymentech Solutions: Optional field. If you include this field in your request, you must also include `pointOfSaleInformation.catLevel`.<br>- FDMS Nashville: The default value that is defined in your account is used.<br>- GPX<br>- OmniPay Direct: Optional field.<br><br>For the following processors, this field is not used.<br><br>- GPN<br>- JCN Gateway<br>- RBS WorldPay Atlanta<br>- TSYS Acquiring Solutions<br>- Worldpay VAP<br><br>#### Card Present reply<br><br>Terminal identifier assigned by the acquirer. This value must be printed on the receipt.<br><br>**Constraints**: *Maximum Length*: `8` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PointOfSaleInformation1 pointOfSaleInformation1 = new PointOfSaleInformation1
{
    Emv = new Emv1
    {
        Tags = "tags4",
        ChipValidationType = "chipValidationType6",
        ChipValidationResult = "chipValidationResult8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AmexCapnData = "amexCapnData8",
    TerminalId = "terminalId8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

