# PrefillParam

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id_code** | Option<**String**> |  | [optional]
**first_name** | Option<**String**> |  | [optional]
**last_name** | Option<**String**> |  | [optional]
**email** | Option<**String**> |  | [optional]
**signature_id** | Option<**String**> |  | [optional]
**editable** | Option<**bool**> |  | [optional][default to true]
**signature_type** | Option<**String**> | How the document is signed: `draw`, the signer draws their signature; `simple-electronic-signature`, the signed document is sealed with a Simple Electronic Signature; `draw-simple-electronic-signature`, both. Null for the organization's signing settings. The two with a Simple Electronic Signature need it on the pricing plan; without it, the request is refused with a 422. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


