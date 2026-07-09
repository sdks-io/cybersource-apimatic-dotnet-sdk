
# User Authentication Method

The method used to authenticate the user.

*This model accepts additional fields of type object.*

## Enumeration

`UserAuthenticationMethod`

## Fields

| Name |
|  --- |
| `UsernamePassword` |
| `PasscodePassword` |
| `Passcode` |
| `Password` |
| `Pattern` |
| `BiometricFingerprint` |
| `BiometricFacial` |
| `BiometricIris` |
| `BiometricVoice` |
| `BiometricBehavioral` |
| `DeviceUnlockedMethodUnknown` |
| `OtpSms` |
| `OtpEmail` |
| `OtpSmsKnowledge` |
| `KnowledgeBasedAuthentication` |
| `UserUnverified` |
| `Biometric` |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;

UserAuthenticationMethod userAuthenticationMethod = UserAuthenticationMethod.BiometricBehavioral;
```

