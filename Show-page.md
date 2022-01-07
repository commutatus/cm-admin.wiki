To configure which fields are shown in the "Show" view of a model, use the show method in the config block:

### Syntax
```
cm_admin do
  actions only: []
  cm_show page_title: :code, page_description: :description do
    tab :course_layout, '' do
      cm_show_section 'Coupon details' do
        field :id, label: 'ID'
        field :code
        field :description
      end
    end
  end
end
```

### Show page - Ex presentation

![](https://cm-admin.s3.ap-south-1.amazonaws.com/wiki/cm-admin-show-demo.png)

### DSL Explanation

**attachment**
> This field_type converts the attachment into a link on the page. On clicking the link, it will download the image/file attached.
> Right now we support only active_storage.
> It also accepts additional parameter, preview. By default preview is false. If set to true, it will show the preview image. It does not work for any other format other than image.

### Complete example

```
```