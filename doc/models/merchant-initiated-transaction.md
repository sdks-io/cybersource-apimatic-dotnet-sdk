
# Merchant Initiated Transaction

*This model accepts additional fields of type object.*

## Structure

`MerchantInitiatedTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Reason` | `string` | Optional | Reason for the transaction. Possible values:<br><br>- `1`: Resubmission<br>- `2`: Delayed charge<br>- `3`: Reauthorization for split shipment<br>- `4`: No show<br>- `5`: Account top up or Incremental authorization<br>- `6`: Partial shipment<br>- `7`: Fixed amount recurring (subscription)<br>- `8`: Variable amount recurring (standing order)<br>- `9`: Installment<br>- `10`: Unscheduled Card-on-File<br><br>This field should be used to identify the kind of merchant-initiated transaction.<br>Values 7 and 8 should be used on customer-initiated transactions that are establishing the relationship for Mastercard subscriptions or standing orders.<br><br>#### CyberSource through VisaNet<br><br>The value for this field corresponds to the following data in the TC 33 capture file5:<br><br>- Record: CP01 TCR0<br>- Position: 160-163<br>- Field: Message Reason Code<br><br>**Constraints**: *Maximum Length*: `1` |
| `PreviousTransactionId` | `string` | Optional | Network transaction identifier that was returned in the payment response field _processorInformation.transactionID_<br>in the reply message for the original customer-initiated payment in the series.<br><br>If the current payment request includes a token instead of an account number, the following time limits apply for the value of this field:<br><br>- For a **resubmission**, the transaction ID must be less than 14 days old.<br>- For a **delayed charge** or **reauthorization**, the transaction ID must be less than 30 days old.<br><br>**NOTE**: The value for this field does not correspond to any data in the TC 33 capture file5.<br><br>**Constraints**: *Maximum Length*: `15` |
| `OriginalAuthorizedAmount` | `string` | Optional | Amount of the original authorization in the series. This field is only needed for merchant-initiated transactions with Discover or Diners cards.<br><br>**Constraints**: *Maximum Length*: `61` |
| `AgreementId` | `string` | Optional | An API to carry the agreement ID generated for recurring and unscheduled Card on file transaction. the merchant generates this per card holder or per payment agreement and shares the generated unique ID in the subsequent transactions. This can contain foreign/arabic character set also. Cybersource forwards this value to the Saudi Payment processor.<br><br>**Constraints**: *Maximum Length*: `140` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantInitiatedTransaction merchantInitiatedTransaction = new MerchantInitiatedTransaction
{
    Reason = "reason4",
    PreviousTransactionId = "previousTransactionId8",
    OriginalAuthorizedAmount = "originalAuthorizedAmount2",
    AgreementId = "agreementId2",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

