
# Processor Information

Processor Information

*This model accepts additional fields of type object.*

## Structure

`ProcessorInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PreApprovalToken` | `string` | Optional | Token received in original session service.<br><br>**Constraints**: *Maximum Length*: `60` |
| `AuthorizationOptions` | [`AuthorizationOptions`](../../doc/models/authorization-options.md) | Optional | - |
| `Reversal` | [`Reversal`](../../doc/models/reversal.md) | Optional | - |
| `Network` | [`Network`](../../doc/models/network.md) | Optional | - |
| `AuthApprovalToken` | `string` | Optional | Interoperability Token received by merchant for Authorization API.<br>Field for merchant to send Klarna Advantage Plus authorization approval token for Auth API call.<br><br>**Constraints**: *Maximum Length*: `8192` |
| `SupplementaryTransactionData` | `string` | Optional | Supplementary transaction data for Klarna Advantage Plus.<br>Fields to capture Interoperability Data from Merchant and transfer to Klarna for Authorization/Sale/Re-Auth/Capture APIs.<br><br>**Constraints**: *Maximum Length*: `10240` |
| `ResponseSourceCode` | `string` | Optional | Field contains the response source code that identifies the source.<br><br>**Constraints**: *Maximum Length*: `1` |
| `CedpVerifiedIndicator` | `string` | Optional | Merchant Commercial Enhanced Data Program (CEDP) verified indicator for capture/bill requests.<br><br>This field is used when the client is doing authorization with a different gateway and capture/settlement with CyberSource.<br><br>This field flows in ISO field 34, DSID 02 tag DA, in AN, EBCDIC format.<br><br>Possible values:<br><br>- `Y`: Merchant CEDP verified<br><br>#### Used by<br><br>**Capture Request**<br>Request field for force capture/bill support when auth is done with a different gateway.<br><br>**Constraints**: *Maximum Length*: `1` |
| `FeeProgramIndicator` | `string` | Optional | Interchange reimbursement fee program indicator (FPI), which is used when assessing the fee applied to a cross-border or domestic Asia Pacific financial transaction. Acquirers and issues retain and return the FPI value in chargeback and representments.<br><br>**Constraints**: *Maximum Length*: `3` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessorInformation processorInformation = new ProcessorInformation
{
    PreApprovalToken = "preApprovalToken6",
    AuthorizationOptions = new AuthorizationOptions
    {
        PanReturnIndicator = "panReturnIndicator8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Reversal = new Reversal
    {
        PreApprovalToken = "preApprovalToken0",
        Network = new Network
        {
            EconomicallyRelatedTxnId = "economicallyRelatedTxnId2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    Network = new Network
    {
        EconomicallyRelatedTxnId = "economicallyRelatedTxnId2",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    AuthApprovalToken = "authApprovalToken4",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

