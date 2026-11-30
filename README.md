# Unofficial Brevo Action Mailer adapter

brevo_rails is an Action Mailer adapter for using Brevo in Ruby on Rails application. It uses Brevo gem to make API request to Brevo service.

## Installation

In your Gemfile

```ruby
gem 'brevo-rails'
```

## Usage

Add these lines in your configuration file.

```ruby
config.action_mailer.delivery_method = :brevo
config.action_mailer.brevo_settings = {
  api_key: ENV.fetch('BREVO_API_KEY'),
}
```

`timeout` sets how many seconds a request to Brevo may take. It defaults to `0`, which waits as long as Brevo does:

```ruby
config.action_mailer.brevo_settings = {
  api_key: ENV.fetch('BREVO_API_KEY'),
  timeout: 15,
}
```

Send an email with tags

```
def method
    mail(
        from: 'me@example.com',
        to: 'you@example.com',
        subject: 'Hello there!',
        tags: ['tag1', 'tag2'],
    )
end
```


