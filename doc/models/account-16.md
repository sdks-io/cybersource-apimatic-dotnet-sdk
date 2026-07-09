
# Account 16

*This model accepts additional fields of type object.*

## Structure

`Account16`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FundsSource` | `string` | Optional | Source of funds. Possible values:<br><br>Paymentech, CTV, FDC Compass:<br><br>- 01: Credit card<br>- 02: Debit card<br>- 03: Prepaid card<br><br>Paymentech, CTV -<br><br>- 04: Cash<br>- 05: Debit or deposit account that is not linked to a Visa card. Includes checking accounts, savings<br>  accounts, and proprietary debit or ATM cards.<br>- 06: Credit account that is not linked to a Visa card. Includes credit cards and proprietary lines<br>  of credit.<br><br>FDCCompass -<br><br>- 04: Deposit Account<br><br>**Funds Disbursement**<br><br>This value is most likely 05 to identify that the originator used a deposit account to fund the<br>disbursement.<br><br>**Credit Card Bill Payment**<br><br>This value must be 02, 03, 04, or 05.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `Number` | `string` | Optional | The account number of the entity funding the transaction. It is the sender’s account number. It can<br>be a debit/credit card account number or bank account number.<br><br>**Funds disbursements and OCT transactions**<br><br>This field is optional.<br><br>**All other transactions**<br><br>This field is required when the sender funds the transaction with a financial instrument, for example<br>debit card.<br>Length:<br><br>* FDCCompass (<= 19)<br>* Paymentech (<= 16)<br><br>**Constraints**: *Maximum Length*: `34` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Account16 account16 = new Account16
{
    FundsSource = "fundsSource0",
    Number = "number8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

