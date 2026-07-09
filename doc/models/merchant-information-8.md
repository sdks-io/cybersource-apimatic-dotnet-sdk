
# Merchant Information 8

*This model accepts additional fields of type object.*

## Structure

`MerchantInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionLocalDateTime` | `string` | Optional | Local Time of the transaction<br>Set the timestamp for the exchange rate by ISO 8601 UTC format.<br>Format: “YYYYMMdd’T’HHmmss’Z’”  (20151103T123456Z)<br><br>**Constraints**: *Maximum Length*: `16` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

MerchantInformation8 merchantInformation8 = new MerchantInformation8
{
    TransactionLocalDateTime = "transactionLocalDateTime4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

