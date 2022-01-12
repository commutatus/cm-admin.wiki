# Form

Add the following page to get the edit page

```
cm_admin do
  cm_edit do
    form_field :first_name, input_type: :string
    form_field :last_name, input_type: :string
    form_field :gender, input_type: :single_select, collection: User.genders.map{|x| [x[0].titleize, x[0]]}
    form_field :age, input_type: :integer
    form_field :dob, input_type: :date
    form_field :dob_with_time, input_type: :date_time
    form_field :short_bio, input_type: :text
    form_field :weight, input_type: :decimal
    form_field :interests, input_type: :multi_select, collection: [['cricket', "Cricket"], ['football', 'Football'], ['tt', "Table Tennis"], ['badminton', "Badminton"]]
    form_field :profile_image, input_type: :single_file_upload
    form_field :pictures, input_type: :multi_file_upload
  end
end
```


# Nested form (Cocoon)

DSL for nested form