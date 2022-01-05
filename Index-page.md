# Filter


## Syntax
```filter(db_column_name, filter_type=default_type, option={}, &block)```
Accepted value for filter_type = [:search, :date, :range, :dropdown, :checkbox]

## Search filter
Search based on single or combination of DB columns

```filter([:first_name, :last_name, :email], :search, placeholder: 'Search based on user name and email')```

## Date filter
Range of date can be selected in the date picker.

```filter(:published_on, :date, placeholder: 'Published date')```

## Range filter
Used for numeric type DB columns like integer, float, decimal, etc. Two input boxes will be provided in the FE where lower and upper limits can be added.

```filter(:age, :range, placeholder: 'Voters age')```

## Dropdowns
Collection of values that can be selected to filter the record in the table.

```
filter(:status, :dropdown,
	collection: { User.statuses.map{|x| [x.name, x.id]} }, # Values for the dropdown.
	multiselect: true, # Defaultly will be false.
	placeholder: 'Registration status')
```

## Checkbox
It can be used for boolean fields for filtering the records with true or false value only. Defaultly it will be unchecked.

```filter(:is_admin, :checkbox, placeholder: 'Is Admin?', checked: true)```

# Export

Export section to be added

# Table

## Syntax

```
    cm_index do
      column :id
      column :first_name, exportable: true
      column :last_name
      column :gender
      # column :linkedin_url, field_type: :association, custom_method: "profile.linkedin_url"
      column :github_url, field_type: :custom, helper_method: "user_github_url"
      # column :opening_balance, field_type: :custom, helper_method: "format_money"
      column :age
      column :date_of_birth
      column :dob_with_time
      column :short_bio
      column :weight
      # column :interests
    end
```

## Option Description

| Option name | Format      | Possible values  | Description |
| ----------- | ----------- | ---------------- | ----------- |
| header      | String      |                  | When you want to change the table header |
| exportable  | Boolean     | [true, false]    | By default true, each column is exportable. This can be set false and it wont appear in export modal |
| field_type  | Symbol      | [:integer, :decimal, :string, :datetime, :text, :custom, :link, :enum, :tag, :attachment]| By default string|
| format      | String      |                  | When field_type is datetime, Pass in this option |
| helper_method | String    |                  | When field_type is custom, Pass in this option. It accepts object and column_name as argument |

## Example

```
    cm_index do
      column :id
      column :first_name, header: "First Name"
      column :last_name, exportable: true
      column :github_url, field_type: :custom, helper_method: "user_github_url"
      column :date_of_birth, field_type: :datetime, format: "%b %d, %Y"
      column :user_type, field_type: :enum
      column :status, field_type: :tag
    end
```