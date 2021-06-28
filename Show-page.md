To configure which fields are shown in the "Show" view of a model, use the show method in the config block:

### Configuration Block
```
cm_admin do
    actions only: []
    cm_show do
      page_title "User show"
      page_description "To show details about the user"
      field :first_name, label: 'First Name', field_type: :string
      field :git_link, label: 'Last name', field_type: :link
      field :gender, field_type: :string
      field :age, field_type: :integer
      field :dob, field_type: :datetime
      field :dob_with_time, field_type: :datetime
      field :short_bio, field_type: :string
      field :weight, field_type: :decimal
      field :profile_image, field_type: :attachment
      field :pictures, field_type: :attachment
    end
end
```

Eg screenshot

![](https://cm-admin.s3.ap-south-1.amazonaws.com/profile_page.png?response-content-disposition=inline&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEJ3%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCmFwLXNvdXRoLTEiSDBGAiEAsGL2pHBROhZHX976kqc5EXCxzjdRLeDDPDrW8g36MBkCIQD%2F%2BK%2B4QTXauxPHpsFTY6w9APYdEpKbU4Eyd9h8RqSiqyqNAwh2EAAaDDQxMDIzMDQwMzI4MiIMWKviv2SZbjOPVg3mKuoCfENr8RaBSxXyO%2FNCkN5cXgv7iXfXqP1r9X5cixgh4Wqe%2F5E0mDtbkgzdGXppHT1frnMZBOOdAMJEEZ1GOUH787RC9%2BF2zRv2ZMWJOhyXb1WyRVuFGvlvdinBN3hRNpZZKW0MWmyeWqrCFWDsJqIm%2BNQpEhe9BWHwz3GZ7sL8idJeyyBuVph4kapi8jQgfJOhK850ekFWIexywNBolW0rjkG9%2BtkZn%2Bh%2BD1qd2KLKcV8T1TLNa3uQLjuJB7t2LxK3fV4nrdL71fTXIB7N4v5QXJcghnT4SyOSmpN3oYJGugwAmQylVPnIH%2BCZe7xIj%2Fey5vcLNASLG6m1%2Fit03oqOD5yd%2FsBIVxMuW3hENySFuzuW0BkJ475tmCHyd8ii5pcBBcBQvl6HHZJ%2FRiG3NGp0AzD68gz0SiS8F7OFBhp8FPEmML3T4JTHWWFiDH1%2BNoLcaTgs1EEy85UAJO7uRmoarM%2B33UE90AmdGN8wn5bnhgY6sgKU9daIiP3zyphZFMzMo9k2UqwVsCELQFae8nkY7Xou9R5xO4nhRJ%2FvTvKEzrP2k1c4BvO6YTKAZacK1%2BynnpJ2E6MaHoe%2FtvBasSb3s%2FsTQ84Z3E2jdmFH0N9WwL5WBZQcGcVLlCUL0T4VJ4r96vMcjvz2WyC8etWBJU%2FIN%2FPbzi7Ts4%2FzQkIrPAbX98shukvro2uV6pRKmpKoZD%2F1%2FadNC3rAL%2FC9I2NsANRWqrs4E0rRgi2bH4CS%2BfZKpmQ7kfBMhv3a4v8OdQZJ34rbDwDjwYZ%2F5maEhxiaRDbZZNXPBI8SGmiPi1JvIcbry%2BWwnJDEKqqbAAhMwbLPjX4%2FnxWCFWuGyyvz%2FHaNJYNyF8FJCRU0WsnschpuUtswiv7dhnh0GIBQ9EMz95N2KPtd5UWNY2I%3D&X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Date=20210628T131631Z&X-Amz-SignedHeaders=host&X-Amz-Expires=300&X-Amz-Credential=ASIAV7A5DGDJNVJLUF57%2F20210628%2Fap-south-1%2Fs3%2Faws4_request&X-Amz-Signature=237a06616c00940b5dd3eca3bddde6b3c4f7c42edd2d7e939d82d0cf6f2856b2)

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