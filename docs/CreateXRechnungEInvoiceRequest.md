# CreateXRechnungEInvoiceRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**serde_json::Value**](.md) | JSON payload that represents the Peppol BIS Billing 3.0 UBL Invoice (https://docs.peppol.eu/poacc/billing/3.0/) Use the Get schema endpoint to see the detailed payload structure. The object has a single key, `ubl:Invoice`; any other key is rejected with 422. | 
**r#type** | Option<**String**> | Syntax of the XRechnung invoice. `UBL`, the default, produces XRechnung UBL; `CII` produces XRechnung CII. | [optional][default to Ubl]
**output** | Option<**String**> | Response format. When the \"file\" option is used the API returns the file inline. | [optional][default to Base64]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


