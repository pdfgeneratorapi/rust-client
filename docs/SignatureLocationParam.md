# SignatureLocationParam

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **i32** | Page number, starting from 1 | 
**left** | **f64** | Distance from the left edge of the page to the left edge of the image, in `unit` | 
**bottom** | **f64** | Distance from the bottom edge of the page to the bottom edge of the image, in `unit` | 
**width** | Option<**f64**> | Width of the image box, in `unit`. Left out, it follows `height` and the image's proportions; with both left out, the image is shown at 96 DPI. | [optional]
**height** | Option<**f64**> | Height of the image box, in `unit`. Left out, it follows `width` and the image's proportions. With both set, the image is fitted inside the box without distortion and centered. | [optional]
**unit** | Option<**String**> | Unit of `left`, `bottom`, `width` and `height` | [optional][default to Cm]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


