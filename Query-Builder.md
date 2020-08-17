# Query builder
Instantiate a new query builder like so:

    Query:new()

From that point on you can tailcall almost all functions attached to this class.

## Selecting the right table

    Query:new()
        :table('players')

## Defining constraints

    Query:new()
        :table('players')
        :where('name', 'CodeKnight')

To specify another operator, the value moves to the third argument, and the second argument becomes the argument for the operator.

    Query:new()
        :table('player')
        :where('name', 'LIKE', '%CodeKnight%')

You can tailcall multiple wheres selections. You can also specify a table the value should be in.

    Query:new()
        :table('players')
        :whereIn('name', {'CodeKnight', 'Conn'})

Or use the `whereNotIn` for the opposite effect.

## Joining

    Query:new()
        :table('players)
        :join('onlinelog', 'clientid', '=', 'players.steamid')

Using the same signature you can also use `leftJoin` or `rightJoin`

## Inserting data

    Query:new()
        :table('players')
        :insert(tbl)

You can either insert a table or specific key/value pair.

    Query:new()
        :table('players')
        :where('steamid', 'STEAM_0:1:38576513')
        :update(tbl)

With the same signature as `insert` you can use either a table of key/value pair to update an existing row in the database.

## Deleting

    Query:new()
        :table('players')
        :where('steamid', 'STEAM_0:1:38576513')
        :delete()

## Getting data

There are multiple ways to get data

    Query:new()
        :table('players')
        :where('name', 'LIKE', '%Coded%')
        :order('name', 'DESC')
        :limit(10)
        :get()

You can use the `limit` method to limit the number of results that may be returned as result from the query. You can use the `get` method to start receiving the results. Method `get` will always return a table containing the results.

To get the first result as object/class, use the `first` method. This will return and format the first result given from the query.

To count the results given by the query, use the `count` method. This will return an integer.

## Final notes

Please refrain from hacking the query builder to gain the expected results. Please look into modifying the query builder instead to get the desired result.

Good luck!

Signed,
CodeKnight