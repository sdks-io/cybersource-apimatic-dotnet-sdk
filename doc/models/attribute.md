
# Attribute

*This model accepts additional fields of type object.*

## Structure

`Attribute`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | - |
| `Name` | `string` | Optional | - |
| `Description` | `string` | Optional | - |
| `FilterType` | `string` | Optional | Attribute Filter Type. |
| `Default` | `bool?` | Optional | - |
| `Required` | `bool?` | Optional | - |
| `SupportedType` | `string` | Optional | Valid values for the filter. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example

```csharp
using CyberSourceMergedSpec.Standard.Models;
using CyberSourceMergedSpec.Standard.Utilities;

Attribute attribute = new Attribute
{
    Id = "id2",
    Name = "name2",
    Description = "description8",
    FilterType = "MULTI",
    MDefault = false,
    SupportedType = "[\n  \"ics_score\",\n  \"ics_ap_auth\",\n  \"ics_ap_auth_reversal\",\n  \"ics_ap_billing_agreement\",\n  \"ics_ap_cancel\",\n  \"ics_ap_capture\",\n  \"ics_ap_initiate\",\n  \"ics_ap_options\",\n  \"ics_ap_order\",\n  \"ics_ap_refund\",\n  \"ics_ap_sale\",\n  \"ics_ap_sessions\",\n  \"ics_ap_check_status\",\n  \"ics_auto_auth_reversal\",\n  \"ics_bank_transfer\",\n  \"ics_bank_transfer_real_time\",\n  \"ics_bank_transfer_refund\",\n  \"ics_bin_lookup\",\n  \"ics_boleto_payment\",\n  \"ics_cm_action\",\n  \"ics_china_payment\",\n  \"ics_china_refund\",\n  \"ics_auth\",\n  \"ics_auto_full_auth_reversal\",\n  \"ics_auth_refresh\",\n  \"ics_auth_reversal\",\n  \"ics_credit\",\n  \"ics_bill\",\n  \"ics_risk_update\",\n  \"ics_dcc\",\n  \"ics_dcc_update\",\n  \"ics_decision\",\n  \"ics_dm_event\",\n  \"ics_direct_debit\",\n  \"ics_direct_debit_mandate\",\n  \"ics_direct_debit_refund\",\n  \"ics_direct_debit_validate\",\n  \"ics_ecp_authenticate\",\n  \"ics_ecp_credit\",\n  \"ics_ecp_debit\",\n  \"ics_get_masterpass_data\",\n  \"ics_get_visa_checkout_data\",\n  \"ics_create_isv\",\n  \"ics_get_isv_history\",\n  \"ics_add_value_to_isv\",\n  \"ics_get_isv_info\",\n  \"ics_modify_isv\",\n  \"ics_get_isv_profiles\",\n  \"ics_redeem_isv\",\n  \"ics_ifs_setup\",\n  \"ics_ifs_update\",\n  \"ics_ipgeo\",\n  \"ics_oct\",\n  \"ics_pa_enroll\",\n  \"ics_pa_validate\",\n  \"paypal_mip_agreement_ipn\",\n  \"ics_paypal_button_create\",\n  \"ics_paypal_credit\",\n  \"ics_paypal_authorization\",\n  \"ics_paypal_create_agreement\",\n  \"ics_paypal_update_agreement\",\n  \"ics_paypal_ec_order_setup\",\n  \"ics_paypal_auth_reversal\",\n  \"ics_paypal_ec_do_payment\",\n  \"ics_paypal_do_ref_transaction\",\n  \"ics_paypal_refund\",\n  \"ics_paypal_do_capture\",\n  \"paypal_ipn\",\n  \"ics_paypal_preapproved_payment\",\n  \"ics_pinless_debit\",\n  \"ics_pinless_debit_validate\",\n  \"ics_pinless_debit_reversal\",\n  \"ics_export\",\n  \"ics_service_fee_auth\",\n  \"ics_service_fee_auth_reversal\",\n  \"ics_service_fee_bill\",\n  \"ics_service_fee_credit\",\n  \"ics_service_fee_ecp_credit\",\n  \"ics_service_fee_ecp_debit\",\n  \"ics_pay_subscription_create\",\n  \"ics_pay_subscription_create_dup\",\n  \"ics_pay_subscription_delete\",\n  \"ics_pay_subscription_update\",\n  \"ics_dav\",\n  \"ics_download\",\n  \"ics_tax\",\n  \"ics_timeout_auth_reversal\",\n  \"ics_timeout_oct_reversal\",\n  \"ics_void\",\n  \"ics_pin_debit_purchase\",\n  \"ics_pin_debit_credit\",\n  \"ics_pin_debit_reversal\",\n  \"ics_timeout_pin_debit_reversal\",\n  \"ics_gift_card_activation\",\n  \"ics_gift_card_balance_inquiry\",\n  \"ics_gift_card_redemption\",\n  \"ics_gift_card_refund\",\n  \"ics_gift_card_reload\",\n  \"ics_gift_card_void\",\n  \"ics_gift_card_reversal\"\n]",
    ["exampleAdditionalProperty"] = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}"),
};
```

