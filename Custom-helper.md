**Description**

1. Existing helper defined in cm_admin already can be reused in the partial that is called.
2. To define or use custom(own) helper inside the CmAdmin pages, it has to follow the folder structure.

Option 1
------------------------------------------------------
Inside the custom partial created by the user, they can use helper methods like `page_title` which is already defined.
All the existing helper defined in cm_admin can be found [here](https://github.com/commutatus/cm-admin/tree/develop/lib/cm_admin/view_helpers)


Option 2
------------------------------------------------------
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


