We need to configure the active storage support for CM admin.
Add the below lines to the `ApplicationRecord` model

`include ActiveStorage::Reflection::ActiveRecordExtensions`
`ActiveRecord::Reflection.singleton_class.prepend(ActiveStorage::Reflection::ReflectionExtension)` 

`include ActiveStorage::Attached::Model`