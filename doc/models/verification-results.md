
# Verification Results

Verification results returned by the issuer during the provisioning when Security Code or Billing Address data is provided on the request.
Supported only for VTS tokens.

*This model accepts additional fields of type object.*

## Structure

`VerificationResults`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SecurityCode` | `string` | Optional, Read-only | Indicates whether the security code (CVV/CVC) was verified by the issuer during the provisioning request.<br>Supported only for VTS tokens.<br><br>Possible Values:<br><br>- MATCH: Verified, CVV2 data matched.<br>- NO_MATCH: Verified, CVV2 data did not match.<br>- NOT_SUPPORTED: Verification not supported by card issuer.<br>- SKIPPED: Verification was not performed. |
| `Address` | `string` | Optional, Read-only | Indicates whether the billing address was verified by the issuer during the provisioning request.<br>Supported only for VTS tokens.<br><br>Possible Values:<br><br>- MATCH: Verified, address and postal code data matched.<br>- PARTIAL_MATCH: Verified, either address data matched or postal code data matched.<br>- PARTIAL_MATCH_FORMAT_UNSUPPORTED: Verified, either address data matched or postal code data matched, but the other could not be verified due to format issues.<br>- NO_MATCH: Verified, address and postal code data did not match.<br>- NOT_SUPPORTED: Verification not supported by card issuer.<br>- SKIPPED: Verification was not performed. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

VerificationResults verificationResults = new VerificationResults
{
    SecurityCode = "securityCode8",
    Address = "address8",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

