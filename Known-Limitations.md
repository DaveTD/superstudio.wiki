# Known Limitations
## Subset of JSON supported by Superstudio
There are a few things that you can do with JSON that aren't supported in Superstudio. There is no requirement in the JSON specification that says you can't make an array like this:
```JSON
"address_data": [1600, "Pennsylvania", "Avenue", "NW", "Washington"]
```
You may even find JSON Schemas that encourage this kind of JSON. It is, however, a pretty bad idea to pass data like this. To a human reading that array, it's quite clear that we're looking at an address. A person can fill in the blanks about what each part of the array means, and we can look at that and think:
```JSON
{
  "address": {
    "number": 1600,
    "street_name": "Pennsylvania",
    "street_type": "Avenue",
    "street_type2": "NW",
    "state": "Washington"
  }
}
```
But if that's what is being described, that's the way it should be expressed. Imagine, for a second, if the data had come back like this:
```JSON
"address_data": [68003, "Nebraska", "Street", "NE", "Nebraska"]
```
It's now less clear what this address data is - is it 68003 Nebraska Street NE, Nebraska? It might be, but `NE` could be the abbreviation for Nebraska instead of a secondary street description, we don't know which of the `Nebraska`s is the state or which is the street name, or possibly if this data intentionally lists two US states, or if that first number is a street number or a zipcode (68003 is also the zipcode for Ashland, Nebraska). 

Because we can't tell what each piece is, **the Superstudio gem will only generate arrays where every item in the array is the same** (the same type of object or the same kind of value).

Superstudio also restricts the order in which data appears. **All data will appear in this order**:
1. Single values
2. Single objects
3. Value arrays
4. Object arrays

This is caused by the way the struct is built in the background. The struct itself doesn't have any concept of the order in which the JSON is being built, and the function that builds the final JSON recursively writes the results for each object in that order.


***

## Subset of ActiveRecord Supported
Superstudio only supports ActiveRecord Relations for which `to_sql` returns a single SQL statement and for which the resulting statement is a `SELECT` statement. In general, this means you should be trying to use ActiveRecord methods that sound like they're SQL - things like `select`, `joins`, `where`, `group`, `order` and `limit` mix well with Superstudio. Things like `find_or_create_by`, or `find_or_initialize_by` won't really work, because there's a chance something doesn't exist. Things like `pluck`, `average`, `minimum`, `maximum` and `count` result in something other than an ActiveRecord Relation, and so can't have `to_sql` called against them.

Eager loading is interesting - there's almost always going to be strange (fully understandable by ActiveRecord itself, but weird for a human reading the SQL) things that happen if you let ActiveRecord run generate SQL when eager loading. For example, using just an `includes` can have a result where two queries are run - and so if you call `to_sql` on that ActiveRecord relation, you'll get only the first query (which is not the query you're looking for). In other cases, if you use an `includes` and add in a `where` clause, the resulting select could look something like this:

```sql
SELECT "athletes"."id" AS t0_r0, "athletes"."user_id" AS t0_r1, "athletes"."school_id" AS t0_r2, "athletes"."graduation_year" AS t0_r3, "athletes"."created_at" AS t0_r4, "athletes"."updated_at" AS t0_r5, "users"."id" AS t1_r0, "users"."first_name" AS t1_r1, "users"."last_name" AS t1_r2, "users"."email" AS t1_r3, "users"."password" AS t1_r4, "users"."created_at" AS t1_r5, "users"."updated_at" AS t1_r6 FROM "athletes" ...
```

Although we can surmise that the `t#` parts of the naming are the table it comes from, and the `r#` parts of the names are the number of the column in its respective table, it's not as meaningful if you try to use those names in a `Mapper`, and so you'd almost certainly have to use a `select` with that kind of eager loading.

You should note though, that the official [Ruby on Rails Guide](http://guides.rubyonrails.org/active_record_querying.html#specifying-conditions-on-eager-loaded-associations) on this topic says:
```
Even though Active Record lets you specify conditions on the eager loaded associations just like joins, the recommended way is to use joins instead.
```

And so switching these ActiveRecord Relations to manually written joins would be in accordance with Rails best practices anyway.