
# Personal Identification

*This model accepts additional fields of type object.*

## Structure

`PersonalIdentification`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | The type of the identification.<br><br>Possible values:<br><br>- `NATIONAL`<br>- `CPF`<br>- `CPNJ`<br>- `CURP`<br>- `SSN`<br>- `DRIVER_LICENSE`<br>- `PASSPORT_NUMBER`<br>- `PERSONAL_ID`<br>- `TAX_ID`<br>- `BR_CPF`     The individual tax ID type, typically is 11 characters long<br>- `BR_CNPJ`    The business tax ID type, typically is 14 characters long.<br><br>This field is supported only on the following processors.<br><br>#### ComercioLatino<br><br>Set this field to the Cadastro de Pessoas Fisicas (CPF).<br><br>#### CyberSource Latin American Processing<br><br>Supported for Redecard in Brazil. Set this field to the Cadastro de Pessoas Fisicas (CPF), which is required for AVS for Redecard in Brazil.<br>**Note** CyberSource Latin American Processing is the name of a specific processing connection that CyberSource supports. In the CyberSource API documentation, CyberSource Latin American Processing does not refer to the general topic of processing in Latin America. The information in this field description is for the specific processing connection called CyberSource Latin American Processing. It is not for any other Latin American processors that CyberSource supports. |
| `Id` | `string` | Optional | The value of the identification type. This field is supported only on the following processors.<br><br>#### ComercioLatino<br><br>Set this field to the Cadastro de Pessoas Fisicas (CPF).<br><br>#### CyberSource Latin American Processing<br><br>Supported for Redecard in Brazil. Set this field to the Cadastro de Pessoas Fisicas (CPF), which is required for AVS for Redecard in Brazil.<br>**Note** CyberSource Latin American Processing is the name of a specific processing connection that CyberSource supports. In the CyberSource API documentation, CyberSource Latin American Processing does not refer to the general topic of processing in Latin America. The information in this field description is for the specific processing connection called CyberSource Latin American Processing. It is not for any other Latin American processors that CyberSource supports.  <br>If `type = PASSPORT`, this is the cardholder's passport number.<br>Recommended for Discover ProtectBuy.<br><br>**Constraints**: *Maximum Length*: `26` |
| `IssuedBy` | `string` | Optional | The government agency that issued the driver's license or passport.<br><br>If **type**` = DRIVER_LICENSE`, this is the State or province where the customer’s driver’s license was issued.<br><br>If **type**` = PASSPORT`, this is the Issuing country for the cardholder’s passport. Recommended for Discover ProtectBuy.<br><br>Use the two-character [State, Province, and Territory Codes for the United States and Canada](https://developer.cybersource.com/library/documentation/sbc/quickref/states_and_provinces.pdf).<br><br>#### TeleCheck<br><br>Contact your TeleCheck representative to find out whether this field is required or optional.<br><br>#### All Other Processors<br><br>Not used. |
| `VerificationResults` | `string` | Optional | Verification results received from Issuer or Card Network for verification transactions. Response Only Field. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PersonalIdentification personalIdentification = new PersonalIdentification
{
    Type = "type2",
    Id = "id8",
    IssuedBy = "issuedBy6",
    VerificationResults = "verificationResults0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

