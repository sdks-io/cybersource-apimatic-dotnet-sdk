
# Capabilities

Flags indicating what authentication, binding, and trusted-beneficiary enrollment capabilities the issuer supports.
Supported only for VTS Tokens.

*This model accepts additional fields of type object.*

## Structure

`Capabilities`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DeviceBindingSupported` | `bool?` | Optional, Read-only | Indicates if the issuer supports device binding. |
| `CardholderVerificationSupported` | `bool?` | Optional, Read-only | Indicates if the issuer participates in step-up authentication that requires cardholder verification. |
| `TrustedBeneficiaryEnrollmentSupported` | `bool?` | Optional, Read-only | Indicates if the issuer supports trusted beneficiary enrollment.<br>e.g allowing cardholders to designate trusted merchants or payment recipients that can be exempt from step-up authentication. |
| `DelegatedAuthenticationSupported` | `bool?` | Optional, Read-only | Indicates if the issuer supports delegated authentication.<br>e.g allowing approved thrird parties to perform authentication on behalf of the issuer. |
| `OboDeviceBindingSupported` | `bool?` | Optional, Read-only | Indicates if the issuer supports on-behalf-of device binding.<br>e.g allowing approved third parties to perform device binding on behalf of the issuer. |
| `TokenLcmNotificationsSupported` | `bool?` | Optional, Read-only | Indicates if the issuer supports receiving token lifecycle management notifications.<br>e.g receiving updates on changes to the token's status or attributes. |
| `FpanLcmNotificationsSupported` | `bool?` | Optional, Read-only | Indicates if the issuer supports receiving PAN lifecycle management notifications.<br>e.g receiving updates on changes to the underlying card's status or attributes. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Capabilities capabilities = new Capabilities
{
    DeviceBindingSupported = false,
    CardholderVerificationSupported = false,
    TrustedBeneficiaryEnrollmentSupported = false,
    DelegatedAuthenticationSupported = false,
    OboDeviceBindingSupported = false,
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

