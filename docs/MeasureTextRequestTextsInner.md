# MeasureTextRequestTextsInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**text** | **String** | The text, as it will be printed. | 
**width** | **f64** | The width of the text box, without padding or border, in `unit`. | 
**font_size** | **i32** | The font size in pixels, as a text component's `fontSize`. | 
**font_family** | Option<**String**> | A font `id` from `GET /fonts`. | [optional][default to opensans]
**font_type** | Option<**Vec<String>**> | The font styles that change the text's width. | [optional]
**line_height** | Option<**f64**> | The line height relative to the font size, as a text component's `lineHeight`. | [optional][default to 1.15]
**letter_spacing** | Option<**f64**> | The space added between characters, in pixels, as a text component's `letterSpacing`; a negative value tightens them. The width, lines and height include it. | [optional][default to 0]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


