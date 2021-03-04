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
          field :title, as: :string
          field :status, as: :tag, label: 'Current Status'
          field :author_name, as: :string
          field :created_at, as: :datetime, format: ''
          field :opening_amount, as: :money
          field :status, as: :tag
          field :redirection_url, as: :link
          field :image, as: :link
          field :image, as: :preview
        end
      end
    end
  end
end
