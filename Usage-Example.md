This script demonstrates using the API to move a key including translations from Project A to Project B. Be careful with this script as it will - if moving of all translations to matching locales in Project B is possible - delete the key in Project A. (Hence the name "move").

```ruby
# This script expects and API_ACCESS_TOKEN set in the env
# and for demonstration purposes a KEY_NAME set in the env, also, that is copied from a project a to a project b (Please insert appropriate API IDs from your PhraseApp account
#
# This script also copies translations, if project_b contains a locale with the same name as project_a and a translation for the key with name KEY_NAME is present in project_a
#
# Require the gem
require 'phraseapp-ruby'

raise "Please set env variable PROJECT_A to id of project you want to move key away from" unless ENV["PROJECT_A"]
raise "Please set env variable PROJECT_B to id of project you want to move key into" unless ENV["PROJECT_B"]
raise "Please set env variable KEY_NAME to name of key you want to move out of Project A and into Project B" unless ENV["KEY_NAME"]
raise "Please set env variable API_ACCESS_TOKEN to a valid PhraseApp API Access Token of a use that has read and write access to Project A and Project B" unless ENV["API_ACCESS_TOKEN"]

# Setup Authentication Credentials and Client
credentials = PhraseApp::Auth::Credentials.new(token: ENV["API_ACCESS_TOKEN"])
client = PhraseApp::Client.new(credentials)

# To list your current projects, you can use:
#
# rsp, err = client.projects_list(1, 10)
# puts rsp
#
# Or get the project IDs from your account's project overview

project_a = ENV["PROJECT_A"]
project_b = ENV["PROJECT_B"]

# Fetch the key in project a
#

rsp, err = client.keys_list(project_a, 1, 1, PhraseApp::RequestParams::KeysListParams.new(q: "name:#{ENV["KEY_NAME"]}"))

if err 
  raise err.inspect
end

if rsp.empty? or rsp.first.name != ENV["KEY_NAME"]
  raise "Could not find key with name #{ENV["KEY_NAME"]}"
end

key = rsp.first

# Create a new key in project b
# 

new_key, err = client.key_create(project_b, PhraseApp::RequestParams::TranslationKeyParams.new(name: key.name, tags: key.tags, plural: key.plural))

if err
  raise err.inspect
end

# Copying translations
#
translations, err = client.translations_by_key(project_a, key.id, page=1, per_page=100, PhraseApp::RequestParams::TranslationsListParams.new)

if err
  raise err.inspect
end

if translations.empty?
  raise "Could not find translations to copy"
end

locales, err = client.locales_list(project_b, page=1, per_page=100)
locales = locales.inject({}) do |hash, locale|
  hash[locale.name] = locale
  hash
end

translations.each do |translation|
  locale_in_b = locales[translation.locale["name"]]
  raise "There is no locale with name '#{translation.locale["name"]}' in the project with id #{project_b}" unless locale_in_b 

  rsp, err = client.translation_create(project_b, PhraseApp::RequestParams::TranslationParams.new(content: translation.content, key_id: new_key.id, excluded: translation.excluded, locale_id: locale_in_b.id, plural_suffix: translation.plural_suffix, unverified: translation.unverified))
  if err
    raise err.inspect
  end
end

# Remove key in old project

err = client.key_delete(project_a, key.id)

if err
  raise err.inspect
else
  puts "Moved #{ENV["KEY_NAME"]} to project #{project_b} and removed key in project #{project_a}"
end
```