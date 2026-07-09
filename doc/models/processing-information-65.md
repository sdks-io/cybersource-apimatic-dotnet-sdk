
# Processing Information 65

*This model accepts additional fields of type object.*

## Structure

`ProcessingInformation65`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CommerceIndicator` | `string` | Optional | > This field is ignored when you provide the `subscriptionInformation.originalTransactionId` or update the subscription.<br><br>Commerce Indicator is a way to identify the type of transaction. Some payment card companies use this information when determining discount rates.<br><br>Valid values:<br><br>- `MOTO`<br>- `RECURRING`<br>- `INTERNET`<br><br>Please add the ecommerce indicator based on the rules defined by your gateway/processor. Some gateways may not accept the Commerce Indicator `RECURRING` with a Zero Dollar Authorization, that is done for subscriptions starting at a future date.<br><br>**Constraints**: *Maximum Length*: `20` |
| `AuthorizationOptions` | [`RbsAuthorizationOptions`](../../doc/models/rbs-authorization-options.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

ProcessingInformation65 processingInformation65 = new ProcessingInformation65
{
    CommerceIndicator = "commerceIndicator6",
    AuthorizationOptions = new RbsAuthorizationOptions
    {
        Initiator = new Initiator31
        {
            Type = "type4",
            ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
        },
        ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
    },
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

