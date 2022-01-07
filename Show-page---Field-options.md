Syntax

# Option Description

| Option name | Format      | Possible values  | Description |
| ----------- | ----------- | ---------------- | ----------- |
| filter_type | symbol      | [:search, :date, :range, :dropdown, :checkbox] | |

### Field Type:

**string**
> By default, the field type will be considered string. It does not require any additional parameter.

**integer**
> It would convert the value to integer. If a string column is specified as integer, it will return as 0.

**decimal**
> This datatype converts value to float. It accepts additional parameter precision
> Eg: field :dob_with_time, field_type: :datetime, precision: 2
> Default precision is 2

**datetime**
> This field_type accepts additional parameter, format. If format is specified, the date will be displayed in such format.
> Eg: field :dob_with_time, field_type: :datetime, format: '%d-%m-%Y'
> Default format is '%d/%m/%Y'

**link**
> This field_type converts the URL into a link tag.
> We can pass a custom URL to the string as well.

**attachment**
> This field_type converts the attachment into a link on the page. On clicking the link, it will download the image/file attached.
> Right now we support only active_storage.
> It also accepts additional parameter, preview. By default preview is false. If set to true, it will show the preview image. It does not work for any other format other than image.