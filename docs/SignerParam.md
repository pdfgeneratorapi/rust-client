# SignerParam

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id_code** | Option<**String**> | Signer's personal identification code | [optional]
**first_name** | Option<**String**> | Signer's first name | [optional]
**last_name** | Option<**String**> | Signer's last name | [optional]
**email** | Option<**String**> | Signer's email address | [optional]
**signature_id** | Option<**String**> | Name of the signature field, without periods. If the document has an empty signature field with this name, the signature fills it, and a `signature` image goes in that field's box. The image's `location` is still required, because its `page` must exist in the document and it places the image when the document has no field with this name. A field that is already signed is rejected. Left out, a unique name is generated. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


