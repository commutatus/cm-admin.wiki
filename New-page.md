Add the following block to create a show page with necessary fields

```
cm_admin do
  cm_new do
    form_field :first_name, input_type: :string
    form_field :last_name, input_type: :string
  end
end
```