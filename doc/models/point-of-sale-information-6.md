
# Point of Sale Information 6

*This model accepts additional fields of type object.*

## Structure

`PointOfSaleInformation6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Emv` | [`Emv6`](../../doc/models/emv-6.md) | Optional | - |
| `AmexCapnData` | `string` | Optional | Point-of-sale details for the transaction. This value is returned only for **American Express Direct**.<br>CyberSource generates this value, which consists of a series of codes that identify terminal capability,<br>security data, and specific conditions present at the time the transaction occurred. To comply with the CAPN<br>requirements, this value must be included in all subsequent follow-on requests, such as captures and follow-on<br>credits.<br><br>When you perform authorizations, captures, and credits through CyberSource, CyberSource passes this value from<br>the authorization service to the subsequent services for you. However, when you perform authorizations through<br>CyberSource and perform subsequent services through other financial institutions, you must ensure that your<br>requests for captures and credits include this value.<br><br>**Constraints**: *Maximum Length*: `15` |
| `EncryptedKeyId` | `string` | Optional | Identifies the Zone PIN Key (ZPK) used for Online PIN processing by providing the 10‑digit Key Set Identifier (KSI).<br>This value indicates that the PIN block is encrypted under a ZPK and enables the Payment Security Service (PSS) to perform<br>the correct ZPK→ZPK PIN translation during card‑present EMV PIN transactions.<br><br>**Constraints**: *Maximum Length*: `100` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

PointOfSaleInformation6 pointOfSaleInformation6 = new PointOfSaleInformation6
{
    Emv = new Emv6
    {
        Tags = "tags4",
        Fallback = false,
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AmexCapnData = "amexCapnData8",
    EncryptedKeyId = "encryptedKeyId4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

