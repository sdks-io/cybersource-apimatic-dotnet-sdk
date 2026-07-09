
# Account 17

*This model accepts additional fields of type object.*

## Structure

`Account17`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FundsSource` | `string` | Optional | Source of funds. Possible values:<br><br>- `01`: Credit card,<br>- `02`: Debit card,<br>- `03`: Prepaid card,<br>- `04`: Cash,<br>- `05`: Debit or deposit account that is not linked to a Visa card. Includes checking accounts, savings,<br>- `06`: Credit account that is not linked to a Visa card. Includes credit cards and proprietary lines,<br>- `07`: Mobile wallet account,<br>- `08`: Other source of funds.<br><br>**Constraints**: *Maximum Length*: `2` |
| `Number` | `string` | Optional | - Cross-border: Account number of the recipient account being funded by the AFT, is mandatory in cross-border Money Transfer AFTs.<br>- Domestic: Optional in domestic AFTs.<br>- Europe Domestic and intra-EEA cross-border: Account number of the recipient account being funded is mandatory in domestic and intra-EEA Money Transfer AFTs.<br>  In an AFT, this field contains the account number of the Recipient Account being funded by the AFT.<br>  Note: Inclusion of this tag is conditional; Sender Information reference number or Sender account number are required. If this tag is not included, Sender Reference number must be present and contain a reference number for the recipient account.<br><br>**Constraints**: *Maximum Length*: `34` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Account17 account17 = new Account17
{
    FundsSource = "fundsSource2",
    Number = "number6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

