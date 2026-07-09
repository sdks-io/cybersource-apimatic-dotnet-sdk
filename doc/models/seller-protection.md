
# Seller Protection

*This model accepts additional fields of type object.*

## Structure

`SellerProtection`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Eligibilty` | `string` | Optional | The level of seller protection in force for the transaction.<br>Possible values:<br><br>- `ELIGIBLE`<br>- `PARTIALLY_ELIGIBLE`<br>- `INELIGIBLE`<br><br>**Constraints**: *Maximum Length*: `60` |
| `Type` | `string` | Optional | The kind of seller protection in force for the transaction. This field is returned only when the protection eligibility is set to ELIGIBLE or PARTIALLY_ELIGIBLE.<br>Possible values:<br><br>- `ITEM_NOT_RECEIVED_ELIGIBLE: Sellers are protected against claims for items not received.`<br>- `UNAUTHORIZED_PAYMENT_ELIGIBLE: Sellers are protected against claims for unauthorized payments.One or both values can be returned.`<br><br>**Constraints**: *Maximum Length*: `60` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

SellerProtection sellerProtection = new SellerProtection
{
    Eligibilty = "eligibilty2",
    Type = "type0",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

