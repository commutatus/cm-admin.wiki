To configure which fields are shown in the "Show" view of a model, use the show method in the config block:

`RailsAdmin.config do |config|`
  `config.model 'BlogPage' do`
    `show do`
      `field :title`
      `field :author_name`
    `end`
  `end`
`end`
