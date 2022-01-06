# Syntax
```
filter(db_column_name, filter_type=default_type, option={}, &block)
```

# Option Description

| Option name | Format      | Possible values  | Description |
| ----------- | ----------- | ---------------- | ----------- |
| filter_type | symbol      | [:search, :date, :range, :dropdown, :checkbox] | |

# Example

```
# Search based on single or combination of DB columns
filter([:first_name, :last_name, :email], :search, placeholder: 'Search based on user name and email')

# Range of date can be selected in the date picker.
filter(:published_on, :date, placeholder: 'Published date')

# Used for numeric type DB columns like integer, float, decimal, etc. Two input boxes will be provided in the FE where lower and upper limits can be added.
filter(:age, :range, placeholder: 'Voters age')

# Collection of values that can be selected to filter the record in the table.
filter(:status, :dropdown,
	collection: { User.statuses.map{|x| [x.name, x.id]} }, # Values for the dropdown.
	multiselect: true, # Defaultly will be false.
	placeholder: 'Registration status')

# It can be used for boolean fields for filtering the records with true or false value only. Defaultly it will be unchecked.
filter(:is_admin, :checkbox, placeholder: 'Is Admin?', checked: true)
```
