# \TemplateLibraryApi

All URIs are relative to *https://us1.pdfgeneratorapi.com/api/v4*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_template_library**](TemplateLibraryApi.md#get_template_library) | **GET** /templates/library | Get template library
[**get_template_library_item**](TemplateLibraryApi.md#get_template_library_item) | **GET** /templates/library/{publicId} | Open template from the library
[**get_template_library_items**](TemplateLibraryApi.md#get_template_library_items) | **GET** /templates/library/items | Open several templates from the library



## get_template_library

> models::GetTemplateLibrary200Response get_template_library(tags)
Get template library

Returns a list of publicly available templates from the template library. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**tags** | Option<**String**> | Filter template by tags |  |

### Return type

[**models::GetTemplateLibrary200Response**](getTemplateLibrary_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_template_library_item

> models::InlineObject18 get_template_library_item(public_id, images)
Open template from the library

Returns the template definition for a public template identified by its `public_id`. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**public_id** | **String** | Resource public id | [required] |
**images** | Option<**String**> | `omit` replaces every file embedded in the definition with a short marker naming its type and size, such as `[omitted: image/png, 48 KB]`: an image given as a data URI (a component's `value`, a page's `backgroundImage`, an entry of `resources`) and the `backgroundPdf`. The rest of the definition is unchanged. A definition that still carries a marker cannot be saved: read the template with its images to change it, or change it with the template builder. `include`, the default, returns the definition whole.  |  |[default to include]

### Return type

[**models::InlineObject18**](inline_object_18.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)


## get_template_library_items

> models::GetTemplateLibraryItems200Response get_template_library_items(ids, images)
Open several templates from the library

Returns the template definitions of up to 5 public templates in one call, in the order of `ids`. An unknown `public_id` answers 404. 

### Parameters


Name | Type | Description  | Required | Notes
------------- | ------------- | ------------- | ------------- | -------------
**ids** | [**Vec<String>**](String.md) | The `public_id`s of the library templates to open, comma separated, at most 5 and each once. | [required] |
**images** | Option<**String**> | `omit` replaces every file embedded in the definition with a short marker naming its type and size, such as `[omitted: image/png, 48 KB]`: an image given as a data URI (a component's `value`, a page's `backgroundImage`, an entry of `resources`) and the `backgroundPdf`. The rest of the definition is unchanged. A definition that still carries a marker cannot be saved: read the template with its images to change it, or change it with the template builder. `include`, the default, returns the definition whole.  |  |[default to include]

### Return type

[**models::GetTemplateLibraryItems200Response**](getTemplateLibraryItems_200_response.md)

### Authorization

No authorization required

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

