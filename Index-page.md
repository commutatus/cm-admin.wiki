Base format of the index page is as following

```
      cm_index do
        page_title 'Transaction'
        page_description 'View all your transaction here'

        filter [:code], :search, placeholder: 'Search'

        column :id
        column :code
        column :description
      end
```

Design
***

![](https://cm-admin.s3.ap-south-1.amazonaws.com/wiki/cm-admin-index-demo.png)