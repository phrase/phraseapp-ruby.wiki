This script demonstrates using the API to sync two project where the keys are different, but some translations in the default locales are the same. Matching translations in the default locales will be copied from project a to project b to all other locales which are contained in both projects if there is no translation for that locale yet.

```ruby
# This script expects and API_ACCESS_TOKEN and ids of projects in PROJECT_A and PROJECT_B set in the env
#
# This script copies translation between two projects which share some translations but not necessary the same keys.
#
# Require the gem
require 'phraseapp-ruby'

raise "Please set env variable PROJECT_A to id of project you want to copy translations from" unless ENV["PROJECT_A"]
raise "Please set env variable PROJECT_B to id of project you want to move translations to" unless ENV["PROJECT_B"]
raise "Please set env variable API_ACCESS_TOKEN to a valid PhraseApp API Access Token of a use that has read and write access to Project A and Project B" unless ENV["API_ACCESS_TOKEN"]

# Setup Authentication Credentials and Client
credentials = PhraseApp::Auth::Credentials.new(token: ENV["API_ACCESS_TOKEN"])
@client = PhraseApp::Client.new(credentials)

project_a = ENV["PROJECT_A"]
project_b = ENV["PROJECT_B"]

# Fetch locales in project a and b
locales_a, err = @client.locales_list(project_a, page=1, per_page=100)
raise err.inspect if err
locales_a = locales_a.inject({}) do |hash, locale|
  @default_locale_a = locale if locale.default
  hash[locale.code] = locale
  hash
end

raise "no default locale found" unless @default_locale_a

locales_b, err = @client.locales_list(project_b, page=1, per_page=100)
raise err.inspect if err
locales_b = locales_b.inject({}) do |hash, locale|
  if locale.default && locale.code == @default_locale_a.code
    @default_locale_b = locale
  end
  hash[locale.code] = locale
  hash
end

raise "Default locale with code #{@default_locale_a.code} from project a does not exist in project b" unless @default_locale_b

# Fetch default locale of project a
default_translations_a, err = @client.translations_by_locale(
  project_a,
  @default_locale_a.id,
  page=1,
  per_page=100,
  PhraseApp::RequestParams::TranslationsByLocaleParams.new
)
raise err.inspect if err

default_translations_b, err = @client.translations_by_locale(
  project_b,
  @default_locale_b.id,
  page=1,
  per_page=100,
  PhraseApp::RequestParams::TranslationsByLocaleParams.new
)

raise err.inspect if err

# Build hash for default locale translations
translations_a = {}
default_translations_a.each do |translation|
  translations_a[translation.content] = translation
end

translations_b = {}
default_translations_b.each do |translation|
  translations_b[translation.content] = translation
end

def translations_by_key(key, project)
  key_translations, err = @client.translations_by_key(
    project,
    key,
    page=1,
    per_page=100,
    PhraseApp::RequestParams::TranslationsByKeyParams.new
  )

  raise err.inspect if err
  key_translations
end

def translation_create(translation, project)
  _, err = @client.translation_create(
    project,
    PhraseApp::RequestParams::TranslationParams.new(
              content: translation.content,
              key_id: translation.key['id'],
              excluded: translation.excluded,
              locale_id: translation.locale['id'],
              plural_suffix: translation.plural_suffix,
              unverified: translation.unverified
          )
  )

  if err.class == PhraseApp::RequestErrors::ValidationErrorResponse
    locale_code = translation.locale['code']
    puts "Translation \"#{translation.content}\" already exists in project b in locale with code \"#{locale_code}\""
    return false
  else
    raise err.inspect if err
  end
  return true
end

# Get intersection of same translations from both projects in default locales
translation_intersects = translations_a.select { |key, _| translations_b.has_key? key }

keys_uploaded = 0
translation_intersects.each do |key,value|
  translation_key = value.key['id']
  translation_b = translations_b[key]
  translations = translations_by_key(translation_key, project_a)

  translations.each do |translation|
    locale_code = translation.locale['code']
    if locales_b.key?(locale_code) && @default_locale_a.code != locale_code
      translation.locale['id'] = locales_b[locale_code].id
      translation.key['id'] = translation_b.key['id']
      translation_created = translation_create(translation, project_b)
      keys_uploaded += 1 if translation_created
    end
  end
end

puts "Matching translations uploaded: #{keys_uploaded}"

```