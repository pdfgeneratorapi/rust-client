# CreateFacturXeInvoiceRequestTemplate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**models::CreateFacturXeInvoiceRequestTemplateId**](createFacturXEInvoice_request_template_id.md) |  | 
**version_id** | Option<**i32**> | Template version ID | [optional]
**data** | [**serde_json::Value**](.md) | JSON payload that represents the Peppol BIS Billing 3.0 UBL Invoice (https://docs.peppol.eu/poacc/billing/3.0/) Use the Get schema endpoint to see the detailed payload structure. The object has a single key, `ubl:Invoice`; any other key is rejected with 422. The PDF is rendered from the same data, so the template can only use fields inside `ubl:Invoice`. | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


