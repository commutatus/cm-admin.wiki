# Filters

Filter dsl to be added here

# Export

Export section to be added

# Table

```
    cm_index do
      page_title "Project mapping lists"
      page_description "To list basic information about user 1"
      filter([:first_name, :last_name], :search, placeholder: 'Search based on user name and email')
      filter ['date_of_birth'], :date, placeholder: 'When you are born?'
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


Assume we have the following table, how would the index page DSL look like.

Model - User


```Field name    -    Datatype    -    Ruby type                                        Filter

first_name         String                                                            One input box to search first_name,last_name + more field
last_name          String
age                Integer                                                           Integer range, eg age 20 - 30
gender             Intger          Enum [male, femail]                               Select - Single. Either male or femail
weight             Float                                                             Not sure if filter is required
date_of_birth      Datetime                                                          DateRange, Search by date given.
profile_status     Integer         Enum [in_progress, complete]                      Select - Multiple
user_interests     Array                                                             Not sure if filter is required.
city_id            Integer         Association(belongs_to)                           Can be single or multi. collection value can be passed.
user_meta          Jsonb           Store accessor (approved_at, approved_by)
about_me           Text
work_start_time    Time                                                              DateRange, custom filter name, filter scope
work_end_time      Time
working_from       Date`
```

Charith DSL:

```
Sample dsl code
```

Explanation (Optional):
* Points if any to be explained

Tiwari DSL:
```
# General structure: filter(db_column_name, filter_type=default_type, option={}, &block)
# Accepted value for filter_type = [:search, :date, :range, :dropdown, :checkbox]

# 1. Search filter - Search based on single or combination of DB columns
filter([:first_name, :last_name, :email], :search,
	placeholder: 'Search based on user name and email') do
		# Any custom logic (optional)
	end
end

# 2. Date filter - Range of date can be selected in the date picker.
filter(:published_on, :date,
	placeholder: 'Published date') do
		# Any custom logic (optional)
	end
end

# 3. Range filter - Used for numeric type DB columns like integer, float, decimal, etc. Two input boxes will be provided in the FE where lower and upper limits can be added.
filter(:age, :range,
	placeholder: 'Voters age') do
		# Any custom logic (optional)
	end
end

# 4. Dropdowns - Collection of values that can be selected to filter the record in the table.
filter(:status, :dropdown,
	collection: { User.statuses.map{|x| [x.name, x.id]} }, # Values for the dropdown.
	multiselect: true, # Defaultly will be false.
	placeholder: 'Registration status') do
		# Any custom logic (optional)
	end
end

# 5. Checkbox - It can be used for boolean fields for filtering the records with true or false value only. Defaultly it will be unchecked.
filter(:is_admin, :checkbox,
	placeholder: 'Is Admin?', # Will be used as a label
	checked: true) do
		# Any custom logic (optional)
	end
end

```

Explanation:
* Block in filters will be used as a query builder on which the filter will work. If the block is not added then we will generate the query based on the db_column_name (first argument specified)
* Only search will accept the first argument as an Array of db_columns.
* If `filter_type` is not added we should map it based on the DB column type.
* Only one search filter can be present for a model.