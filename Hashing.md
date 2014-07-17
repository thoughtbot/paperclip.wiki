## Purpose
To secure your attachments by hiding the actual directory structure from prying eyes.

## Configuration
Add an initializer in your config, for instance `config/initializers/paperclip_defaults.rb` and add the following snippet:

```ruby
Paperclip::Attachment.default_options.update({
  :path => ":class/:attachment/:hash/:style.:extension",
  :hash_secret => "SOME_RANDOM_SECRET"
})
```
The `:hash` part is generated from `:hash_secret` and the pattern given by the `:hash_data` option, which by default is `":class/:attachment/:id/:style/:updated_at"`.

You can generate the :hash_secret using SecureRandom.base64(128) from the rails console to generate a relatively secure random hash.

**Tip:** you can also configure your S3 credentials and other processing defaults in this file, but this is out of this page's scope.

Once you've got that setup, defining attachments just works:

```ruby
class Profile
  has_attached_file :portrait
end
```
And you're done.