# MakeAccessibleBase64

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**file_base64** | **String** | PDF document in base64 encoded string format | 
**options** | Option<[**Vec<models::AccessibilityOption>**](AccessibilityOption.md)> | The steps to run. Only the listed steps run; an empty list runs the defaults. | [optional][default to ["clear_structure","embed_font","add_tags","set_language","set_title","set_display_doc_title","set_pdf_ua_standard"]]
**name** | Option<**String**> | Name for the PDF file | [optional]
**output** | Option<**String**> | Returned document output format | [optional][default to Base64]
**metadata** | Option<[**models::MetadataParam**](metadataParam.md)> |  | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


