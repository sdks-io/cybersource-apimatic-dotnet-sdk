
# Agreement Information 9

*This model accepts additional fields of type object.*

## Structure

`AgreementInformation9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | Identifier for the mandate.<br><br>**Constraints**: *Maximum Length*: `50` |
| `DateSigned` | `string` | Optional | Date the mandate has been signed.  Format YYYYMMdd<br><br>**Constraints**: *Maximum Length*: `8` |
| `DateCreated` | `string` | Optional | Date the mandate has been created.  Format YYYYMMdd<br><br>**Constraints**: *Maximum Length*: `8` |
| `DateRevoked` | `string` | Optional | Date the mandate has been revoked.  Format YYYYMMdd<br><br>**Constraints**: *Maximum Length*: `8` |
| `Type` | [`Type1?`](../../doc/models/type-1.md) | Optional | Identifies the type of schedule as either recurring, one-off, split or usage.<br><br>**Constraints**: *Maximum Length*: `25` |
| `Frequency` | [`Frequency?`](../../doc/models/frequency.md) | Optional | Regularity with which the event occurs.<br><br>**Constraints**: *Maximum Length*: `25` |
| `EncodedHtml` | `string` | Optional | Base64 encoded html string |
| `EncodedHtmlPopup` | `string` | Optional | Base64 encoded popup html string |
| `Url` | `string` | Optional | URL for redirecting the customer for creating<br>the mandate.<br><br>**Constraints**: *Maximum Length*: `2048` |
| `TransactionId` | `string` | Optional | The Billing Agreement ID returned by processor (PayPal).<br><br>**Constraints**: *Maximum Length*: `50` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

AgreementInformation9 agreementInformation9 = new AgreementInformation9
{
    Id = "id6",
    DateSigned = "dateSigned4",
    DateCreated = "dateCreated2",
    DateRevoked = "dateRevoked4",
    Type = Type1.Split,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

