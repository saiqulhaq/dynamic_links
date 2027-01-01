# Migrating from Firebase Dynamic Links

Firebase Dynamic Links [shuts down on January 11, 2027](https://firebase.google.com/support/dynamic-links-faq).
From that date its links return a 404 and its API stops creating new ones.

## Check that this project fits

`dynamic_links` shortens URLs and redirects short links to their destination, with a REST API and click events.

It does **not** open your mobile app, send users to an app store, or show social previews. If you rely on those, use
[App Links](https://developer.android.com/training/app-links) and
[Universal Links](https://developer.apple.com/ios/universal-links/), or one of the providers listed in Google's FAQ.

Your domain matters too:

| Your links use | What happens |
| --- | --- |
| A custom domain, e.g. `https://go.example.com/abc` | Existing links can keep working. Import them, then point the domain at your server. |
| A `page.link` domain | Existing links stop working, because Google owns the domain. Import them to a new domain and replace the links you have published. |
| A custom domain with a path, e.g. `https://example.com/links/abc` | Not supported. Short links must sit at the root of the domain. |

## 1. Export your links before the shutdown

Follow [Google's export guide](https://firebase.google.com/support/guides/export-dynamic-links). You need owner
permissions on the Firebase project, and the export can take up to a day.

To include links made with the API or an SDK, select them in the **Advanced** menu. You get one CSV file per domain.

## 2. Create a client

After [setting up the app](../README.md#getting-started), open `rails console` and create a client for your domain:

```ruby
DynamicLinks::Client.create!(
  name: 'My app', api_key: SecureRandom.hex(20), hostname: 'go.example.com', scheme: 'https'
)
```

## 3. Import the CSV

Ruby 3.4 no longer includes `csv` by default, so add it first:

```bash
bundle add csv
```

Save this as `import_firebase.rb`:

```ruby
require 'csv'

path, hostname = ARGV
client = DynamicLinks::Client.find_by!(hostname: hostname)

# Firebase's "unguessable" codes are longer than the default limit of 15
DynamicLinks.configuration.max_shortened_url_length = 20

imported = 0
CSV.foreach(path, headers: true) do |row|
  short_link, deep_link = row.fields.first(2)
  code = URI.parse(short_link).path.delete_prefix('/')
  link = DynamicLinks::ShortenedUrl.find_or_initialize_by(client: client, short_url: code)
  link.url = deep_link

  if link.save
    imported += 1
  else
    warn "Skipped #{short_link}: #{link.errors.full_messages.to_sentence}"
  end
rescue StandardError => e
  warn "Skipped #{short_link}: #{e.message}"
end

puts "Imported #{imported} links"
```

Run it once per file:

```bash
bin/rails runner import_firebase.rb links.csv go.example.com
```

It is safe to run again. Codes that contain anything other than letters and numbers, such as `summer-sale`, are
reported as skipped because the app doesn't accept them.

## 4. Switch over

1. Test a few imported links against your server.
2. Create new links with your own API instead of Firebase's (see [Usage](../README.md#usage)).
3. Point your custom domain's DNS at your server.
