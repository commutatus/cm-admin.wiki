To configure which fields are shown in the "Show" view of a model, use the show method in the config block:

```
CmAdmin.config do |config|
  config.model 'Order' do
    show do
      breadcrumbs
      custom_actions
      title
      description
      tabs "title" do
        section "title" do
          field :title
          field :author_name
        end
      end
    end
  end
end
