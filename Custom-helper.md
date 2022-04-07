**Description**

To define or use helper inside the CmAdmin pages, it has to follow the folder structure.

Inside the `app/helpers/cm_admin/custom_helper.rb`
```
module CmAdmin::CustomHelper
  def helper_name(object, field_name)
     object.send(:field_name) + "Hours"
  end
end
```
Here we have two arguments that we have in the helper method. We can directly use the object get the helper output, field_name helps on which field this method is used.

**Usage**

Helper methods can be used in two places. Through DSL and through partial files

```
column :duration, header: "Duration", field_type: :custom, helper_method: "link_to_submission"
```