Welcome to the rails_7_0_postcss_example wiki!

## Create a new app with postcss and tailwind

```sh
# Install a specific version of Rails gem
gem install -v 7.0.0.rc1 rails

# List rails options
rails new --help

# Create a new Rails app with a specific Rails version
rails _7.0.0.rc1_ new rails_7_0_postcss_example \
  --css=postcss

# Install tailwind
rails css:install:tailwind

# Start development server
bin/dev
```