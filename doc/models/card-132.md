
# Card 132

*This model accepts additional fields of type object.*

## Structure

`Card132`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Suffix` | `string` | Optional | Last four digits of the cardholder’s account number. This field is included in the reply message when the client software<br>that is installed on the POS terminal uses the token management service (TMS) to retrieve tokenized payment details.<br><br>You must contact customer support to have your account enabled to receive these fields in the credit reply message.<br><br>#### Google Pay transactions<br><br>For PAN-based Google Pay transactions, this field is returned in the API response.<br><br>#### PIN debit<br><br>This field is returned only for tokenized transactions. You can use this value on the receipt that you give to the cardholder.<br><br>Returned by PIN debit credit and PIN debit purchase.<br><br>This field is supported only by the following processors:<br><br>- American Express Direct<br>- Credit Mutuel-CIC<br>- FDC Nashville Global<br>- OmniPay Direct<br>- SIX |
| `Prefix` | `string` | Optional | Bank Identification Number (BIN). This is the initial four to six numbers on a credit card account number.<br><br>#### Google Pay transactions<br><br>For PAN-based Google Pay transactions, this field is returned in the API response.<br><br>**Constraints**: *Maximum Length*: `6` |
| `Type` | `string` | Optional | Three-digit value that indicates the card type.<br><br>**IMPORTANT** It is strongly recommended that you include the card type field in request messages even if it is<br>optional for your processor and card type. Omitting the card type can cause the transaction to be processed with the wrong card type.<br><br>Possible values:<br><br>- `001`: Visa. Use card type value `001` for Visa Electron.<br>- `002`: Mastercard, Eurocard[^1], which is a European regional brand of Mastercard.<br>- `003`: American Express<br>- `004`: Discover<br>- `005`: Diners Club<br>- `006`: Carte Blanche[^1]<br>- `007`: JCB[^1]<br>- `008`: Optima<br>- `009`: GE Private Label<br>- `010`: Beneficial Private Label<br>- `011`: Twinpay Credit Card<br>- `012`: Twinpay Debit Card<br>- `013`: WalMart<br>- `014`: Enroute[^1]<br>- `015`: Lowe's Consumer<br>- `016`: Home Depot Consumer<br>- `017`: MBNA<br>- `018`: Dick's Sportswear<br>- `019`: Casual Corner<br>- `020`: Sears<br>- `021`: JAL[^1]<br>- `023`: Disney Card<br>- `024`: Maestro (UK Domestic)[^1]<br>- `025`: Sam's Club Consumer<br>- `026`: Sam's Club Business<br>- `027`: Nico's<br>- `028`: Paymentech Bill Me Later<br>- `029`: Bebe<br>- `030`: Restoration Hardware<br>- `031`: Delta Online<br>- `032`: Solo<br>- `033`: Visa Electron[^1]. Do not use this value. Use `001` for all Visa card types.<br>- `034`: Dankort[^1]<br>- `035`: Laser<br>- `036`: Cartes Bancaires[^1,4]<br>- `037`: Carta Si[^1]<br>- `038`: Pinless Debit<br>- `039`: Encoded account number[^1]<br>- `040`: UATP[^1]<br>- `041`: HOUSEHOLD<br>- `042`: Maestro (International)[^1]<br>- `043`: GE MONEY<br>- `044`: Korean Cards<br>- `045`: Style Cards<br>- `046`: JCrew<br>- `047`: Payeasecn eWallet<br>- `048`: Payeasecn Bank Transfer<br>- `049`: Meijer<br>- `050`: Hipercard[^2,3]<br>- `051`: Aura<br>- `052`: Redecard<br>- `053`: Orico card<br>- `054`: Elo[^3]<br>- `055`: Capitol One Private Label<br>- `056`: Carnet<br>- `057`: Costco Private Label<br>- `058`: Carnet<br>- `059`: ValueLink<br>- `060`: MADA<br>- `061`: RuPay<br>- `062`: China UnionPay<br>- `063`: Falabella Private Label<br>- `064`: Prompt Card<br>- `065`: Korean Domestic<br>- `066`: Banricompras<br>- `067`: MEEZA<br>- `068`: PayPak<br>- `070`: EFTPOS<br>- `071`: Codensa<br>- `072`: Olimpica<br>- `073`: Colsubsidio<br>- `074`: Tuya<br>- `075`: Sodexo<br>- `076`: Naranja<br>- `077`: Cabal<br>- `078`: DINELCO<br>- `079`: PANAL<br>- `080`: EPM<br>- `081`: Jaywan<br><br>[^1]: For this card type, you must include the `paymentInformation.card.type` or `paymentInformation.tokenizedCard.type` field in your request for an authorization or a stand-alone credit.<br>[^2]: For this card type on Cielo 3.0, you must include the `paymentInformation.card.type` or `paymentInformation.tokenizedCard.type` field in a request for an authorization or a stand-alone credit. This card type is not supported on Cielo 1.5.<br>[^3]: For this card type on Getnet and Rede, you must include the `paymentInformation.card.type` or `paymentInformation.tokenizedCard.type` field in a request for an authorization or a stand-alone credit.<br>[^4]: For this card type, you must include the `paymentInformation.card.type` in your request for any payer authentication services.<br><br>#### Used by<br><br>**Authorization**<br>Required for Carte Blanche and JCB.<br>Optional for all other card types.<br><br>#### Card Present reply<br><br>This field is included in the reply message when the client software that is installed on the POS terminal uses<br>the token management service (TMS) to retrieve tokenized payment details. You must contact customer support to<br>have your account enabled to receive these fields in the credit reply message.<br><br>Returned by the Credit service.<br><br>This reply field is only supported by the following processors:<br><br>- American Express Direct<br>- Credit Mutuel-CIC<br>- FDC Nashville Global<br>- OmniPay Direct<br>- SIX<br><br>#### Google Pay transactions<br><br>For PAN-based Google Pay transactions, this field is returned in the API response.<br><br>#### GPX<br><br>This field only supports transactions from the following card types:<br><br>- Visa<br>- Mastercard<br>- AMEX<br>- Discover<br>- Diners<br>- JCB<br>- Union Pay International |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Card132 card132 = new Card132
{
    Suffix = "suffix6",
    Prefix = "prefix2",
    Type = "type6",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

