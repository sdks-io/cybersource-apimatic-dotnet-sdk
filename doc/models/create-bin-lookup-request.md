
# Create Bin Lookup Request

*This model accepts additional fields of type object.*

## Structure

`CreateBinLookupRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientReferenceInformation` | [`ClientReferenceInformation74`](../../doc/models/client-reference-information-74.md) | Optional | - |
| `PaymentInformation` | [`PaymentInformation42`](../../doc/models/payment-information-42.md) | Optional | - |
| `TokenInformation` | [`TokenInformation10`](../../doc/models/token-information-10.md) | Optional | - |
| `ProcessingInformation` | [`ProcessingInformation68`](../../doc/models/processing-information-68.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

CreateBinLookupRequest createBinLookupRequest = new CreateBinLookupRequest
{
    ClientReferenceInformation = new ClientReferenceInformation74
    {
        Partner = new Partner16
        {
            DeveloperId = "developerId0",
            SolutionId = "solutionId2",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ApplicationName = "applicationName2",
        ApplicationVersion = "applicationVersion6",
        ApplicationUser = "applicationUser8",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    PaymentInformation = new PaymentInformation42
    {
        Card = new Card129
        {
            Number = "number6",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        Customer = new Customer60
        {
            Id = "id0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        PaymentInstrument = new PaymentInstrument
        {
            Id = "id0",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        InstrumentIdentifier = new InstrumentIdentifier
        {
            Id = "id4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    TokenInformation = new TokenInformation10
    {
        Jti = "jti6",
        TransientTokenJwt = "transientTokenJwt4",
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ProcessingInformation = new ProcessingInformation68
    {
        BinSource = "binSource8",
        PayoutOptions = new PayoutOptions
        {
            PayoutInquiry = false,
            NetworkId = "networkId2",
            AcquirerBin = "acquirerBin8",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

