
# Marking Details

Details for marking the transaction as either positive or negative.

*This model accepts additional fields of type object.*

## Structure

`MarkingDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Notes` | `string` | Optional | Notes or details that explain the reasons for adding the transaction to either the positive or negative list.<br><br>**Constraints**: *Maximum Length*: `120` |
| `Reason` | `string` | Optional | Reason for adding the transaction to the negative list. This field can contain one of the following values:<br><br>- `fraud_chargeback:` You have received a fraud-related chargeback for the transaction.<br>- `non_fraud_chargeback:` You have received a non-fraudulent chargeback for the transaction.<br>- `suspected:` You believe that you will probably receive a chargeback for the transaction.<br>- `creditback:` You issued a refund to the customer to avoid a chargeback for the transaction.<br><br>**Constraints**: *Maximum Length*: `25` |
| `RecordName` | `string` | Optional | Name of the customer’s record entered in the list.<br>For the positive list, it is required if `action_ code`=`add_positive`. If absent from the request, `ics_risk_update` creates the value for this field by concatenating the customer’s first and last names.<br>For the negative and the review lists, `record_name`, `customer_firstname`, and `customer_lastname` are optional.<br><br>**Constraints**: *Maximum Length*: `255` |
| `Action` | `string` | Optional | Indicates whether to add to or remove a customer’s identity from the negative or positive list. This field can<br>contain one of the following values:<br><br>- add: Add information to the list.<br>- convert: moves the data.<br>- delete: deletes the data from the list. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MarkingDetails markingDetails = new MarkingDetails
{
    Notes = "notes4",
    Reason = "reason0",
    RecordName = "recordName8",
    Action = "action8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

