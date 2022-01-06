
# Export

Export section to be added

# Table

**Syntax**

```
    cm_index do
      column :column_name
    end
```

**Option Description**

| Option name | Format      | Possible values  | Description |
| ----------- | ----------- | ---------------- | ----------- |
| header      | String      |                  | When you want to change the table header |
| exportable  | Boolean     | [true, false]    | By default true, each column is exportable. This can be set false and it wont appear in export modal |
| field_type  | Symbol      | [:integer, :decimal, :string, :datetime, :text, :custom, :link, :enum, :tag, :attachment]| By default string|
| format      | String      |                  | When field_type is datetime, Pass in this option |
| helper_method | String    |                  | When field_type is custom, Pass in this option. It accepts object and column_name as argument |

**Example**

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