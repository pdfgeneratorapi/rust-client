# MeasureText200ResponseResponseInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**width** | Option<**f64**> | The width of the text on one line, in `unit`, as it is drawn — its characters and the letter spacing between them. A text with line breaks is as wide as its widest line. With a negative `letterSpacing` it can be up to one spacing more than the narrowest width it fits on one line at, as lines are broken counting a spacing after the last character too. `null` for HTML. | [optional]
**height** | Option<**f64**> | The height of the text at the given width, in `unit`; for plain text, `line_count` times `line_height`. | [optional]
**line_height** | Option<**f64**> | The height of one line, in `unit`. | [optional]
**line_count** | Option<**i32**> | How many lines the text breaks into at the given width. `null` for HTML. | [optional]
**lines** | Option<**Vec<String>**> | The text of each line, where it breaks. `null` for HTML. | [optional]
**fits_on_one_line** | Option<**bool**> | Whether the text fits the width on one line. `null` for HTML. | [optional]
**html** | Option<**bool**> | Whether the text contains HTML. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


