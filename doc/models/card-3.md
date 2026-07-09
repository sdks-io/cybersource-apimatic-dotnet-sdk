
# Card 3

*This model accepts additional fields of type object.*

## Structure

`Card3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SourceAccountType` | `string` | Optional | Flag that specifies the type of account associated with the card.<br>The cardholder provides this information during the payment process.<br><br>This field is required in the following cases:<br><br>- Debit transactions on Cielo and Comercio Latino.<br>- Transactions with Brazilian-issued cards on CyberSource through VisaNet.<br>- Applicable only for CyberSource through VisaNet (CtV).<br><br>**Note** Combo cards in Brazil contain credit and debit functionality in a single card. Visa systems use a credit bank<br>identification number (BIN) for this type of card. Using the BIN to determine whether a card is debit or<br>credit can cause transactions with these cards to be processed incorrectly. CyberSource strongly recommends<br>that you include this field for combo card transactions.<br><br>Possible values include the following.<br><br>- `CH`: Checking account<br>- `CR`: Credit card account<br>- `SA`: Saving account<br>- `LI`: Line of credit or credit portion of combo card<br>- `PP`: Prepaid card account or prepaid portion of combo card<br>- `UA`: Universal account<br><br>If useAs is set to credit/debit and there is a value in SourceAccountType, the value in the SourceAccountType field will take precedence.<br>If useAs is set to CR/DB and there is a value in SourceAccountType, the value in the useAs field will take precedence.<br><br>**Constraints**: *Maximum Length*: `20` |
| `SourceAccountTypeDetails` | `string` | Optional | Type of account that is being used when the value for the override_payment_method field is line of credit (LI) or prepaid card (PP).<br>Possible values for line of credit:<br><br>- `AGRC`: Visa Agro Custeio<br>- `AGRE`: Visa Agro Electron<br>- `AGRI`: Visa Agro Investimento<br>- `AGRO`: Visa Agro<br>  Possible values for prepaid card:<br>- `VVA`: Visa Vale Alimentacao<br>- `VVF`: Visa Vale Flex<br>- `VVR`: Visa Vale Refeicao<br>  This field is supported only for combo card transactions in Brazil on CyberSource through VisaNet.<br><br>**Constraints**: *Maximum Length*: `4` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Card3 card3 = new Card3
{
    SourceAccountType = "sourceAccountType0",
    SourceAccountTypeDetails = "sourceAccountTypeDetails0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

