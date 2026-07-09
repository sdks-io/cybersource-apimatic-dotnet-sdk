
# Processor Information 7

*This model accepts additional fields of type object.*

## Structure

`ProcessorInformation7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Network` | [`Network`](../../doc/models/network.md) | Optional | - |
| `ResponseSourceCode` | `string` | Optional | Field contains the response source code that identifies the source.<br><br>**Constraints**: *Maximum Length*: `1` |
| `SupplementaryTransactionData` | `string` | Optional | Supplementary transaction data for Klarna Advantage Plus.<br>Fields to capture Interoperability Data from Merchant and transfer to Klarna for Authorization/Sale/Re-Auth/Capture APIs.<br><br>**Constraints**: *Maximum Length*: `10240` |
| `CedpVerifiedIndicator` | `string` | Optional | Merchant Commercial Enhanced Data Program (CEDP) verified indicator for capture/bill requests.<br><br>This field is used when the client is doing authorization with a different gateway and capture/settlement with CyberSource.<br><br>This field flows in ISO field 34, DSID 02 tag DA, in AN, EBCDIC format.<br><br>Possible values:<br><br>- `Y`: Merchant CEDP verified<br><br>#### Used by<br><br>**Capture Request**<br>Request field for force capture/bill support when auth is done with a different gateway.<br><br>**Constraints**: *Maximum Length*: `1` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessorInformation7 processorInformation7 = new ProcessorInformation7
{
    Network = new Network
    {
        EconomicallyRelatedTxnId = "economicallyRelatedTxnId2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ResponseSourceCode = "responseSourceCode0",
    SupplementaryTransactionData = "supplementaryTransactionData0",
    CedpVerifiedIndicator = "cedpVerifiedIndicator4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

