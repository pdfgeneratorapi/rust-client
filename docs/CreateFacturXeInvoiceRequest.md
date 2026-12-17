# CreateFacturXeInvoiceRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**template** | [**models::CreateFacturXeInvoiceRequestTemplate**](createFacturXEInvoice_request_template.md) |  | 
**profile** | Option<**String**> | Factur-X conformance level. | [optional][default to Basic]
**output** | Option<[**models::OutputParam**](outputParam.md)> |  | [optional]
**name** | Option<**String**> | Generated document name (optional) | [optional][default to ]
**metadata** | Option<[**models::MetadataParam**](metadataParam.md)> |  | [optional]
**eseal** | Option<**bool**> | Seals the generated PDF with a digital signature (PAdES B-T) that carries a trusted RFC 3161 timestamp and your organization's name, so anyone can verify that the document has not changed since it was generated. The seal is applied last, after Make Accessible. Available for PDF documents only, and skipped in preview mode (`testing`). When enabled, a separate Sign document action is executed, which consumes additional credits. Requires the Simple Electronic Signature feature in your pricing plan, turned on in Document settings. | [optional][default to false]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


