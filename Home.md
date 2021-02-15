# Motivation
# Guiding Principals
## Follow Rails Conventions
## Use Popular Rails Libraries
## Support through Documentation
# Installation
* Update Application Name
  * Module name in `config/application.rb`
  * Name in `package.json`
  * Title in `app/views/layouts/application.html.erb`
  * Channel prefix in `config/cable.yml`
  * Database names in `config/database.yml`
  * `config.active_job.queue_name_prefix` in `config/environments/production.rb`
* Change master key
* Change JWT secret
* Docker
  * `image` name in `docker-compose.yml`
* Devise
  * `config.mailer_sender` in `config/initializers/devise.rb`
  * `config.action_mailer.default_url_options` in `config/environments/production.rb`
* Pay
  * Install Stripe CLI and login with `stripe login`
  * run `stripe listen --forward-to localhost:3000/pay/webhooks/stripe`
  * Update credentials with stripe keys
    `stripe:
       private_key: Stripe secret key
       public_key: Stripe publishable key
       signing_key: Stripe CLI signing_key`
  (Above steps required for seamless integration 
# Components
* Authentication via Devise
* Authorization via Pundit
* Multitenancy via Acts as Tenant
* Configuration via Anyway Config
* Subscriptions/Payments via Pay (Stripe being the default payment gateway)
## Development
* Docker
* [Configuration](./Configuration)
## Testing
* RSpec
* FactoryBot
## Server
* GraphQL
* Sidekiq
## Deployment
* [Amazon Web Services](./AWS)