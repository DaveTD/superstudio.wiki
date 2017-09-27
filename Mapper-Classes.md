# Mapping Classes
After creating a JSON Schema that describes the JSON you want to generate, creating a mapping class is the second piece that helps Superstudio figure out how to generate that JSON, that links the columns of a query to the values/value arrays of a JSON tree structure. You could potentially write a Mapping class yourself, but it's more likely that you'll use the `rails g superstudio:schema_map` generator to create the Mapper class.

It would be easiest to explain how a Mapper class works by looking at the output of the generator, and explain what changes could be made, or would need to be made. The example being used comes from a fake program that tracks fake student athletes from fake schools, and the fake games each student plays:

```ruby
=begin
Interpreted schema has the following data bodies. Multiple bodies indicates array nesting - non-included node names should not be included in @json_nodes because they are placeholders for array inserts.

Node Path: root->athletes->game_dates
{"items"=>"root_B_athletes_B_game_dates_A_items"}

Node Path: root->athletes->games
{"game_id"=>"root_B_athletes_B_games_P_game_id",
 "home_school_id"=>"root_B_athletes_B_games_P_home_school_id",
 "away_school_id"=>"root_B_athletes_B_games_P_away_school_id",
 "league_quality"=>"root_B_athletes_B_games_P_league_quality"}

Node Path: root->athletes
{"athlete_id"=>"root_B_athletes_P_athlete_id",
 "user_id"=>"root_B_athletes_P_user_id",
 "graduation_year"=>"root_B_athletes_P_graduation_year"}

Node Path: root
{"school_id"=>"root_P_school_id",
 "name"=>"root_P_name",
 "country"=>"root_P_country",
 "graduation_years"=>"root_P_graduation_years"}
=end
class ValueArrayObjectArrayInObjectArrayMapper < Superstudio::SqlJsonBuilder
  def map_row
    @json_nodes[:root_B_athletes_B_game_dates_A_items] = value_by_column_name("items")
    @json_nodes[:root_B_athletes_B_games_P_game_id] = value_by_column_name("game_id")
    @json_nodes[:root_B_athletes_B_games_P_home_school_id] = value_by_column_name("home_school_id")
    @json_nodes[:root_B_athletes_B_games_P_away_school_id] = value_by_column_name("away_school_id")
    @json_nodes[:root_B_athletes_B_games_P_league_quality] = value_by_column_name("league_quality")
    @json_nodes[:root_B_athletes_P_athlete_id] = value_by_column_name("athlete_id")
    @json_nodes[:root_B_athletes_P_user_id] = value_by_column_name("user_id")
    @json_nodes[:root_B_athletes_P_graduation_year] = value_by_column_name("graduation_year")
    @json_nodes[:root_P_school_id] = value_by_column_name("school_id")
    @json_nodes[:root_P_name] = value_by_column_name("name")
    @json_nodes[:root_P_country] = value_by_column_name("country")
    @json_nodes[:root_P_graduation_years] = value_by_column_name("graduation_years")
  end
end
```
There are a few key features that should be discussed to explain what's going on in this class.

## Superstudio::SqlJsonBuilder Class
The `Superstudio::SqlJsonBuilder` super class for mappers is an [abstract class](https://en.wikipedia.org/wiki/Abstract_type) that shouldn't be instantiated on its own. The class contains all the logic for building the JSON, but needs the `map_row` method to show it how to use rows, and a JSON Schema to give its constructor direction. In the same way that the `superstudio:schema_map` generator figures out human readable `@json_nodes` keys, finding a JSON schema is important for the constructor to define metadata for everything from the names of keys, to whether or not value arrays accept repeated values, to which values need to be quoted, or set to `null` if no value is found. **This is why it's important to go by the convention of keeping the mapper class's name the camel cased version of the related JSON schema.**

The `map_row` method is called for each row that the related query returns, and is an explanation of how to assign values to each of the values/value arrays. The generated mapper guesses that the last key found is going to be the name of the column returned by the query, and uses a convenience method, `value_by_column_name` to find the related string. There's also another convenience method `value_by_column_number` where the number included will find the string specified at that column number.

If you'd like to do other things with the data, or you're looking for more information while debugging, you can check the variables `@row_being_used` for everything in the currently accessed row, and `@sql_columns` for all the column names that were found.

It's highly recommended that you use a [select](http://guides.rubyonrails.org/active_record_querying.html#selecting-specific-fields) to only select the columns that will be used, to be certain of what the resulting column names will be and to name columns uniquely. For example, all `ActiveRecord` tables have surrogate `id` columns and if an `id` column is used, and all columns are selected, and no unique names are specified, then the `value_by_column_name` selector will be unable to determine which is the correct `id` column.

It's also important to note that the results of the convenience methods are just strings - you can specify another string if you want, or concatenate strings, or you can have the mapper class include a module with some additional functionality to run on a tuple (decryption for example).

## Comment Section
The generated comment section at the top of the Mapper isn't necessary to keep and can be deleted. It's a reference for where the generator found branching in the JSON schema. It's both useful as a way to sanity check that everything you wanted to come out was included in the schema, and as a reference for the future, to quickly find different `@json_nodes` keys if something needs to be changed.

It's not recommended that you delete the comments section, but you can if you want.

## @json_nodes Keys
The @json_nodes variable contains information that maps strings to the values/value arrays that are described by the JSON Schema being mapped. The keys in the hash are a human-readable explanation of how to get to the value/value array.

The keys are made up of the JSON keys that would need to be followed to get to the correct value/value array, linked together with three possible linking types:
1. `_B_` - Represents a branch in the JSON, either because the key is a key to an object, or to an object array, unless followed by an `_A_`
2. `_A_` - Represents a value array, which says that the previous `_B_` is a key to a value array (note: `_A_` will always be followed by the word `item` and will likely need its column name to be changed)
3. `_P_` - Represents a key that is a single value

For example, the line `@json_nodes[:root_B_athletes_B_game_dates_A_items] = value_by_column_name("items")` from the example above relates to the following keys in the JSON Schema:
```JSON
{                                                         <-- root
  "$schema": "http://json-schema.org/draft-04/schema#",
  "type": "object",
  "properties": {
    "school_id":{
      "type": "integer"
    },
    "name": {
      "type": "string"
    },
    "country": {
      "type": "string"
    },
    "graduation_years": {
      "type": "integer"
    },
    "athletes": {                                         <-- _B_athletes
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "athlete_id": {
            "type": "integer"
          },
          "user_id": {
            "type": "integer"
          },
          "graduation_year": {
            "type": "integer"
          },
          "game_dates": {                                 <-- _B_game_dates
            "type": "array",
            "uniqueItems": false,
            "items": {                                    <-- _A_items
              "type": "string"
            }
          },
          "games": {
            "type": "array",
            "items": {
              "type": "object",
              "properties": {
                "game_id": {
                  "type": "integer"
                },
                "home_school_id": {
                  "type": "integer"
                },
                "away_school_id": {
                  "type": "integer"
                },
                "league_quality": {
                  "type": "string"
                }
              }
            }
          }
        }
      }
    }
  }
}
```