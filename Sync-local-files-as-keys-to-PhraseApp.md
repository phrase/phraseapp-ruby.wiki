This script demonstrates using the API to create file based translations so each file can be translated by one of your translators or one of our translation providers.

```ruby
# This script expects an API_ACCESS_TOKEN set in the env
# This script expects a PROJECT public id and a LOCALE public id set in the env where files will be uploaded
#
# This example shows how to upload files from a given folder to a project. The filename will be used as the keyname
# To call the script run `ruby sync-files.rb [pull | push] <directory> and all files in this directory will be pushed or pulled
#
# Require the gem
require 'phraseapp-ruby'

raise "Please set env variable PROJECT to id of project you want to use" unless ENV["PROJECT"]
raise "Please set env variable LOCALE to id of locale you want to use" unless ENV["LOCALE"]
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

project = ENV["PROJECT"]
locale = ENV["LOCALE"]

command = ARGV[0]
dir = ARGV[1]

if command == "push"
  # Read files
  Dir.foreach(dir) do |item|
    next if item == '.' or item == '..'

    file = File.open(dir+item, "r")
    # Escape new line and carriage return
    content = file.read.gsub("\n","\\n").gsub("\r", "\\r").gsub("\"", "\\\"")
    json_content = "{\"#{item}\": \"#{(content)}\"}"

    # Need a tmp file to use the Upload endpoint
    File.write('tmp.json', json_content)
    file = File.open("tmp.json", "rb")
    request_params = PhraseApp::RequestParams::UploadParams.new(
      file:file,
      locale_id:locale,
      update_translations: true,
      file_format: "simple_json"
    )
    rsp, err = client.upload_create(project, request_params)

    if err
      raise err.inspect
    end
    file.close
    puts "Uploaded "+item
    File.delete('tmp.json')
  end
elsif command == "pull"
  Dir.foreach(dir) do |item|
    next if item == '.' or item == '..'
    # Search the key for the file
    params = PhraseApp::RequestParams::KeysSearchParams.new(
      locale_id: locale,
      q: "name:#{item}"
    )
    keys, err = client.keys_search(project,1,20,params)

    # Get translations and write them to file
    translations, err = client.translations_by_key(project, keys.first.id, page=1, per_page=100, PhraseApp::RequestParams::TranslationsListParams.new)
    translations.each do |translation|
      next unless translation.locale["id"] == locale

      file = File.open(dir+item, "w")
      content = translation.content.gsub("\\n","\n").gsub("\\r","\r")
      file.write(content)
      file.close
      puts "Write "+item
    end
  end
end
```