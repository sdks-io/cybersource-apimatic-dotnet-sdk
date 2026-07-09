
# Marking Details 1

Details for marking the transaction.

*This model accepts additional fields of type object.*

## Structure

`MarkingDetails1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Notes` | `string` | Optional | Notes or details that explain the reasons for marking the transaction as suspect or otherwise.<br><br>**Constraints**: *Maximum Length*: `120` |
| `Reason` | `string` | Optional | Reason for marking the transaction as suspect or otherwise. This field can contain one of the following values:<br><br>- `fraud_chargeback:` You have received a fraud-related chargeback for the transaction.<br>- `non_fraud_chargeback:` You have received a non-fraudulent chargeback for the transaction.<br>- `suspected:` You believe that you will probably receive a chargeback for the transaction.<br>- `creditback:` You issued a refund to the customer to avoid a chargeback for the transaction.<br><br>**Constraints**: *Maximum Length*: `25` |
| `FieldsIncluded` | `List<string>` | Optional | This field can contain one or more of the following values. When you specify more than one value, separate them with commas (,).<br><br>- `account_key_hash`<br>- `customer_account_id`<br>- `customer_email`<br>- `customer_ipaddress`<br>- `customer_phone`<br>- `device_fingerprint`<br>- `ship_address`<br>  If no value is specified, `account_key_hash`, `customer_email`, and `ship_address` are used by default.<br>  Note `account_key_hash` adds the field that contains the card number (`customer_cc_number`). |
| `Action` | `string` | Optional | This field can contain one of the following values:<br><br>- add: Mark as Suspect.<br>- clear: Clear Mark as Suspect.<br>- hide: Remove from history. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;
using System.Collections.Generic;

MarkingDetails1 markingDetails1 = new MarkingDetails1
{
    Notes = "notes2",
    Reason = "reason2",
    FieldsIncluded = new List<string>
    {
        "fieldsIncluded3",
    },
    Action = "action0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

