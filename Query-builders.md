To make writing queries easier, you can use query builders, for some common tasks.

The following query builders are available:
* [SELECT query](#select-query)
* [CREATE TABLE query](#create-table-query)
* [INSERT query](#insert-query)
* [UPDATE query](#update-query)
* [DELETE query](#delete-query)

### SELECT query
For the SELECT query, begin by creating a SelectQuery object:
```Java
SelectQuery selectQuery = new SelectQuery(String table);
```

#### Specify a column
```Java
selectQuery.column(String column);
```
To select multiple columns, just use the method multiple times, or to select all columns you can simply use "*".

#### Where
```Java
selectQuery.where(String expression);
selectQuery.and(String expression); //Alias for .where()
```

#### Order by
```Java
selectQuery.orderBy(String column, boolean ascending);
```

#### Limit
```Java
selectQuery.limit(int offset, int rowCount);
selectQuery.limit(int rowCount);
```
If you don't set the offset, it will be set to 0, which is the default.

#### Build it
To create a String to use in a Query, call the ```build()``` method.

You can use the query builders in a builder-like way as well, like this:
```Java
String sql = new SelectQuery("table").column("myColumn").where("id = ?").build();
```

### CREATE TABLE query
Begin by making a CreateTableQuery object, like this:
```Java
CreateTableQuery createTableQuery = new CreateTableQuery();
```


#### If not exists
```Java
createTableQuery.ifNotExists();
```

#### Add a column
```Java
createTableQuery.column(String column, String settings);
```

#### Primary key
```Java
createTableQuery.primaryKey(String column);
```

### INSERT query

### UPDATE query

### DELETE query