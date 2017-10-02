Welcome to the Superstudio wiki!
# Introduction


## Goals


## Environment Variables

Control where schemas and schema maps are generated and read from with the following environment variables:
* ENV['JSON_SCHEMAS_DIRECTORY']
* ENV['JSON_SCHEMA_MAPS_DIRECTORY']

For example, if you want schemas to appear under `app/foo/bar`, and your `Mapper` classes to appear under `app/foo`, you could set the environment variables to:

```Ruby
ENV['JSON_SCHEMAS_DIRECTORY'] = Rails.root.join('app', 'foo', 'bar').to_s
ENV['JSON_SCHEMA_MAPS_DIRECTORY'] = Rails.root.join('app', 'foo').to_s
```