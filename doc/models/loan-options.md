
# Loan Options

*This model accepts additional fields of type object.*

## Structure

`LoanOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Optional | Type of loan based on an agreement between you and the issuer.<br>Examples: AGROCUSTEIO, AGRO-INVEST, BNDES-Type1, CBN, FINAME.<br>This field is supported only for these kinds of payments:<br><br>- BNDES transactions on CyberSource through VisaNet.<br>- Installment payments with Mastercard on CyberSource through VisaNet in Brazil.<br><br>For BNDES transactions, the value for this field corresponds to the following data in the TC 33 capture file:<br><br>- Record: CP07 TCR2, Position: 27-46, Field: Loan Type<br><br>For installment payments with Mastercard in Brazil, the value for this field corresponds to the following data in the TC 33 capture file:<br><br>- Record: CP07 TCR4, Position: 5-24,Field: Financing Type<br><br>**Constraints**: *Maximum Length*: `20` |
| `AssetType` | `string` | Optional | Indicates whether a loan is for a recoverable item or a non-recoverable item.<br>Possible values:<br><br>- `N`: non-recoverable item<br>- `R`: recoverable item<br>  This field is supported only for BNDES transactions on CyberSource through VisaNet.<br>  The value for this field corresponds to the following data in the TC 33 capture file5:<br>  Record: CP07 TCR2, Position: 26, Field: Asset Indicator<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

LoanOptions loanOptions = new LoanOptions
{
    Type = "type2",
    AssetType = "assetType4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

